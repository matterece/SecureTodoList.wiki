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
    using System.ComponentModel.DataAnnotations;

    namespace SecureTodoList.Api.Models
    {
        public class TodoItem
        {
            public int Id { get; set; }

            public string UserId { get; set; }

            public string Title { get; set; }

            [DataType(DataType.Date)]
            public DateTime DueDate { get; set; }

            public bool IsDone { get; set; } = false;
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

### Controller Setup

1. Add a new file called ```TodoContoller.cs``` and add the database context.
    ```csharp
    using Microsoft.AspNetCore.Mvc;
    using SecureTodoList.Api.Data;

    namespace SecureTodoList.Api.Controllers
    {
        [Route("api/[controller]")]
        [ApiController]
        public class TodoController : ControllerBase
        {
            private readonly ApplicationDbContext _context;

            public TodoController(ApplicationDbContext context)
            {
                _context = context;
            }
        }
    }
    ```

2. Add a new ```Get``` method that returns all items.
    ```csharp
    // GET api/todo
    [HttpGet]
    public async Task<IActionResult> Get()
    {
        var items = await _context.TodoItems.Where(t => !t.IsDone).ToListAsync();

        return Ok(items);
    }
    ```

    Notice that there is a ```Where``` clause that just states that we will only get the todoitems which are not yet done.

3. Add a new ```Post``` method that creates a new item once called. It will take in a ```TodoItem``` as a parameter.
    ```csharp
    // POST api/todo
    [HttpPost]
    public async Task<IActionResult> Post([FromBody] TodoItem newItem)
    {
        newItem.UserId = null;

        _context.Entry(newItem).State = EntityState.Added;

        var ok = await _context.SaveChangesAsync();
        if (ok.Equals(1))
        {
            // Will return the newly created item.
            return Ok(newItem);
        }
        else
        {
            return BadRequest();
        }
    }
    ```

    We are writing ```newItem.UserId = null``` because it should not contain anything yet since the current user's ID will fill that later.

4. Add a new ```PutMarkDone``` method that will set the ```IsDone``` property of a todo item to ```true```.
    ```csharp
    // PUT api/todo/markdone/{id}
    [HttpPut("markdone/{id}")]
    public async Task<IActionResult> PutMarkDone(int id)
    {
        var item = await _context.TodoItems.FirstOrDefaultAsync(t =>t.Id == id);
        if (item == null)
        {
            return NotFound();
        }
        item.IsDone = true;
        _context.Entry(item).State = EntityState.Modified;
        var ok = await _context.SaveChangesAsync();
        if (ok.Equals(1))
        {
            return Ok();
        }
        else
        {
            return StatusCode(500);
        }
    }
    ```

Optionally, you can add ```GetById``` or ```Delete``` methods, but so far we will not be using it in our application.

5. Run the app and test it either through the SwaggerUI or through tools such as [Postman](https://www.postman.com/) or [Insomnia](https://insomnia.rest/).
    
    ![Screenshot of SwaggerUI](./Images/Swagger1.png "Screenshot of SwaggerUI")

    ![Screenshot of Postman](./Images/Postman1.png "Screenshot of Postman")

A couple of things to notice here, ```userId``` is null, since we will be adding that later once we have the users. Also, the ```dueDate``` looks weird even though we specified in the class that it is a Date. It is fine since we are letting EntityFramework manage our code.