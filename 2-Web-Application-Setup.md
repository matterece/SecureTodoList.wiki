### Creating the ASP.NET Core web application.

For this project, we will be using the .NET Core WebApp template which uses Razor pages. Other webapps can be used such as MVC, Blazor or even Javascript frameworks.

1. Create a new WebApp using Visual Studio or the command-line.
    ```
    dotnet new webapp -n SecureTodoList.Web
    ```

2. Modify the ```Properties\appsettings.json``` so the app will run on port ```5002```.
    ```json
    "SecureTodoList.Web": {
      "commandName": "Project",
      "launchBrowser": true,
      "applicationUrl": "https://localhost:5002",
      "environmentVariables": {
        "ASPNETCORE_ENVIRONMENT": "Development"
      }
    }
    ```

3. Right-click on the Solution and click on *Set Startup Projects* and set the three projects to ```Start```.

  ![Screenshot of the Startup Projects](./Images/SetStartupProjects1.png "Screenshot of the Startup Projects")

4. Create a new *Model* folder and add a ```TodoItem.cs``` class inside. Although we can just reference the TodoItem class inside the API project, we should know that they have different responsibilities and in the real world, they will be separate.
    ```csharp
    using System;
    using System.ComponentModel.DataAnnotations;

    namespace SecureTodoList.Api.Models
    {
        public class TodoItem
        {
            public int Id { get; set; }

            public string UserId { get; set; }

            [Required]
            public string Title { get; set; }

            [Required]
            [DataType(DataType.Date)]
            public DateTime DueDate { get; set; }

            public bool IsDone { get; set; } = false;
        }
    }
    ```

    Notice that we added the ```[Required]``` attributes on top since we will be needing this to validate the forms later.

For the next steps, you can choose either to replace the homepage for the actual todo application, or you can create a separate page for that. For this application, I will be creating a separate one.

### Getting the todo items from the database

5. Add a new list item in ```Index.cshtml``` inside the Pages folder.
    ```html
    <!-- some code above -->
    <div class="navbar-collapse collapse d-sm-inline-flex flex-sm-row-reverse">
        <ul class="navbar-nav flex-grow-1">
          <li class="nav-item">
              <a class="nav-link text-dark" asp-area="" asp-page="/Index">Home</a>
          </li>
          <li class="nav-item">
              <a class="nav-link text-dark" asp-area="" asp-page="/Privacy">Privacy</a>
          </li>
          <li class="nav-item">
              <a class="nav-link text-dark" asp-area="" asp-page="/Todo/Index">Todo</a>
          </li>
      </ul>
    </div>
    <!-- some code below -->
    ```

6. Create a new *Todo* folder inside the *Pages* folder. Then add a new ```Index.cshtml``` inside it and a new ```Index.cshtml.cs``` file inside.

    ```html
    @page
    @model SecureTodoList.Web.Pages.Todo.IndexModel
    @{
        ViewData["Title"] = "Index";
    }

    <h1>My Todo List</h1>

    @if (Model.TodoItems.Count > 0)
    {
    <div>
        <table class="table table-bordered">
            <thead>
                <tr>
                    <th></th>
                    <th>Title</th>
                    <th>Due Date</th>
                </tr>
            </thead>
            <tbody>
                @foreach (var item in Model.TodoItems)
                {
                    <tr>
                        <td>
                            <button class="btn btn-danger btn-sm">x</button>
                        </td>
                        <td>@Html.DisplayFor(m => item.Title)</td>
                        <td>@Html.DisplayFor(m => item.DueDate)</td>
                    </tr>
                }
            </tbody>
        </table>
    </div>
    }
    else
    {
    <div class="container">
        <h3>There are no items yet!</h3>
    </div>
    }
    ```


    This is a special flavor of HTML built for .NET. As we can see there is a foreach loop that will loop through the TodoItems stored in our page model and will generate a new row for each item.

    Next, edit the ```Index.cshtml.cs``` file.

    ```csharp
    using System;
    using System.Collections.Generic;
    using System.Net.Http;
    using System.Threading.Tasks;
    using Microsoft.AspNetCore.Mvc;
    using Microsoft.AspNetCore.Mvc.RazorPages;
    using Newtonsoft.Json;
    using SecureTodoList.Web.Models;

    namespace SecureTodoList.Web.Pages.Todo
    {
        public class IndexModel : PageModel
        {
            private readonly IHttpClientFactory _clientFactory;

            public List<TodoItem> TodoItems { get; set; } = new List<TodoItem>();

            public IndexModel(IHttpClientFactory clientFactory)
            {
                _clientFactory = clientFactory;
            }

            public async Task OnGet()
            {
                using (var client = _clientFactory.CreateClient())
                {
                    var response = await client.GetAsync("https://localhost:5001/api/todo");

                    if (!response.IsSuccessStatusCode)
                    {
                        throw new Exception(response.ReasonPhrase);
                    }
                    else
                    {
                        var message = await response.Content.ReadAsStringAsync();

                        TodoItems = JsonConvert.DeserializeObject<List<TodoItem>>(message);
                    }
                }
            }

        }
    }
    ``` 

    The ```IHttpClientFactory``` just helps us in creating ```HttpClient``` for us to use. 

    Run the application. If there are no items yet, create an item through the SwaggerUI since we are adding the creation of items function later.

    ![Screenshot of the Todo Homepage](./Images/AppScreenshots/TodoHome1.png "Screenshot of the Todo Homepage")