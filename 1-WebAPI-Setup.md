## Creating the ASP.NET Core WebAPI

### Initial Project Setup and Database Setup.

1. Create the WebAPI by using Visual Studio or you can use the command line.
    ```
    dotnet new api -n SecureTodoList.Api
    ```
    *Optionally, you can add Swagger to document your API. Installation of Swagger will not be covered.*    

2. Make sure that it is running on port ```5001``` (```localhost:5001```). It is in order to avoid conflicts later since we are planning to run the IdentityServer4 host on port ```5000```.
Edit ```Properties/launchSettings.json``` of the WebAPI project.

    Edit the ```"applicationUrl"``` and set it to ```http://localhost:5001``` and remove ```"launchUrl"```

    ```json
    "SecureTodoList.Api": {
      "commandName": "Project",
      "launchBrowser": true,
      "applicationUrl": "https://localhost:5001",
      "environmentVariables": {
        "ASPNETCORE_ENVIRONMENT": "Development"
      }
    ```

3. Add the ```Microsoft.EntityFrameworkCore``` and ```Microsoft.EntityFrameworkCore.Tools``` NuGet package. Either through GUI package manager or through the commandline. For this project, we will be using SQLite. So we will be needing to install the ```Microsoft.EntityFrameworkCore.Sqlite``` as well.

4. The ```Microsoft.EntityFrameworkCore.Tools``` will be used to work with EntityFramework through the NuGet package manager. If you are using the command line, install the ```Microsoft.EntityFrameworkCore.Tools.DotNet``` to use ```dotnet-ef``` in the command line.

5. Create a new model/class. Add a ```TodoItem.cs``` file.
    ```csharp
    using System;

    namespace SecureTodoList.Api.Models
    {
        public class TodoItem
        {
            public int Id { get; set; }

            public string UserId { get; set; }

            public string Title { get; set; }

            public DateTime DueDate { get; set; }

            public bool IsDone { get; set; }
        }
    }
    ```

6. Add a connection string inside the ```appsettings.json``` file.
    ```json
    "ConnectionStrings": {
      "TodoDb": "Data Source=SecureTodoList.db;"
    }
    ```

7. Add a new class, the filename will be ```ApplicationDbContext.cs```

    Optionally you can place it inside a folder, such as ```Data``` folder.
    ```csharp
    using Microsoft.EntityFrameworkCore;

    namespace SecureTodoList.Api.Data
    {
        public class ApplicationDbContext : DbContext
        {
            public ApplicationDbContext(DbContextOptions options) : base(options) { }

            public DbSet<TodoItem> TodoItems { get; set; }
        }
    }
    ```

8. Edit the ```ConfigureServices``` method inside the  ```Startup.cs``` of the API.
    ```csharp
    services.AddDbContext<Data.ApplicationDbContext>(options => options.UseSqlite(Configuration.GetConnectionString("TodoDb")));
    ```

9. Open the Package Manager Console and enter the following:
    ```
    Add-Migration InitialMigration
    ```
    ```
    Update-Database
    ```

10. Check if your database is created with the correct tables. I am using [DB Browser for SQLite](https://sqlitebrowser.org/)

    ![Screenshot of the SecureTodoList.db](./Images/SecureTodoListDB_1.png "Screenshot of the SecureTodoList.db")


