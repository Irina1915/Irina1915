<div align="center">
  <img src="https://media.tenor.com/D6hgZ03QdtMAAAAi/bts-cats-cat.gif" width="300"/>
  </br>
  </br>
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=37&pause=500&color=F26192&center=true&random=false&height=150&lines=Hi,%20I'm%20Irina1915!" alt="hi" />
  <br>
  <img src="https://media.tenor.com/hcI3W7YppHEAAAAi/flowers-glitter.gif" width="115"/>
</div>

namespace Exam21App.Models;




builder.Services.AddSingleton<DataService>();



using Exam21App.Services;








@page
@model IndexModel
@{
    ViewData["Title"] = "Учёт слушателей";
}

<h1>Учёт слушателей и оплат</h1>

<div class="stats">
    <p><b>Статистика:</b></p>
    <p>Всего слушателей: @Model.TotalStudents</p>
    <p>Количество неоплаченных: @Model.UnpaidCount</p>
    <p>Сумма неоплаченных (руб.): @Model.UnpaidSum</p>
    <p>Общая сумма (руб.): @Model.TotalSum</p>
</div>

<form method="get">
    <label>Курс:
        <select name="courseId">
            <option value="">Все</option>
            @foreach (var c in Model.Courses)
            {
                <option value="@c.Id" selected="@(Model.CourseFilter == c.Id.ToString())">@c.Name</option>
            }
        </select>
    </label>
    <label>Оплата:
        <select name="paymentStatus">
            <option value="">Все</option>
            <option value="Оплачено" selected="@(Model.StatusFilter == "Оплачено")">Оплачено</option>
            <option value="Не оплачено" selected="@(Model.StatusFilter == "Не оплачено")">Не оплачено</option>
        </select>
    </label>
    <button type="submit">Фильтр</button>
    <a href="/">Сброс</a>
</form>

<table>
    <thead>
        <tr>
            <th>№</th><th>Слушатель</th><th>Курс</th><th>Дата</th><th>Стоимость</th><th>Статус</th><th>Действие</th>
        </tr>
    </thead>
    <tbody>
    @{ int i = 1; }
    @foreach (var s in Model.Students)
    {
        <tr>
            <td>@i</td>
            <td>@s.FullName</td>
            <td>@s.CourseName</td>
            <td>@s.StartDate</td>
            <td>@s.Price</td>
            <td>@s.PaymentStatus</td>
            <td>
                <form method="post" asp-page-handler="Toggle" asp-route-id="@s.Id">
                    <button type="submit">@(s.PaymentStatus == "Оплачено" ? "Отменить" : "Оплатить")</button>
                </form>
            </td>
        </tr>
        i++;
    }
    </tbody>
</table>

<div class="form-container">
    <h2>Добавить слушателя</h2>
    @if (!string.IsNullOrEmpty(Model.Error))
    {
        <p style="color:red;">@Model.Error</p>
    }
    <form method="post" asp-page-handler="Add">
        <label>ФИО: <input name="fullName" required /></label><br><br>
        <label>Курс:
            <select name="courseId">
                @foreach (var c in Model.Courses)
                {
                    <option value="@c.Id">@c.Name (@c.Price руб.)</option>
                }
            </select>
        </label><br><br>
        <label>Оплата:
            <select name="paymentStatus">
                <option value="Не оплачено">Не оплачено</option>
                <option value="Оплачено">Оплачено</option>
            </select>
        </label><br><br>
        <button type="submit">Добавить</button>
    </form>
</div>

<style>
    body { font-family: Arial; margin: 20px; }
    table { border-collapse: collapse; width: 100%; margin: 20px 0; }
    th, td { border: 1px solid #ccc; padding: 8px; }
    th { background: #f4f4f4; }
    .stats { background: #eef; padding: 10px; border: 1px solid #99c; margin-bottom: 20px; }
</style>

using Microsoft.AspNetCore.Mvc;
using Microsoft.AspNetCore.Mvc.RazorPages;
using Exam21App.Models;
using Exam21App.Services;

namespace Exam21App.Pages;

public class IndexModel : PageModel
{
    private readonly DataService _dataService;

    public IndexModel(DataService dataService)
    {
        _dataService = dataService;
    }

    public List<Course> Courses { get; set; } = new();
    public List<StudentView> Students { get; set; } = new();

    public int TotalStudents { get; set; }
    public int UnpaidCount { get; set; }
    public int UnpaidSum { get; set; }
    public int TotalSum { get; set; }

    [BindProperty(SupportsGet = true)]
    public string CourseFilter { get; set; } = "";

    [BindProperty(SupportsGet = true)]
    public string StatusFilter { get; set; } = "";

    [TempData]
    public string? Error { get; set; }

    public void OnGet()
    {
        var data = _dataService.Load();
        Courses = data.Courses;

        // Фильтрация
        Students = data.Students
            .Select(s => new StudentView
            {
                Id = s.Id,
                FullName = s.FullName,
                PaymentStatus = s.PaymentStatus,
                Course = data.Courses.FirstOrDefault(c => c.Id == s.CourseId)
            })
            .Where(s => s.Course != null)
            .Where(s => string.IsNullOrEmpty(CourseFilter) || s.Course!.Id.ToString() == CourseFilter)
            .Where(s => string.IsNullOrEmpty(StatusFilter) || s.PaymentStatus == StatusFilter)
            .Select(s => new StudentView
            {
                Id = s.Id,
                FullName = s.FullName,
                PaymentStatus = s.PaymentStatus,
                CourseName = s.Course!.Name,
                StartDate = s.Course.StartDate,
                Price = s.Course.Price
            })
            .ToList();

        // Статистика по всем данным
        TotalStudents = data.Students.Count;
        UnpaidCount = data.Students.Count(s => s.PaymentStatus == "Не оплачено");
        UnpaidSum = data.Students
            .Where(s => s.PaymentStatus == "Не оплачено")
            .Sum(s => data.Courses.FirstOrDefault(c => c.Id == s.CourseId)?.Price ?? 0);
        TotalSum = data.Students
            .Sum(s => data.Courses.FirstOrDefault(c => c.Id == s.CourseId)?.Price ?? 0);
    }

    public IActionResult OnPostToggle(int id)
    {
        var data = _dataService.Load();
        var student = data.Students.FirstOrDefault(s => s.Id == id);
        if (student != null)
        {
            student.PaymentStatus = student.PaymentStatus == "Оплачено" ? "Не оплачено" : "Оплачено";
            _dataService.Save(data);
        }
        return RedirectToPage();
    }

    public IActionResult OnPostAdd(string fullName, int courseId, string paymentStatus)
    {
        // Серверная валидация
        if (string.IsNullOrWhiteSpace(fullName) || fullName.Trim().Length < 5 || !fullName.Contains(' '))
        {
            Error = "Некорректное ФИО (минимум 5 символов и наличие пробела)";
            return RedirectToPage();
        }

        if (paymentStatus != "Оплачено" && paymentStatus != "Не оплачено")
        {
            Error = "Некорректный статус оплаты";
            return RedirectToPage();
        }

        var data = _dataService.Load();
        if (!data.Courses.Any(c => c.Id == courseId))
        {
            Error = "Несуществующий курс";
            return RedirectToPage();
        }

        var newId = data.Students.Any() ? data.Students.Max(s => s.Id) + 1 : 1;
        data.Students.Add(new Student
        {
            Id = newId,
            FullName = fullName.Trim(),
            CourseId = courseId,
            PaymentStatus = paymentStatus
        });
        _dataService.Save(data);
        return RedirectToPage();
    }
}

public class StudentView
{
    public int Id { get; set; }
    public string FullName { get; set; } = "";
    public string PaymentStatus { get; set; } = "";
    public Course? Course { get; set; }
    public string CourseName { get; set; } = "";
    public string StartDate { get; set; } = "";
    public int Price { get; set; }
}



public class Student
{
    public int Id { get; set; }
    public string FullName { get; set; } = "";
    public int CourseId { get; set; }
    public string PaymentStatus { get; set; } = "Не оплачено";
}


using System.Text.Json;
using Exam21App.Models;

namespace Exam21App.Services;

public class DataService
{
    private readonly string _filePath;
    private readonly JsonSerializerOptions _options = new JsonSerializerOptions
    {
        WriteIndented = true,
        Encoder = System.Text.Encodings.Web.JavaScriptEncoder.UnsafeRelaxedJsonEscaping
    };

    public DataService(IWebHostEnvironment env)
    {
        _filePath = Path.Combine(env.ContentRootPath, "data.json");
        Init();
    }

    public class AppData
    {
        public List<Course> Courses { get; set; } = new();
        public List<Student> Students { get; set; } = new();
    }

    private void Init()
    {
        if (!File.Exists(_filePath))
        {
            var data = new AppData
            {
                Courses = new List<Course>
                {
                    new() { Id = 1, Name = "Основы Python", Teacher = "Орлов А.В.", StartDate = "02.12.2024", Price = 15000, Status = "Набор" },
                    new() { Id = 2, Name = "Веб-дизайн", Teacher = "Соколова И.Н.", StartDate = "05.12.2024", Price = 12000, Status = "Идёт" },
                    new() { Id = 3, Name = "Администрирование", Teacher = "Петров В.С.", StartDate = "09.12.2024", Price = 20000, Status = "Завершён" }
                },
                Students = new List<Student>
                {
                    new() { Id = 1, FullName = "Иванов И.И.", CourseId = 1, PaymentStatus = "Оплачено" },
                    new() { Id = 2, FullName = "Петрова А.С.", CourseId = 1, PaymentStatus = "Не оплачено" },
                    new() { Id = 3, FullName = "Сидоров П.П.", CourseId = 2, PaymentStatus = "Не оплачено" },
                    new() { Id = 4, FullName = "Кузнецова Е.В.", CourseId = 2, PaymentStatus = "Оплачено" },
                    new() { Id = 5, FullName = "Смирнов Д.А.", CourseId = 3, PaymentStatus = "Оплачено" },
                    new() { Id = 6, FullName = "Волкова Н.М.", CourseId = 1, PaymentStatus = "Не оплачено" },
                    new() { Id = 7, FullName = "Морозов К.Л.", CourseId = 3, PaymentStatus = "Не оплачено" }
                }
            };
            Save(data);
        }
    }

    public AppData Load()
    {
        var json = File.ReadAllText(_filePath);
        return JsonSerializer.Deserialize<AppData>(json, _options) ?? new AppData();
    }

    public void Save(AppData data)
    {
        var json = JsonSerializer.Serialize(data, _options);
        File.WriteAllText(_filePath, json);
    }
}


namespace Exam21App.Models;

public class Course
{
    public int Id { get; set; }
    public string Name { get; set; } = "";
    public string Teacher { get; set; } = "";
    public string StartDate { get; set; } = "";
    public int Price { get; set; }
    public string Status { get; set; } = "";
}
