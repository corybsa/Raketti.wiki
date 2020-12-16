To set up automatic server refresh when changes have been made to files, in Visual Studio, open a Package Manager Console (Tools > NuGet Package Manager > Package Manager Console) and enter the following commands:
```
cd Raketti\Server
dotnet watch run
```

## Controllers
Controller classes can be decorated with the `[Auth]` attribute to require users to be authenticated to access any API in the file. If the class has the `[Auth]` attribute but certain APIs don't require authentication then individual endpoints can be decorated with the `[AllowAnonymous]` attribute. If an endpoint is restricted to certain roles then the `[Auth]` attribute will have to be used again on that endpoint. Examples can be found in the [TestController section](https://github.com/corybsa/Raketti/wiki/Raketti.Server#testcontroller).

### AuthController
This controller provides two API endpoints:
- `/api/auth`
  - Authenticates against Active Directory to verify username and password are correct, then calls a stored procedure to get full user information. Once that's done a JWT is generated and sent back to the client along with the user information.
- `/api/auth/check`
  - Gets user information associated with user id provided and sends user information back to client.

### TestController
The [TestController](https://github.com/corybsa/Raketti/blob/main/Raketti/Server/Controllers/TestController.cs) controller with a couple example APIs. A few notes on these: when passing roles to the `[Auth]` attribute the correct syntax is
```C#
[Auth(Roles = new int[] { 1, 2, 3 })]
```
or the shorthand version (with the keyword `int` omitted)
```C#
[Auth(Roles = new[] { 1, 2, 3 })]
```
Obviously it would be best to create a static class or an enum with roles defined and use that instead of magic numbers.

Another thing to note is that if a primitive is being sent to an API then the parameter for it must be decorated with the `[FromBody]` attribute:
```C#
[HttpGet("user-from-body")]
public async Task<IActionResult> GetUserFromBody([FromBody] int userId) // notice the attribute on the parameter
{
    var parameters = new DynamicParameters();
    parameters.Add("StatementType", 1);
    parameters.Add("UserId", userId);
    var response = await _helper.ExecStoredProcedure<User>("sp_Users", parameters);

    return Ok(response);
}
```

## Data
### AuthAttribute.cs
This defines an attribute to be used on API endpoints. It will check if a user is authenticated (has a valid JWT) and, optionally, check if the user has the correct roles. The attribute accepts a `Roles` parameter and if no roles are supplied then role checking is not performed. If an empty array is supplied then all roles will be rejected.

### Helper.cs
This file contains helper methods, most notably is `ExecStoredProcedure`.

#### ExecStoredprocedure
This method establishes a connection to the database, executes the specified stored procedure, closes the connection, and returns the data retrieved from the stored procedure.

Examples of how to use this method are below:
```C#
// no parameters
var response = await _helper.ExecStoredProcedure<User>("MyAwesomeSotredProcedure");

// with parameters
var parameters = new DynamicParameters();
parameters.Add("ParameterName", "parameter value");
var response = await _helper.ExecStoredProcedure<User>("MyAwesomeSotredProcedure");
```
The value of the parameters can be any primitive type.

### SqlConfiguration.cs
This is just to hold the SQL connection handle. This file should not have to be changed.

## appsettings.json
This contains app configuration strings. This file is not included in the project because it contains sensitive information. The following is a template of the file for use:
```json
{
    "ConnectionStrings": {
        "Dev": "user id=<USERID>;password=<PASSWORD>;database=<DATABASE>;data source=<SOURCE>; Column Encryption Setting=enabled",
        "Prod": "user id=<USERID>;password=<PASSWORD>;database=<DATABASE>;data source=<SOURCE>; Column Encryption Setting=enabled"
    },
    "AppSettings": {
        "Token": "SECRET TOKEN HERE"
    },
    "Logging": {
        "LogLevel": {
            "Default": "Information",
            "Microsoft": "Warning",
            "Microsoft.Hosting.Lifetime": "Information"
        }
    },
    "AllowedHosts": "*"
}

```
This file must be in the root of the Server solution. Just enter the proper credentials in the database connection string and come up with a super secure secret token.

## Program.cs
Contains basic bootstrapping code. This file shouldn't have to be touched.

## Startup.cs
This file defines everything the server needs to run smoothly and securely. The database configuration is defined here, along with JWT validation, secure cookies, and response headers to set up HSTS, CSP, and frame options.