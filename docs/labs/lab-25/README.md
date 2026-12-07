# Лабораторна робота №25

[◀️ До змісту лабораторних](../README.md) | [◀️ Попередня: №24](../lab-24/README.md)

---

## Тема

Багатосторінкові застосунки .NET MAUI: навігація Shell і збереження локальних даних у SQLite.

## Мета

Навчитися створювати багатосторінкові застосунки з навігацією вкладками, спливаючим меню (flyout) та переходами між сторінками за допомогою .NET MAUI Shell, передавати параметри між сторінками, зберігати дані локально в базі SQLite і працювати з нею асинхронно.

## Обладнання

Технічне забезпечення: персональний комп’ютер або ноутбук. Програмне забезпечення: Visual Studio 2026 Community з навантаженням .NET Multi-platform App UI development, .NET 10 SDK, емулятор Android (або ціль Windows Machine); пакет NuGet `sqlite-net-pcl` (та `SQLitePCLRaw.bundle_green`); проєкт із лабораторної роботи №24 як основа.

## Теоретичні відомості

> 📖 Докладніше: [лекція 20. Навігація Shell і SQLite](../../lectures/lecture-20.md).

### 1. .NET MAUI Shell

**Shell** — оболонка застосунку, що надає єдину модель навігації, стиль і структуру застосунку. Задається у файлі `AppShell.xaml`, а `App` показує її як вікно: `new Window(new AppShell())`.

**Навігація вкладками** (`TabBar`, `Tab`, `ShellContent`):

```xml
<Shell xmlns="http://schemas.microsoft.com/dotnet/2021/maui"
       xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml"
       xmlns:views="clr-namespace:Lab25.Views"
       x:Class="Lab25.AppShell">

    <TabBar>
        <ShellContent Title="Контакти" Icon="people.png"
                      ContentTemplate="{DataTemplate views:ContactsPage}"
                      Route="contacts" />
        <ShellContent Title="Про програму"
                      ContentTemplate="{DataTemplate views:AboutPage}"
                      Route="about" />
    </TabBar>
</Shell>
```

**Спливаюче меню (Flyout)** — бічне меню, що висувається. Замість `TabBar` використовується `FlyoutItem` (або `Shell.FlyoutBehavior="Flyout"`):

```xml
<FlyoutItem Title="Контакти">
    <ShellContent ContentTemplate="{DataTemplate views:ContactsPage}" />
</FlyoutItem>
<FlyoutItem Title="Про програму">
    <ShellContent ContentTemplate="{DataTemplate views:AboutPage}" />
</FlyoutItem>
```

Можливе поєднання: у `FlyoutItem` вкладки (`Tab`) відображаються знизу, а самі елементи — у спливаючому меню.

**Маршрути та навігація.** Сторінки, що не входять до структури Shell (наприклад, деталі запису), реєструються як **маршрути** і додаються до **стека переходів**:

```csharp
// AppShell.xaml.cs
public AppShell()
{
    InitializeComponent();
    Routing.RegisterRoute(nameof(ContactDetailPage), typeof(ContactDetailPage));
}
```

```csharp
await Shell.Current.GoToAsync(nameof(ContactDetailPage));   // перейти вперед (відносний маршрут)
await Shell.Current.GoToAsync("..");                        // повернутися назад
await Shell.Current.GoToAsync("//contacts");                // абсолютний маршрут (коренева сторінка)
```

**Передача параметрів:**

```csharp
await Shell.Current.GoToAsync($"{nameof(ContactDetailPage)}?id={contact.Id}");
```

```csharp
[QueryProperty(nameof(ContactId), "id")]
public partial class ContactDetailViewModel : ObservableObject
{
    public int ContactId { get; set; }        // значення прийде з рядка запиту
}
```

Також можна передати об’єкт: `GoToAsync(route, new Dictionary<string, object> { ["contact"] = contact })` і прийняти його через `IQueryAttributable`. Для повідомлень користувачеві використовуються `DisplayAlertAsync` та `DisplayActionSheetAsync` (у .NET 10 вони замінюють синхронні `DisplayAlert` / `DisplayActionSheet`).

### 2. Варіанти локального зберігання даних

| Спосіб | Призначення |
|--------|-------------|
| `Preferences` | Прості налаштування (ключ — значення) |
| `SecureStorage` | Секретні дані (токени) у захищеному сховищі |
| Файли (`FileSystem.AppDataDirectory`) | Текст, JSON, зображення |
| **SQLite** | **Реляційні дані: таблиці, запити, зв’язки, великі обсяги** |

### 3. SQLite у .NET MAUI

**SQLite** — вбудована реляційна СУБД, що зберігає базу в одному файлі й не потребує сервера. Для роботи використовується пакет **`sqlite-net-pcl`** (ORM для SQLite).

**Модель** позначається атрибутами:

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

    [Ignore]                                  // у базу не зберігається
    public string Initials => Name.Length > 0 ? Name[..1] : "?";
}
```

**Асинхронний репозиторій.** Операції з базою можуть бути довгими, тому використовується `SQLiteAsyncConnection` і `async/await`, щоб інтерфейс не «зависав»:

```csharp
public class ContactRepository
{
    private SQLiteAsyncConnection? _db;

    private async Task InitAsync()
    {
        if (_db is not null) return;
        var path = Path.Combine(FileSystem.AppDataDirectory, "contacts.db3");
        _db = new SQLiteAsyncConnection(path);          // файл створюється автоматично
        await _db.CreateTableAsync<Contact>();         // створює таблицю, якщо її немає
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

Файл бази зберігається в `FileSystem.AppDataDirectory` — приватній папці застосунку для кожної платформи.

**Впровадження залежностей (DI).** Репозиторій, ViewModel і сторінки реєструються в `MauiProgram.cs`, а потім отримуються через конструктор:

```csharp
builder.Services.AddSingleton<ContactRepository>();
builder.Services.AddTransient<ContactsViewModel>();
builder.Services.AddTransient<ContactsPage>();
builder.Services.AddTransient<ContactDetailViewModel>();
builder.Services.AddTransient<ContactDetailPage>();
```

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

Для сторінок, що створюються через `ShellContent` із `DataTemplate` і через `Routing.RegisterRoute`, залежності підставляються автоматично, якщо тип зареєстрований у `Services`. Завантаження даних зручно виконувати в `OnAppearing` (через команду або `await vm.LoadAsync()`).

## Порядок виконання роботи

Ознайомитися з теоретичними відомостями.

### 1. Підготовка

Скопіюйте проєкт із лабораторної роботи №24 в новий `Lab25` (або створіть новий і перенесіть `Models`, `ViewModels`, `Views`, стилі). Додайте пакет NuGet **`sqlite-net-pcl`**.

### 2. Структура навігації (Shell)

1. У `AppShell.xaml` налаштуйте `TabBar` з двома вкладками: **«Контакти»** і **«Про програму»** (`AboutPage` — текст про застосунок, версія).
2. Зареєструйте маршрут `ContactDetailPage` і додайте сторінку деталей контакту (перегляд / редагування).
3. Додайте перехід зі списку до сторінки деталей із передачею `id` (`QueryProperty`) та кнопку «Назад».
4. Додатково до вкладок реалізуйте варіант зі **спливаючим меню**: замініть `TabBar` на `FlyoutItem` і порівняйте поведінку на Windows і Android.

### 3. Збереження в SQLite

1. Додайте до `Contact` атрибути `[PrimaryKey, AutoIncrement]`, `[MaxLength]`, `[Ignore]` (за потреби).
2. Створіть `ContactRepository` (див. теорію): `GetAllAsync`, `GetAsync`, `SaveAsync`, `DeleteAsync`.
3. Зареєструйте репозиторій, ViewModel і сторінки в `MauiProgram.cs` (DI) та отримайте їх через конструктор.
4. Перепишіть `ContactsViewModel`: список завантажується з бази (`LoadAsync` у `OnAppearing`), додавання, редагування та видалення зберігаються в базу. Команди мають бути асинхронними (`[RelayCommand] private async Task …`).
5. Перевірте, що після закриття й повторного запуску застосунку дані зберігаються.
6. Запитуйте підтвердження видалення через `await DisplayAlertAsync(...)`.

### 4. Налаштування (`Preferences`)

На вкладці «Про програму» додайте перемикач **«Сортувати за іменем / за обраним»**, значення якого зберігається в `Preferences.Default` і застосовується під час завантаження списку.

### Додаткове завдання (для оцінки «відмінно»)

Додайте другу таблицю (наприклад, `Group` — групи контактів), зв’язок за ключем `GroupId` та фільтр списку за групою.

## Контрольні запитання

1. Що таке .NET MAUI Shell і які можливості він надає?
2. Чим навігація вкладками (`TabBar`) відрізняється від спливаючого меню (`FlyoutItem`)?
3. Для чого потрібні маршрути та метод `Routing.RegisterRoute`? Чим відрізняються відносний (`"page"`, `".."`) та абсолютний (`"//page"`) маршрути?
4. Як передати параметр на іншу сторінку (`QueryProperty`, `IQueryAttributable`)?
5. Які способи локального зберігання даних існують у .NET MAUI? Коли використовується `Preferences`, а коли SQLite?
6. Що таке SQLite і чому вона зручна для мобільних застосунків?
7. Яке призначення пакета `sqlite-net-pcl`? Які атрибути використовуються для моделі (`PrimaryKey`, `AutoIncrement`, `MaxLength`, `Ignore`)?
8. Де зберігається файл бази даних? Для чого потрібен `FileSystem.AppDataDirectory`?
9. Навіщо працювати з базою асинхронно (`SQLiteAsyncConnection`, `async/await`)?
10. Як зареєструвати сервіси в `MauiProgram.cs` і отримати їх у сторінці або ViewModel?

## Література

1. [Створення багатосторінкових програм .NET MAUI за допомогою навігації вкладками та спливаючими елементами (Microsoft Learn)](https://learn.microsoft.com/uk-ua/training/modules/create-multi-page-apps/)
2. [Зберігання локальних даних за допомогою функції SQLite у програмі .NET MAUI (Microsoft Learn)](https://learn.microsoft.com/uk-ua/training/modules/store-local-data/)
3. [Навчальний шлях «Створюйте програми для мобільних пристроїв і настільних комп’ютерів за допомогою .NET MAUI»](https://learn.microsoft.com/uk-ua/training/paths/build-apps-with-dotnet-maui/)
4. [Документація .NET MAUI](https://learn.microsoft.com/uk-ua/dotnet/maui/)
5. [sqlite-net (GitHub)](https://github.com/praeclarum/sqlite-net)

---

[◀️ До змісту лабораторних](../README.md) | [◀️ На головну](../../../README.md)
