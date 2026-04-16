# Next Steps

## Issues resolved
- Transformed Bookstore.Domain.csproj to net8.0
- Transformed Bookstore.Data.csproj to net8.0
- Transformed Bookstore.Web.csproj to net8.0
- Transformed Bookstore.Cdk.csproj to net8.0
- Transformed Bookstore.Domain.Tests.csproj to net8.0

## Summary

The transformation appears to have completed successfully. No build errors were detected across any of the projects in the solution:

- `Bookstore.Data`
- `Bookstore.Domain.Tests`
- `Bookstore.Cdk`
- `Bookstore.Web`
- `Bookstore.Domain`

The following steps outline how to validate, test, and deploy the migrated solution.

---

## 1. Restore Dependencies

Run a full NuGet package restore to ensure all dependencies are resolved correctly in the new target framework:

```bash
dotnet restore
```

Review the output for any warnings related to package compatibility or deprecated packages that may need to be updated.

---

## 2. Build the Solution

Perform a full solution build to confirm there are no compilation issues:

```bash
dotnet build --configuration Release
```

Address any warnings that surface during the build, particularly those related to nullable reference types or obsolete APIs, as these can indicate areas of the code that may behave differently under cross-platform .NET.

---

## 3. Run Unit Tests

Execute the test project to verify that existing functionality behaves as expected after the migration:

```bash
dotnet test app/Bookstore.Domain.Tests/Bookstore.Domain.Tests.csproj --configuration Release --verbosity normal
```

Review the test results carefully. Any failing tests should be investigated to determine whether they indicate a regression introduced by the migration or a pre-existing issue.

---

## 4. Verify Data Layer Behavior

Since `Bookstore.Data` handles data access, verify the following:

- **Database provider compatibility**: Confirm that the Entity Framework Core provider (or whichever ORM is in use) is compatible with the target .NET version.
- **Connection strings**: Ensure connection strings in configuration files (`appsettings.json`, environment variables, etc.) are correctly set for the target environment.
- **Migrations**: If Entity Framework Core is used, verify that existing migrations are intact and apply cleanly:

```bash
dotnet ef database update --project app/Bookstore.Data/Bookstore.Data.csproj --startup-project app/Bookstore.Web/Bookstore.Web.csproj
```

---

## 5. Validate the Web Application

Run the `Bookstore.Web` project locally to confirm it starts and operates correctly:

```bash
dotnet run --project app/Bookstore.Web/Bookstore.Web.csproj --configuration Release
```

Check the following:

- The application starts without runtime exceptions.
- Key routes and pages load as expected.
- Any static files, middleware, or configuration that was previously handled by `System.Web` or IIS-specific components has been correctly replaced with ASP.NET Core equivalents.

---

## 6. Review the CDK Project

The `Bookstore.Cdk` project likely defines infrastructure. Review it to ensure:

- Any environment-specific configuration (regions, resource names, environment variables) reflects the target deployment environment.
- The CDK project references the correct build output paths for the web application if it packages or deploys it.

---

## 7. Cross-Platform Verification

If the intent is to run on a non-Windows OS, test the application on the target operating system (Linux or macOS) to catch any remaining platform-specific issues such as:

- **File path separators**: Ensure no hardcoded backslashes (`\`) are used in path construction. Use `Path.Combine` instead.
- **Case sensitivity**: Linux file systems are case-sensitive. Verify that file references, view names, and static asset paths use consistent casing.
- **Windows-only APIs**: Check for any remaining usage of Windows Registry, `System.Drawing` (GDI+), or other Windows-specific libraries.

---

## 8. Review Configuration and Secrets

Ensure that configuration previously stored in `Web.config` or `App.config` has been fully migrated to `appsettings.json` or environment variables, and that no sensitive values are hardcoded.