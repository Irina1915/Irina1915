<div align="center">
  <img src="https://media.tenor.com/D6hgZ03QdtMAAAAi/bts-cats-cat.gif" width="300"/>
  </br>
  </br>
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=37&pause=500&color=F26192&center=true&random=false&height=150&lines=Hi,%20I'm%20Irina1915!" alt="hi" />
  <br>
  <img src="https://media.tenor.com/hcI3W7YppHEAAAAi/flowers-glitter.gif" width="115"/>
</div>

namespace Exam21App.Models;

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
