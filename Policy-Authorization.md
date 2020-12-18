Policies can be used to authorize users to view certain pages and restrict actions on pages. The only drawback is that only one policy can be used at a time. We'll discuss a workaround later.

## Anatomy
Policies are defined in `Auth/Policies.cs` as constant strings:
```C#
public static class Policies
{
    public const string IsGlobalAdmin = "IsGlobalAdmin";
    public const string IsAdmin = "IsAdmin";
    public const string IsTeacher = "IsTeacher";
}
```

Each requirement is then defined and handled in separate files for the policy. These files should go in the `Client/Auth` folder. Let's take a look at `TeacherRequirement.cs`:
```C#
public class TeacherRequirement : AuthorizationHandler<TeacherRequirement>, IAuthorizationRequirement
{
    protected override Task HandleRequirementAsync(AuthorizationHandlerContext context, TeacherRequirement requirement)
    {
        try
        {
            var roleId = int.Parse(context.User.FindFirst(c => c.Type == ClaimTypes.Role).Value);

            if (roleId == SystemRole.GlobalAdmin || roleId == SystemRole.Admin || roleId == SystemRole.Teacher)
            {
                context.Succeed(requirement);
            }
        }
        catch (Exception)
        {
            context.Fail();
        }

        return Task.CompletedTask;
    }
}
```
This requirement checks if the user has *at least* the Teacher role. If the user has the Admin or Global Admin role then they still satisfy the requirement. This is the workaround for only being able to use one policy at a time: instead of being able to use 3 policies that checks for user role, create one policy that checks for 3 user roles.

Policies are then registered in `Client/Program.cs`:
```C#
// Set up policies and handlers
builder.Services.AddAuthorizationCore(config =>
{
    config.AddPolicy(Policies.IsGlobalAdmin, policy => policy.Requirements.Add(new GlobalAdminRequirement()));
    config.AddPolicy(Policies.IsAdmin, policy => policy.Requirements.Add(new AdminRequirement()));
    config.AddPolicy(Policies.IsTeacher, policy => policy.Requirements.Add(new TeacherRequirement()));
});
```

Then policies can be used on a component or method using the [`@attribute [Authorize] directive`](https://github.com/corybsa/Raketti/wiki/Authorize-attribute) like so:
```C#
@page "/counter"
@attribute [Authorize(Policy = Policies.IsTeacher)]
@using Auth

<h1>Counter</h1>

<p>Current count: @currentCount</p>

<button class="btn btn-primary" @onclick="IncrementCount">Click me</button>

@code {
    private int currentCount = 0;

    // restrict this particular method to admins
    [Authorize(Policy = Policies.IsAdmin)]
    private void IncrementCount()
    {
        currentCount += 2;
    }
}
```
This will restrict pages to users with the Teacher role and only let users with the Admin role to execute the `IncrementCount` method.