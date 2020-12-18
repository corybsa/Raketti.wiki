This attribute can be added to any Blazor component, and can also be added to individual methods.

## Examples
### No Parameters
This directive can be used without parameters like so:
```C#
@page "/counter"
@attribute [Authorize]

<h1>Counter</h1>

<p>Current count: @currentCount</p>

<button class="btn btn-primary" @onclick="IncrementCount">Click me</button>

@code {
    private int currentCount = 0;

    private void IncrementCount()
    {
        currentCount += 2;
    }
}
```
This will restrict the page to logged in users.

### Policy Parameter
```C#
@page "/counter"
@attribute [Authorize(Policy = Policies.IsTeacher)]
@using Auth

<h1>Counter</h1>

<p>Current count: @currentCount</p>

<button class="btn btn-primary" @onclick="IncrementCount">Click me</button>

@code {
    private int currentCount = 0;

    private void IncrementCount()
    {
        currentCount += 2;
    }
}
```
In this example we're using the `[Authorize]` directive as a page guard which will let users with the Teacher, Admin, and Global Admin roles view the page.