# Asp.Net.Core.Web.Api.Template.With.Swagger
Şablon olarak kullanabileceğim SWAGGER ayarları yapılmış ASP.NET Core Web API uygulaması
### Controller Bilgileri
[Adding Swagger to ASP.NET Core Web API using XML Documentation](https://exceptionnotfound.net/adding-swagger-to-asp-net-core-web-api-using-xml-documentation/)

* Web API yazıyorsak `api/[controller]` diye gitmek isteriz bu yüzden controller üstünde Route özelliğine `api` ekleyelim:

```csharp
[Route("api/[controller]")]
[ApiController]
public class EmployeeController : ControllerBase
{
```

* Eğer action'a urlden parametre olarak veri geçirmek istiyorsak:
```csharp
[HttpGet]
[Route("byname/{firstName}/{lastName}")]
public ActionResult<string> GetByName(string firstName, string lastName)
{
```

##### Gönderilen Formun Büyüklüğünü Kısıtlamak
![image](https://user-images.githubusercontent.com/261946/70238375-32907b80-177a-11ea-9b74-bb32c839264f.png)

- Bir action Http'nin `POST` metoduyla çalışabilir ve URL adresi `[controller]/{predefinedId}` şeklinde olacaksa `[HttpPost("{predefinedId}")]` yeterlidir.
- Ancak bu action'a gelecek formun boyutunu 100M byte ile sınırlamak istersek `[RequestSizeLimit(100_000_000)]` yeterlidir.
- Eğer formun boyunu sınırsız hale getirmek istersek action metodunun üstüne aşağıdaki etiketi yazmak yeterlidir
```csharp
[HttpPost("{predefinedId}"), DisableRequestSizeLimit, RequestFormLimits(MultipartBodyLengthLimit = Int32.MaxValue, ValueLengthLimit = Int32.MaxValue)]
```
- Eğer sınırlamayı web.config veya startup.cs içinde yapmak istersek https://stackoverflow.com/questions/38698350/increase-upload-file-size-in-asp-net-core

### Routing
Kaynak: https://docs.microsoft.com/en-us/aspnet/core/fundamentals/routing?view=aspnetcore-3.1

Bir rota oluşturma prensibini MVC uygulamasında şu şekilde belirtiyoruz:
```csharp
app.UseMvc(routes =>
{
    routes.MapRoute("default", "{controller=Home}/{action=Index}/{id?}");
});
```

Bu yapıda bir adres oluşturmak için: 
```csharp
public class Url {
  .
  ..
  public virtual string Action (string actionName, string controllerName, object routeValues);
  ....
}

var link = Url.Action("ReadPost", "blog", new { id = 17, });
// Oluşan Adres: /blog/ReadPost/17
```

**cshtml Sayfalarımız** çağırıldığında rota bilgilerini sayfa içinde kullanabilmek için doğru parse etmemiz gerekiyor. 
Eğer uygun URL bilgisiyle bu sayfaları çağırmazsak hata alırız. 
Aşağıdaki `Product.cshtml` sayfasına `id` bilgisi mecburen  olmalı: `/Store/Product/18`

![image](https://user-images.githubusercontent.com/261946/70247037-baca4d00-1789-11ea-9fdb-c57753127c9a.png)

#### Rota Kısıtları
Rotamızın 
- int tipinde 
- en küçük 20 olması 
gerektiği gibi kısıtları birden fazla kısıtı : ile ayırarak ayarlayabiliriz.
```csharp
[Route("users/{id:int:min(20)}")]
public User GetUserById(int id) { }
```

String tipini belirtmeden doğrudan kısıtını yazabiliriz:
```csharp
[HttpGet]
[Route("myroute/{id:minlength(2)}")]
public IHttpActionResult KullaniciAdiBaslayan(string ileBaslayan) {...
```

###### Kısıtlar
![image](https://user-images.githubusercontent.com/261946/70248355-cf0f4980-178b-11ea-9400-b2a58234c1da.png)

###### Düzenli ifadeler kullanabiliriz
![image](https://user-images.githubusercontent.com/261946/70248486-07af2300-178c-11ea-9670-5292b1abc91e.png)


### Doğrulama (Validation) 
#### Entity Üstünde Validasyon
Bir MVC uygulamasındaki varlık sınıfı (entity) için validasyonu şu şekilde yazabiliriz:
```csharp
public class CinematicItem
{
   public int Id { get; set; }

   [Range(1,100)]
   public int Score { get; set; }

   [RegularExpression(@"^.{5,}$", ErrorMessage = "Minimum 3 characters required")]
   [Required(ErrorMessage = "Required")]
   [StringLength(30, MinimumLength = 3, ErrorMessage = "Invalid")]
   public string Title { get; set; }

   [StringLength(255)]
   public string Synopsis { get; set; }
  
   [DataType(DataType.Date)]
   [DisplayName("Available Date")]
   public DateTime AvailableDate { get; set; }


   /** 
    * https://stackoverflow.com/a/34238826/104085
    * RESOURCE üstünden hata mesajı okunduğunda ErrorMessageResourceType bilgisi verilir.
    * Resource şöyledir:
    *   "ThePasswordMustBeAtLeastCharactersLong" | "The password must be {1} at least {2} characters long"
    */
   [StringLength(16, 
                 ErrorMessageResourceName= "PasswordMustBeBetweenMinAndMaxCharacters", 
                 ErrorMessageResourceType = typeof(Resources.Resource), 
                 MinimumLength = 6)]
   [Display(Name = "Password", ResourceType = typeof(Resources.Resource))]
   public string Password { get; set; }

   [Required]
   [DisplayName("Movie/Show/etc")]
   public CIType CIType { get; set; }
}
```

Sunucu tarafında doğrulamak için:
```csharp
[HttpPost]
[ValidateAntiForgeryToken]
public async Task<IActionResult> Create(...)
{
   if (ModelState.IsValid)
   {
      // ... 
      return RedirectToAction(nameof(Index));
   }
   return View(cinematicItem);
}
```
ModelState.IsValid öğesinin, bir MVC denetleyicisinin (controller) `Create()` eylem yönteminde IsValid `true` ise, istediğiniz gibi eylemleri gerçekleştirir `false` ise, geçerli görünümü/sayfayı olduğu gibi yeniden yükler.

#### Özelleştirilmiş Doğrulayıcı (Custom Validator)

```csharp
public class MyStringLengthAttribute : StringLengthAttribute
{
    public MyStringLengthAttribute(int maximumLength)
        : base(maximumLength)
    {
    }

    public override bool IsValid(object value)
    {
        string val = Convert.ToString(value);
        if (val.Length < base.MinimumLength)
            base.ErrorMessage = "Minimum length should be 3";
        if (val.Length > base.MaximumLength)
            base.ErrorMessage = "Maximum length should be 6";
        return base.IsValid(value);
    }
}

public class MyViewModel
{
    [MyStringLength(6, MinimumLength = 3)]
    public String MyProperty { get; set; }
}
```
https://stackoverflow.com/a/18276949/104085
