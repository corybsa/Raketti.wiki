## Description
The flyout is a panel that flies out from the right hand side of the page. It is used for data manipulations by the user. The underlying code can be found in [IFlyoutService.cs](https://github.com/corybsa/Raketti/blob/main/Raketti/Client/Services/IFlyoutService.cs), [FlyoutService.cs](https://github.com/corybsa/Raketti/blob/main/Raketti/Client/Services/FlyoutService.cs) and [Flyout.razor](https://github.com/corybsa/Raketti/blob/main/Raketti/Client/Shared/Flyout.razor). The flyout can be injected into a Razor component with the directive
```C#
@inject Services.IFlyoutService Flyout
```
There's a lot of magic to passing data to the content of the flyout, however it is done automatically and how to access the data is described below.

## Usage
The flyout has a few basic methods, such as `Open` and `Close`, which do exactly as the names suggest. `Open` has a few things that are noteworthy. Open has two signatures:
```C#
public void Open(string title, Type content);
public void Open<T>(string title, Type content, T data);
```
The first opens a flyout with the specified title and content, the second does the same except you can pass data to the content.

First let's talk about `Open(string, Type)`. To use this simply call `Flyout.Open("Title of flyout", typeof(TestFlyoutContent))`. This will open a flyout with the text "Title of flyout" in the header of the flyout and use the `TestFlyoutContent` Razor component as the content.

The second version of `Open` requires one extra step on the content component. It requires adding a parameter. So if we wanted to pass a `User` object to the `TestFlyoutContent` component then we need to define a parameter on the component:
```C#
@using Raketti.Shared

<p>User ID: @Data.UserId</p>
<p>First name: @Data.FirstName</p>
<p>Last name: @Data.LastName</p>
<p>Username: @Data.Username</p>
<p>Role ID: @Data.RoleId</p>
<p>Email: @Data.Email</p>
<p>Title: @Data.Title</p>
<p>Is Active: @Data.IsActive</p>

@code {
    // This is where the magic happens
    [Parameter]
    public User Data { get; set; }
}
```
And we'd call the `Open` method like so:
```C#
var user = UserService.user;
Flyout.Open("My awesome flyout", typeof(TestFlyoutContent), user);
```