# Багатосторінкові застосунки: навігація Shell і локальне зберігання даних SQLite

[◀️ До змісту лекцій](README.md) | [◀️ Попередня: лекція 19](lecture-19.md)

---

Реальний застосунок складається з багатьох сторінок і зберігає дані між запусками. У цьому розділі розглядається навігація за допомогою **.NET MAUI Shell** та локальне сховище даних — базу **SQLite**.

## 20.1 .NET MAUI Shell

**Shell** — оболонка застосунку, що надає єдину модель навігації, структуру й стилі. Визначається у файлі `AppShell.xaml`; вікно застосунку створюється як `new Window(new AppShell())`.

### Навігація вкладками

```xml
<Shell xmlns="http://schemas.microsoft.com/dotnet/2021/maui"
       xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml"
       xmlns:views="clr-namespace:MyApp.Views"
       x:Class="MyApp.AppShell">

    <TabBar>
        <ShellContent Title="Контакти"
                      ContentTemplate="{DataTemplate views:ContactsPage}"
                      Route="contacts" />
        <ShellContent Title="Про програму"
                      ContentTemplate="{DataTemplate views:AboutPage}"
                      Route="about" />
    </TabBar>
</Shell>
```

Ієрархія Shell: `Shell` → `FlyoutItem` / `TabBar` → `Tab` → `ShellContent` (сторінка). `ShellContent` задає сторінку, `Tab` групує сторінки, `TabBar` показує вкладки внизу екрана.

### Спливаюче меню (Flyout)

Для бічного меню, що висувається, замість `TabBar` використовують `FlyoutItem`:

```xml
<FlyoutItem Title="Контакти">
    <ShellContent ContentTemplate="{DataTemplate views:ContactsPage}" />
</FlyoutItem>
<FlyoutItem Title="Про програму">
    <ShellContent ContentTemplate="{DataTemplate views:AboutPage}" />
</FlyoutItem>
```

Вкладки та спливаюче меню можна поєднувати: у `FlyoutItem` вкладки (`Tab`) відображаються внизу, а самі елементи — у меню.

## 20.2 Маршрути та навігація

Кожен елемент ієрархії Shell має **маршрут**. Сторінки поза ієрархією (наприклад, деталі запису) реєструються явно і додаються до **стеку навігації**:

```csharp
public AppShell()
{
    InitializeComponent();
    Routing.RegisterRoute(nameof(ContactDetailPage), typeof(ContactDetailPage));
}
```

Перехід виконується методом `Shell.Current.GoToAsync`, який слід завжди викликати з `await`:

```csharp
await Shell.Current.GoToAsync(nameof(ContactDetailPage));   // відносний маршрут: сторінка додається до стека
await Shell.Current.GoToAsync("//contacts");                // абсолютний маршрут: від кореня ієрархії Shell
await Shell.Current.GoToAsync("..");                        // назад на одну сторінку
await Shell.Current.GoToAsync("../..");                     // назад на дві сторінки
```

| Тип маршруту | Запис | Особливості |
|--------------|-------|-------------|
| Абсолютний | `//route` | Починається від ієрархії Shell; скидає стек |
| Відносний | `route` | Працює для сторінок, зареєстрованих через `Routing.RegisterRoute` |
| Назад | `..` | Повернення до попередньої сторінки стека |

Перехід до неіснуючого маршруту викликає `ArgumentException`.

### Передавання даних

**Через рядок запиту:**

```csharp
await Shell.Current.GoToAsync($"{nameof(ContactDetailPage)}?id={contact.Id}");
```

**Через словник (об’єкт у пам’яті):**

```csharp
var parameters = new ShellNavigationQueryParameters { { "Contact", contact } };
await Shell.Current.GoToAsync(nameof(ContactDetailPage), parameters);
```

`ShellNavigationQueryParameters` — для одноразової передачі: дані очищаються після переходу.

**Отримання даних** — атрибутом `QueryProperty` або інтерфейсом `IQueryAttributable`:

```csharp
[QueryProperty(nameof(ContactId), "id")]
public partial class ContactDetailViewModel : ObservableObject
{
    public int ContactId { get; set; }          // значення прийде з рядка запиту
}
```

```csharp
public class ContactDetailViewModel : IQueryAttributable
{
    public Contact? Contact { get; private set; }

    public void ApplyQueryAttributes(IDictionary<string, object> query)
        => Contact = query["Contact"] as Contact;
}
```

`IQueryAttributable` безпечніший за `QueryProperty` для обрізання (trimming) та NativeAOT, але значення з рядка запиту в ньому автоматично не декодуються.

Перед переходом і після нього Shell викликає події `Navigating` та `Navigated`; у `OnNavigating` перехід можна скасувати (`args.Cancel()`).

## 20.3 Варіанти локального зберігання даних

| Спосіб | Призначення |
|--------|-------------|
| `Preferences` | Прості налаштування (ключ — значення) |
| `SecureStorage` | Конфіденційні дані (токени) |
| **Файлова система** | Файли різних форматів (текст, JSON, зображення); приватна папка `FileSystem.AppDataDirectory` |
| **База даних SQLite** | Реляційні дані: зв’язки, фільтрація, великі обсяги |

Файли підходять для журналів і серіалізованих даних (наприклад, JSON за допомогою `System.Text.Json`). Якщо дані пов’язані між собою (скажімо, публікації та їхні автори) і їх потрібно фільтрувати, обирають базу даних.

## 20.4 SQLite у .NET MAUI

**SQLite** — вбудована реляційна СУБД: вся база зберігається в **одному файлі**, окремий сервер не потрібен. У .NET MAUI зазвичай використовується NuGet-пакет **`sqlite-net-pcl`** (сторонній ORM, автор — SQLite-net; перевіряйте точну назву пакета, бо існують схожі). Альтернатива — ADO.NET-провайдер `Microsoft.Data.Sqlite`.

### Налаштування підключення

```csharp
public static class Constants
{
    public const string DatabaseFilename = "contacts.db3";

    public const SQLite.SQLiteOpenFlags Flags =
        SQLite.SQLiteOpenFlags.ReadWrite |   // читання й запис
        SQLite.SQLiteOpenFlags.Create |      // створити базу, якщо її немає
        SQLite.SQLiteOpenFlags.SharedCache;  // багатопотоковий доступ

    public static string DatabasePath =>
        Path.Combine(FileSystem.AppDataDirectory, DatabaseFilename);
}
```

Файл бази зберігають у `FileSystem.AppDataDirectory` — приватній папці застосунку.

### Модель

```csharp
using SQLite;

[Table("contacts")]
public class Contact
{
    [PrimaryKey, AutoIncrement]
    public int Id { get; set; }

    [MaxLength(100), NotNull]
    public string Name { get; set; } = "";

    public string Phone { get; set; } = "";
    public bool IsFavorite { get; set; }

    [Ignore]                                   // не зберігається в базі
    public string Initials => Name.Length > 0 ? Name[..1] : "?";
}
```

### Асинхронний репозиторій

Операції з базою можуть бути довгими, тому використовується **`SQLiteAsyncConnection`** і `async/await`, щоб інтерфейс не «зависав». Підключення створюється «ліниво», під час першого звернення:

```csharp
public class ContactRepository
{
    private SQLiteAsyncConnection? _db;

    private async Task InitAsync()
    {
        if (_db is not null) return;
        _db = new SQLiteAsyncConnection(Constants.DatabasePath, Constants.Flags);
        await _db.CreateTableAsync<Contact>();       // створює таблицю, якщо її немає
    }

    public async Task<List<Contact>> GetAllAsync()
    {
        await InitAsync();
        return await _db!.Table<Contact>().OrderBy(c => c.Name).ToListAsync();
    }

    public async Task<Contact?> GetAsync(int id)
    {
        await InitAsync();
        return await _db!.Table<Contact>().Where(c => c.Id == id).FirstOrDefaultAsync();
    }

    public async Task<int> SaveAsync(Contact c)
    {
        await InitAsync();
        return c.Id == 0 ? await _db!.InsertAsync(c) : await _db!.UpdateAsync(c);
    }

    public async Task<int> DeleteAsync(Contact c)
    {
        await InitAsync();
        return await _db!.DeleteAsync(c);
    }
}
```

Для базових операцій CRUD писати SQL не потрібно; за потреби доступні запити SQL через `QueryAsync<T>`. Перед копіюванням або переміщенням файлу бази слід закрити всі підключення.

## 20.5 Впровадження залежностей (DI)

.NET MAUI має вбудований контейнер залежностей. Репозиторій, ViewModel і сторінки реєструються в `MauiProgram.cs`:

```csharp
builder.Services.AddSingleton<ContactRepository>();      // один екземпляр на весь застосунок
builder.Services.AddTransient<ContactsViewModel>();      // новий екземпляр за кожним запитом
builder.Services.AddTransient<ContactsPage>();
builder.Services.AddTransient<ContactDetailViewModel>();
builder.Services.AddTransient<ContactDetailPage>();
```

Залежності підставляються через конструктор:

```csharp
public partial class ContactsPage : ContentPage
{
    public ContactsPage(ContactsViewModel vm)
    {
        InitializeComponent();
        BindingContext = vm;
    }
}
```

Це працює для сторінок, створюваних Shell (`ShellContent` із `DataTemplate` та маршрути, зареєстровані через `Routing.RegisterRoute`), якщо тип зареєстровано в `Services`. Дані зручно завантажувати в `OnAppearing`.

## 20.6 Структура застосунку «Контакти»

```text
MyApp/
├── Models/            Contact.cs
├── Data/              Constants.cs, ContactRepository.cs
├── ViewModels/        ContactsViewModel.cs, ContactDetailViewModel.cs
├── Views/             ContactsPage.xaml, ContactDetailPage.xaml, AboutPage.xaml
├── Converters/        BoolToColorConverter.cs
├── AppShell.xaml      вкладки та маршрути
├── MauiProgram.cs     реєстрація сервісів (DI)
└── Resources/Styles/  Colors.xaml, Styles.xaml
```

## Контрольні запитання

1. Що таке Shell і з яких елементів складається його ієрархія?
2. Чим відрізняється навігація вкладками від спливаючого меню?
3. Що таке відносний, абсолютний маршрути та `..`? Навіщо потрібен `Routing.RegisterRoute`?
4. Як передати дані на іншу сторінку? Чим відрізняються `QueryProperty` і `IQueryAttributable`?
5. Які способи локального зберігання даних існують у .NET MAUI?
6. Що таке SQLite? Який пакет використовується для роботи з нею?
7. Які атрибути моделі використовуються (`PrimaryKey`, `AutoIncrement`, `MaxLength`, `Ignore`)?
8. Де зберігається файл бази даних і навіщо працювати з нею асинхронно?
9. Чим відрізняються `AddSingleton` і `AddTransient`?

## Література

- [Навігація в .NET MAUI Shell (Microsoft Learn)](https://learn.microsoft.com/dotnet/maui/fundamentals/shell/navigation)
- [Локальні бази даних .NET MAUI (SQLite)](https://learn.microsoft.com/en-us/dotnet/maui/data-cloud/database-sqlite)
- [Створення багатосторінкових програм .NET MAUI](https://learn.microsoft.com/uk-ua/training/modules/create-multi-page-apps/)
- [Зберігання локальних даних за допомогою SQLite](https://learn.microsoft.com/uk-ua/training/modules/store-local-data/)
- [sqlite-net (GitHub)](https://github.com/praeclarum/sqlite-net)

Практика: [лабораторна робота №25](../labs/lab-25/README.md).

---

[◀️ До змісту лекцій](README.md) | [◀️ На головну](../../README.md)
