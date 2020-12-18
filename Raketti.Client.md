## wwwroot
This folder is where third party JavaScript libraries can be placed for packages such as Kendo.

### The js folder
The `js` folder contains a file called `utilities.js`. There are some things that C# can't do. One of those things is listen to browser events such as window resize. The `utilities.js` file contains custom JavaScript functions that are exposed to C# through the [BrowserService](https://github.com/corybsa/Raketti/wiki/Raketti.Client#browserservice).

## Pages
This folder is where Razor components are created. Razor components can be decorated with directives. Common useful directives include the following:
- `@page "/counter"`
  - The `@page` directive defines the URL where the page can be accessed, also called a route. In this case the URL would be `example.com/counter`.
- [`@attribute [Authorize]`](https://github.com/corybsa/Raketti/wiki/Authorize-attribute)
  - The `@attribute` directive can be used to add many attributes to a Razor component. In this case it's adding the `[Authorize]` attribute which will make the page accessible only to users who have authenticated with the application.
  - This directive can also take a single [policy to enforce](https://github.com/corybsa/Raketti/wiki/Policy-Authorization).
  - This directive can be used on individual methods as well.
- `@using`
  - The `@using` directive allows the use of types in a namespace so that you do not have to qualify the use of a type in that namespace.
- `@inject IToastService ToastService`
  - The `@inject` directive is used for dependency injection. In this case the `@inject` directive is injecting the `IToastService` as `ToastService` and can be used in the Razor component to show a fancy message on the UI to the user.
  - This directive is how you can use services that are registered with the application.

## Services
Services are the middleware between the server and client. Services call APIs and return the data to the client. Services are broken up into two files, and interface and an implementation.

### Example
If we look at the `AuthService` service we'll see that there is an interface that defines two methods:
```C#
public interface IAuthService
{
    Task<AuthResponse<string>> Login(AuthInfo auth);
    Task<DbResponse<User>> Check(int userId);
}
```
The signature of the two methods is similiar, they both return a generic `Task`, however the type that we care about is the generic type defined for the `Task`. In the case of `Check` the type we care about is `DbResponse<User>`. If the call to `Check` is successful the data returned by the API will be of type `DbResponse<User>`.

Now let's look at the implementation:
```C#
public class AuthService : IAuthService
{
    private readonly HttpClient _http;

    public AuthService(HttpClient http)
    {
        _http = http;
    }

    public async Task<AuthResponse<string>> Login(AuthInfo auth)
    {
        var result = await _http.PostAsJsonAsync("api/auth", auth);
        return await result.Content.ReadFromJsonAsync<AuthResponse<string>>();
    }

    public async Task<DbResponse<User>> Check(int userId)
    {
        var result = await _http.PostAsJsonAsync("api/auth/check", userId);
        return await result.Content.ReadFromJsonAsync<DbResponse<User>>();
    }
}
```
Starting with the constructor, there is a little magic happening. `HttpClient` is being injected by Blazor. This happens automatically whenever `AuthService` is injected into a component.

The implementation of `Login` and `Check` are very similar, so let's just look at `Check` like we have been. We see that the method is invoking the `_http.PostAsJsonAsync` method, passing the URL of the API (defined on the server) and it's also passing the user id that we want to check. Once that operation has completed it will return the JSON content of the result with `result.Content.ReadFromJsonAsync<DbResponse<User>>()`. Notice the type given to `ReadFromJsonAsync` is the same as the return type of the `Check` method.

## Shared
The shared folder contains Razor components that are not pages, but components that may be used in multiple places. There's nothing stopping you from embedding a page into another page, but the convention is that if a component is going to be embedded in a page it should go into the shared folder.

### MainLayout.razor
This file contains the layout of the UI. Most notably, the side navigation, top bar, and [Flyout](https://github.com/corybsa/Raketti/wiki/Flyout) are declared here. This also uses the `TelerikLayout` which allows use of Telerik components.

## _Imports.razor
This file contains `@using` directives that will be global for the Client solution.

## App.razor
This is the root component. All other components are child components of this one and this is the component that is bootstrapped in [Program.cs](https://github.com/corybsa/Raketti/wiki/Raketti.Client#programcs). This file performs PageNotFound and Authorization operations. More specifically this file checks if the user is authenticated and, if not, shows the login page.

## CustomAuthStateProvider.cs
This is where the [JSON Web Token (JWT)](https://en.wikipedia.org/wiki/JSON_Web_Token) is checked. The JWT is used for API authentication and APIs that make use of the `Auth` attribute will check for a valid JWT.

## Program.cs
This contains the `Main` method of the Client solution. This is where services are registered for dependency injection.