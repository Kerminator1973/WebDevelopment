# ConfigureApplicationCookie() в ASP.NET Core

В приложениях ASP.NET Core 8 с использованием Identity, хранение информации о текущей пользовательской сессии может осуществляться в **cookie**. Сервер формирует **payload** cookie, шифрует его и передаёт браузер. Браузер не имеет возможности получить доступ к payload, но при выполнении последующих запросов на сервер передаёт ему cookie. Использование cookie позволяет серверу получать payload идентификационные данные пользователя непосредственно из http-запроса. Это позволяет минимизировать количество запросов к базе данных, значительно снижая нагрузку на СУБД и уменьшая количество дорогих операций ввода/вывода. Также использование cookie упрощает создание **stateless**-приложений, т.к. данные сессии можно хранить непосредственно в cookie.

Настройка cookie, а также поведения Identity осуществляется в методе ConfigureApplicationCookie(). Типовая настройка выглядит следующим образом:

```csharp
.ConfigureApplicationCookie(options =>
{
    options.Cookie.HttpOnly = true;
    options.ExpireTimeSpan = TimeSpan.FromMinutes(30);
    options.LoginPath = "/Login";
    options.LogoutPath = "/Login?handler=Logout";
    options.AccessDeniedPath = "/AccessDenied";
    options.SlidingExpiration = true;
})
```

Ключевыми полями являются **ExpireTimeSpan** и **SlidingExpiration**. Первый из этих параметров позволяет указать время жизни _Authentication Ticket_, а второй параметр - будет ли обновляться "билет" автоматически.

Ticket хранится браузером и передаётся серверу в каждом http-запросе. При получении http-запроса сервер может не только получить из него `ClaimsPrincipal`, но также и обновить ticket при необходимости. Следует заметить, что для проверки ticket-а доступ к базе данных membership не нужен. Однако доступ к базе данных необходим для выполнения следующих операций:

- Security‑stamp validation. Middleware нужна база данных, чтобы проверить текущий security stamp в таблице AspNetUsers. В частности, чтобы проверить, что не был изменён пароль, а сессия не была добавлена в **revocation list**
- Refresh of claims. Если были изменены права, то доступ к базе данных необходим
- Sign‑out from all devices. Осуществился выход со всех устройств, необходимо модифицировать revocation list
- Role/permission changes. Необходим доступ к базе данных, чтобы пересоздать ticket

**Revocation List**, т.е. список отозванных сессий может храниться в реляционной базе данных, хотя чаще всего для него используют Redis, NoSQL store, или другие базы типа key/value.

Проверить, как обновляется "билет" можно добавив следующий обработчик события аутентификации:

```csharp
options.Events = new Microsoft.AspNetCore.Authentication.Cookies.CookieAuthenticationEvents
{
    OnValidatePrincipal = async context => {
        var expiresUtc = context.Properties.ExpiresUtc;
        await Task.CompletedTask;
    }
};
```

В этом обработчике мы можем установить контрольную точку и увидеть, что при переходе со страницы на страницу expiresUtc не изменяется до тех пор, пока не пройдёт половина временного периода, указанного в **ExpireTimeSpan**.

Например, если время жизни билета - 30 минут, и через 20 минут пользователь перейдёт на некоторую страницу, то токен будет перевыпущен. Если пользователь придёт через 40 минут, то его перебросят на LoginPage.

Ещё один пример: предположим, что ExpireTimeSpan - 30 минут. Через 13 минут пользователь перешёл на новую страницу. Это меньше половины ExpireTimeSpan и это значит, что Identity не перевыпустит токен. Если пользователь останется на странице, то через 17 минут его токен протухнет. В этом случае, простая тактика - при загрузке страницы устанавливать тайм-аут в 30 минут не будет работать, т.к. токен может перестать быть валидным значительно раньше.

## Принудительное перелогирование при протухании ticket-а

Типовая проблема web-приложений в модели управления сессиями через _Authentication Ticket_ состоит в том, что пользователь может выполнять большой объём работы на странице, не выполняя http-запросов на сервер. Это может привести к тому, что пользователь сформировал набор данных для записи в базу данных, отправил их на сервер, но к этому моменту аутентификационный токен уже стух и вместо сохранения данных в СУБД, пользователь увидит страницу повторной аутентификации (ввод пары login/password).

В самом примитивном случае, имеет смысл переводить пользователя на экран повторной аутентификации, когда токен протухнет на сервере.

>Этот вариант для случаев, когда пользователь не выполняет большого объёма работы без отправки данных на сервер.

Наиболее очевидный способ выполнить Logout без модификации клиентского кода: получаем из **Authentication Ticket** информацию о том, когда токен перестанет быть валидным и рассчитываем через сколько секунд это произойдёт. Делаем запас в 4 секунды (погрешность на загрузку страницы) и устанавливаем специальный заголовок в ответе на http-запрос. Заголовок "Refresh" умеют обрабатывать почти все браузеры. По истечению времени, управление будет передано на запрос закрытия пользовательской сессии.

Этот подход позволяет блокировать пользовательский интерфейс в момент, близкий к "протуханию" Authentication Ticket:

```csharp
options.Events = new Microsoft.AspNetCore.Authentication.Cookies.CookieAuthenticationEvents
{
    OnValidatePrincipal = async context => {

        var expiresUtc = context.Properties.ExpiresUtc;
        var timeDifference = expiresUtc - DateTimeOffset.UtcNow;
        var secondsBetween = timeDifference?.TotalSeconds;

        if (secondsBetween > 5)
        {
            var secondsToExpire = (int)secondsBetween - 4;
            context.HttpContext.Response.Headers["Refresh"] = $"{secondsToExpire}; url=/Login?handler=Logout";
        }

        await Task.CompletedTask;
    }
};
```

Приведённый выше пример добавляется в вызов `ConfigureApplicationCookie()` и является настройкой одного из параметров Identity.

Однако этот вариант имеет очень значимое ограничение - если операцию перезагрузки страницы потребуется отменить, то сделать это из клиентского JavaScript-кода будет невозможно.

### Альтернативный вариант

Поскольку отменить Refresh из клиентского JavaScript-кода невозможно, лучше выполнять Logout непосредственно в JavaScript-коде. В этом случае, в серверном коде мы должны вместо заголовка "Refresh" добавить наш собственный заголовок, например - "ExpiredAfter". Вот как это можно делается:

```csharp
var secondsToExpire = (int)secondsBetween - 4;
context.HttpContext!.Response.Headers["ExpiredAfter"] = $"{secondsToExpire}";
```

В приведённом выше примере используется асинхронный обработчик события `OnValidatePrincipal`, но в действительности никакой асинхронности в коде нет. Кажется разумным не добавлять избыточные временные затраты. Можно просто переписать код следующим образом:

```csharp
OnValidatePrincipal = context => {
    // ...
    return Task.CompletedTask;
}
```

Чтобы выполнять Logout на стороне клиента при протухании токена, нам необходимо получить информацию об оставшемся времени жизни токена от сервера.

Сделать это не так просто. Мы можем отправить дополнительный запрос на сервер с помощью `fetch`, или `XMLHttpRequest` и уже из заголовка ответа получить необходимую информацию. Например, клиентский код может выглядеть так:

```js
$.ajax({
    url: '/Index?handler=Ping',
    method: 'GET',
    success: function (data, textStatus, jqXHR) {
        const value = jqXHR.getResponseHeader('ExpiredAfter');
```

Объект jqXHR (jQuery XMLHttpRequest), возвращаемый методом `$.ajax()`, является обёрткой над нативным браузерным `XMLHttpRequest`.

Далее, используя value, клиентской код может самостоятельно принимать решение о выполнении Logout.

Однако сервер может первыпустить токен, т.к. с точки зрения сервера, новый запрос - это проявление активности пользователя. Если мы будем выполнять Ping циклически, то сервер может циклически обновлять Authentication Token и тайм-аут никогда не произойдёт.

>TODO: проанализировать - можно ли избежать дополнительного запроса для получения `ExpiredAfter` при загрузке HTML-страницы, если разместить его в невидимом поле в теле документа.

### Почему решение о Logout сложнее, чем кажется

При работе с токенами, **AspNetCore.Identity** может осуществлять их обновление, используя _sliding expiration_. Т.е. если на сервер поступает новый http-запрос и текущий токен уже протух больше, чем на половину, Identity обновляет его автоматически. Если клиент обладает информацией о том, сколько времени осталось токену (из заголовка `ExpiredAfter`), а также знает Timeout из настроек сервера, то он может рассчитать когда сработает механизм регенерации токена и послать вспомогательный запрос (ping), единственной ценностью которого является принуждение Identity к регенерации токена.

>Имеется ввиду ситуация, когда браузерный код понимает, что пользователь выполняет некоторую активность на странице, например, осуществляет фильтрацию данных в таблице закэшированной браузером.

Например, пользователь нажал кнопку "Отсортировать" и содержимое таблицы автоматически обновилось. Это действие - явное проявление активности пользователя и должно сбрасывать тайм-аут бездействия. Именно для подобных ситуаций и нужен ping с учётом ExpiredAfter. Именно эта ситуация не позволяет просто использовать поле "Refresh" в MIME-заголовке.

### Оптимальное решение

Исполняемое в браузере приложение может не осуществлять контроль активности пользователя, поскольку это может быть достаточно затратно. Более элегантным решением может быть срабатывание таймера за 15 секунд до стухания токена, отображение модального окна "Продлить сессии" с обратным отсчётом в 10 секунд. Если пользователь нажимает кнопку "Продолжить", то браузер посылает сообщение ping и обновляет токен. Если кнопка "Продолжить" не нажимается, то осуществляется "жесткий" выход из клиентской сессии.

Пятисекундное расхождение необходимо для того, чтобы нивелировать возможные потери времени на транспортировку сообщений. Другими словами - это небольшой запас по времени.

## Anti-Forgery Token

Anti-Forgery Token является парой связанных значений, одна часть которого хранится в Cookie, а вторая на HTML-странице и включается в Post-запрос.

Обычно вторая часть определена на странице как:

```html
<input name="__RequestVerificationToken" …>
```

Значение включается либо в поле запроса, либо в дополнительное поле MIME-заголовка.

Сервер использует первую часть из Cookie и вторую часть из http-запроса и при нарушении криптографической связанности отвергает запрос. Защита рабоает в тех случаях, когда злоумышленник смог скопировать cookie тем, или иным способом и отправить его в поддельном запросе. Поскольку злоумышленник не имеет токене текущей формы (из поля __RequestVerificationToken) и не может его подделать, хищение токена не позволяет получить доступ к пользовательским данным на сервере и выполнить операций от имени пользователя.

## Интеграция в систему: Blazor Wasm + ASP.NET Core 8

Первый этап - добавление поля "ExpiredAfter" в MIME-заголовок при вызове любого Endpoint API. Для этого следует поменять серверный "Program.cs":

```csharp
// Остаток срока действия токена аутентификации — в HTTP-заголовке "ExpiredAfter" (секунды).
// Оборачиваем существующий OnValidatePrincipal, а не заменяем Events целиком
// (options.Events = new CookieAuthenticationEvents {...} затёр бы проверку
// SecurityStampValidator, добавленную AddIdentity, — см. комментарий выше).
var validatePrincipal = options.Events.OnValidatePrincipal ?? (_ => Task.CompletedTask);
options.Events.OnValidatePrincipal = async context =>
{
    await validatePrincipal(context);

    if (context.Principal is null)
        return; // SecurityStampValidator отклонил билет — заголовок не имеет смысла

    var expiresUtc = context.Properties.ExpiresUtc;
    if (expiresUtc is null)
        return;

    var remaining = expiresUtc.Value - DateTimeOffset.UtcNow;

    // При перевыпуске Ticket-а в конце этого же запроса (sliding expiration
    // или SecurityStampValidator) клиент фактически получит полный срок жизни.
    // Сообщаем его, а не "остаток до обновления", иначе клиент разлогинится,
    // несмотря на обновлённую куку.
    if (context.ShouldRenew
        || (options.SlidingExpiration
            && context.Properties.IssuedUtc is not null
            && (context.Properties.AllowRefresh ?? true)
            && remaining <= options.ExpireTimeSpan / 2))
    {
        remaining = options.ExpireTimeSpan;
    }

    var secondsLeft = (int)remaining.TotalSeconds;
    if (secondsLeft > 0)
        context.HttpContext.Response.Headers["ExpiredAfter"] = $"{secondsLeft}";
};
```

>Можно было бы реализовать добавление поля "ExpiredAfter" не в обработчике события OnValidatePrincipal(), а в Middleware - это было бы более понятно другим разработчикам, т.к. именно middleware чаще всего используется для модификации ответа сервера. Однако вариант с OnValidatePrincipal() всё же кажется более приоритетным, т.к. он не должен вызываться в случае, если пользователь не прошёл аутентификацию, т.е. если он является анонимным.

Второй этап - логирование полученного от сервера поля "ExpiredAfter" на клиенте. Interceptor реализуется в отдельном helper-е - ExpiredAfterLoggingHandler:

```csharp
builder.Services
    .AddAuthorizationCore()
    .AddCascadingAuthenticationState()
    .AddApiAuthorization().Services
    .AddSingleton<AuthenticationStateProvider, PersistentAuthenticationStateProvider>()
    .AddSingleton(sp => new HttpClient(new ExceptionHttpClientHandler(
    new ExpiredAfterLoggingHandler(new HttpClientHandler()),
```

Реализация "ExpiredAfterLoggingHandler.cs":

```csharp
namespace ServicePartners.Client;

// Перехватчик ответов: сервер кладёт в заголовок "ExpiredAfter" остаток срока
// действия токена аутентификации (секунды) — см. OnValidatePrincipal в Program.cs сервера.
// Значение выводится в Developer Console браузера (Console.WriteLine в WASM идёт в консоль).
public class ExpiredAfterLoggingHandler(HttpMessageHandler httpMessageHandler) : DelegatingHandler(httpMessageHandler)
{
    protected override async Task<HttpResponseMessage> SendAsync(
        HttpRequestMessage request, 
        CancellationToken cancellationToken
    )
    {
        var response = await base.SendAsync(request, cancellationToken);

        if (response.Headers.TryGetValues("ExpiredAfter", out var values))
        {
            var raw = values.FirstOrDefault();

            if (int.TryParse(raw, out var seconds) && seconds > 0)
            {
                var timeLeft = TimeSpan.FromSeconds(seconds);
                Console.WriteLine(
                    $"[ExpiredAfter] Токен истечёт через {seconds} с ({(int)timeLeft.TotalMinutes:D2}:{timeLeft.Seconds:D2})");
            }
            else if (!string.IsNullOrEmpty(raw))
            {
                Console.WriteLine($"[ExpiredAfter] {raw}");
            }
        }

        return response;
    }
}
```

Т.е. схема следующая:

- сервер вычисляет оставшееся время жизни Token-а и добавляет его в "ExpireAfter"
- клиентское приложение перехватывает обращения к Endpoints API, извлекает "ExpireAfter"
- клиентское приложение при получении "ExpireAfter" перезапускает таймер истечения аунетификационного токена каждый раз, когда видит в MIME-заголовке поле "ExpireAfter". При аутентификации такое поле прилетает
- когда таймер срабатывает, код "выбивает" пользователя из сессии
- если пользователь сам выполняет Logout, то таймер останавливается

Улучшенная схема (дополнение):

- таймер "ExpireAfter" срабатывает за 15 секунд до протухания таймера
- запускается 10 секундный обратный отсчёт в модальном окне
- если пользователь нажимает кнопку "Продолжить", то frontend посылает на сервер ping-запрос, что приводит к обновлению токена и откату "ExpireAfter" к начальному значению
- если пользователь не нажимает кнопку "Продолжить", то срабатывает код, который "выбивает" пользователя из сессии явным образом, в том числе, перезапуская приложение в анонимном режиме

### Ошибочный выбор выполнения периодических проверок в SPCD (исправлено)

В Wasm-приложении требуется выполнить действия связанные с приближением Expired-состояния Authentication Token.

Корректное техническое решение - использовать таймер. Пример кода:

```csharp
private System.Threading.Timer _timer;

protected override void OnInitialized()
{
    _timer = new System.Threading.Timer(_ =>
    {
        // Важно: вызов должен быть в контексте синхронизации Blazor
        InvokeAsync(() =>
        {
            Counter++;
            StateHasChanged();
        });
    }, null, 0, 1000);
}

public void Dispose() => _timer?.Dispose();
```

**Таймеры сами по себе лёгкие**; проблема возникает, если в тике делают тяжёлые операции или частые запросы.

Поток/Task — это механизм, управляемый задачей (работой). Он говорит: "Выполни эту тяжелую работу, и сообщи, когда она будет завершена". Соответственно, использовать рабочий поток для выполнения той же самой операции подготовки к "протуханию" токена - ошибочное решение. Создание потока выглядит следующим образом:

```csharp
private async void HandleButton_Click()
{
    // UI не блокируется, пока идет расчет
    var result = await Task.Run(() => 
    {
        // Тяжелая операция: например, сложный математический расчет
        return HeavyCalculation.Execute(); 
    });

    // После завершения работы, результат попадает обратно в UI-поток
    _result = result;
    StateHasChanged(); // Blazor автоматически перерисуется
}
```

В SPCD, замена потока на таймер была успешно осуществлена.

### Реализация механизма в других эко-системах

Описанный выше механизм был реализован в друх разных прилоржениях, на React и Blazor.

Что касается простоты кода, то решение на Blazor показалось более интересным, читаемым и компактным. В частности, в React-приложении пришлось создавать отдельную прослойку для обработки ответов сервера и явным образом отправлять запросы через неё, тогда как в Blazor interceptor доступен "из коробки".

В Blazor цепочка обработчиков ответа сервера в Blazor:

```csharp
builder.Services
    //...
    .AddSingleton(sp => new HttpClient(new ExceptionHttpClientHandler(
        new ExpiredAfterLoggingHandler(new HttpClientHandler()),
```

Непосредственно Interceptor выглядит следующим образом:

```csharp
namespace ServicePartners.Client;

public class ExpiredAfterLoggingHandler(HttpMessageHandler httpMessageHandler) : DelegatingHandler(httpMessageHandler)
{
    protected override async Task<HttpResponseMessage> SendAsync(HttpRequestMessage request, CancellationToken cancellationToken)
    {
        var response = await base.SendAsync(request, cancellationToken);

        if (response.Headers.TryGetValues("ExpiredAfter", out var values))
        {
            var raw = values.FirstOrDefault();

            if (int.TryParse(raw, out var seconds) && seconds > 0)
            {
                var timeLeft = TimeSpan.FromSeconds(seconds);
                Console.WriteLine(
                    $"[ExpiredAfter] Токен истечёт через {seconds} с ({(int)timeLeft.TotalMinutes:D2}:{timeLeft.Seconds:D2})");
            }
            else if (!string.IsNullOrEmpty(raw))
            {
                Console.WriteLine($"[ExpiredAfter] {raw}");
            }
        }

        return response;
    }
}
```

В React-приложении потребовалось создать обёртку apiFetch, которая должна использоваться в каждом вызове:

```js
export const logoutRequest = async (): Promise<void> => {
    try {
        await apiFetch('/api/auth/logout', { method: 'POST' });
    } catch {
        return;
    }
};
```

```js
export const apiFetch = async (
    input: RequestInfo | URL,
    init?: RequestInit,
): Promise<Response> => {
    const response = await fetch(input, init);
    const seconds = extractRemainingSeconds(response);

    if (seconds !== null) {
        console.info(`[auth] RemainingToExpire: ${seconds}s`);
        sessionRemainingListener?.(seconds);
    }

    return response;
};
```

Кажется, что для React-приложения необходимо делать больше работы, чем для Blazor-клиента. Больше информации доступно в моей [специализированной статье](https://gitverse.ru/Kerminator1973/ReactSPCD/content/master/docs/auth_token.md).
