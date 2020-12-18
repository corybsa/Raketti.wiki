It's possible to interact with JavaScript code using the `IJSRuntime` interface. But first thing's first: write your JS code and include it in the index.html file:

`utilities.js`
```JS
window.raketti = {
    getHeight: () => window.innerHeight,
    getWidth: () => window.innerWidth,
    registerResizeCallback: () => {
        window.addEventListener("resize", raketti.resized);
    },
    resized: () => {
        DotNet.invokeMethodAsync("Raketti.Client", "OnBrowserResize").then(data => data);
    }
};
```
This file defines a `raketti` property in the `window` object with some useful methods.

`BrowserService.cs`
```C#
public class BrowserService
{
    private readonly IJSRuntime _js;
    public static event Func<Task> OnResize;

    public BrowserService(IJSRuntime js)
    {
        _js = js;
    }

    [JSInvokable]
    public static async Task OnBrowserResize()
    {
        await OnResize?.Invoke();
    }

    public async Task<int> GetHeight()
    {
        return await _js.InvokeAsync<int>("raketti.getHeight");
    }

    public async Task<int> GetWidth()
    {
        return await _js.InvokeAsync<int>("raketti.getWidth");
    }
}
```
This file provides C# methods for calling and returning values from the JS methods we wrote earlier.

`Login.cs`
```C#
@page "/login"
@using Raketti.Shared
@inject Blazored.LocalStorage.ILocalStorageService LocalStorage
@inject AuthenticationStateProvider AuthStateProvider
@inject Services.IAuthService AuthService
@inject Services.BrowserService BrowserService
@inject IToastService ToastService
@inject NavigationManager NavigationManager
@inject Microsoft.JSInterop.IJSRuntime js

<div class="main" style="background-image: url('images/color_pencils_vertical.jpg'); background-size: 100%;">
    <div class="container-fluid">
        <div class="row align-items-center justify-content-center" style="height: @windowHeight">
            <div class="col-4">
                <div class="card">
                    <div class="card-body">
                        <EditForm Model="@user" OnValidSubmit="HandleLogin">
                            <DataAnnotationsValidator />
                            <div class="form-group">
                                <label for="username">Username</label>
                                <InputText id="username" @bind-Value="user.Username" class="form-control" />
                                <ValidationMessage For="@(() => user.Username)" />
                            </div>
                            <div class="form-group">
                                <label for="password">Password</label>
                                <InputText id="password" @bind-Value="user.Password" type="password" class="form-control" />
                                <ValidationMessage For="@(() => user.Password)" />
                            </div>
                            <button type="submit" class="btn btn-primary">Login</button>
                        </EditForm>
                    </div>
                </div>
            </div>
        </div>
    </div>
</div>

@code {
    private AuthInfo user = new AuthInfo();
    private string windowHeight;

    public async void HandleLogin()
    {
        var result = await AuthService.Login(user);

        if (result.Success)
        {
            // hopefully clear password from memory
            user.Password = null;
            Services.AuthService.IsLoggedIn = true;
            await LocalStorage.SetItemAsync<string>("userId", result.Data);
            await LocalStorage.SetItemAsync<string>("authToken", result.Message);
            await AuthStateProvider.GetAuthenticationStateAsync();
            NavigationManager.NavigateTo("");
        }
        else
        {
            ToastService.ShowError(result.Message);
        }
    }

    protected override async Task OnInitializedAsync()
    {
        // listen for browser resize
        Raketti.Client.Services.BrowserService.OnResize += BrowserHasResized;
        await js.InvokeAsync<object>("raketti.registerResizeCallback");

        var height = await BrowserService.GetHeight();
        windowHeight = $"{height}px";
    }

    private async Task BrowserHasResized()
    {
        int height = await BrowserService.GetHeight();
        windowHeight = $"{height}px";

        // let blazor know that the state changed so it rerenders the ui
        StateHasChanged();
    }
}
```
This is the login page. As you can see a bunch of services are injected into it, but the one we're interested in right now is `BrowserService`. One important line to pay attention to is
```C#
Raketti.Client.Services.BrowserService.OnResize += BrowserHasResized;
```
This line sets the browser resize event to the `BrowserHasResized` method and whenever the browser is resized this method will be called. Inside that method we can see the line
```C#
int height = await BrowserService.GetHeight();
```
which calls a method of the BrowserService that interfaces with JavaScript.

It may be unnecessary to explain the call stack, but it would look something like this:
1. Browser was resized
2. JS invokes `Raketti.Client::OnBrowserResize`
3. C# invokes the method assigned to `BrowserService::OnResize`, in this case `BrowserHasResized`
4. C# invokes `BrowserService::GetHeight`
5. C# invokes the JS method `raketti.getHeight`
6. JS returns the value of `window.innerHeight`
7. C# returns the value returned by `raketti.getHeight`
8. C# assigns the value to a CSS style

Once we have our value we can use it however we want, in this case the height of the browser is used as a dynamic style. Then we **must** call
```C#
StateHasChanged();
```
to tell Blazor that there are potential changes to the UI that should be redrawn.