# Основи .NET MAUI: архітектура, структура проєкту, XAML і макети

[◀️ До змісту лекцій](README.md) | [Наступна: лекція 19 ▶️](lecture-19.md)

---

У попередніх розділах ми створювали консольні застосунки. Сучасне програмне забезпечення здебільшого має графічний інтерфейс і працює на різних пристроях: смартфонах, планшетах, настільних комп’ютерах. У цьому розділі розглядається **.NET MAUI** — платформа для створення таких застосунків мовою C# із єдиної кодової бази.

## 18.1 Що таке .NET MAUI

**.NET MAUI** (.NET Multi-platform App UI) — кросплатформний фреймворк із відкритим кодом для створення нативних застосунків для:

| Платформа | Технологія |
|-----------|------------|
| Android | .NET для Android |
| iOS | .NET для iOS |
| macOS | Mac Catalyst |
| Windows | WinUI 3 |

Усі вони використовують спільну бібліотеку базових класів .NET (BCL). Збірка застосунків для iOS і macOS потребує комп’ютера Mac. Фреймворк є розвитком Xamarin.Forms: його елементи керування створено заново з акцентом на продуктивність і розширюваність, а замість кількох проєктів (по одному на платформу) використовується **один проєкт**.

Чому це зручно:

- одна кодова база C# і XAML замість окремих застосунків для кожної ОС;
- нативний вигляд і поведінка елементів на кожній платформі;
- доступ до можливостей пристрою (телефонія, сенсори, файлова система) через єдине API;
- **Hot Reload**: зміни коду та XAML застосовуються до запущеного застосунку без перезбирання.

## 18.2 Архітектура

Код застосунку здебільшого працює з рівнем елементів керування та API .NET MAUI, який у свою чергу викликає **нативні API платформи**. За відображення кожного елемента на нативний відповідає **обробник (handler)**.

```mermaid
flowchart TD
    A["Код застосунку (C# і XAML)"] --> B["Елементи керування та API .NET MAUI"]
    B --> C["Обробники (handlers)"]
    C --> D1["Android: нативні View"]
    C --> D2["iOS / macOS: UIKit"]
    C --> D3["Windows: WinUI 3"]
```

Наприклад, елемент `Button` на Android відображається нативною кнопкою Android, на iOS — нативною кнопкою UIKit, у Windows — кнопкою WinUI. За потреби обробник можна налаштувати, змінивши, як елемент відображається, а також можна напряму викликати API платформи.

## 18.3 Структура проєкту

У .NET MAUI використовується **єдиний проєкт** (single project): він містить спільний код, єдиний маніфест застосунку (назва, ідентифікатор, версія) і ресурси. Такий підхід реалізовано через SDK-стиль проєкту і мультитаргетинг (перелік платформ у `TargetFrameworks`).

| Елемент | Призначення |
|---------|-------------|
| `MauiProgram.cs` | Точка входу: статичний клас із методом `CreateMauiApp`, який створює й налаштовує застосунок |
| `App.xaml`, `App.xaml.cs` | Клас застосунку, глобальні ресурси; метод `CreateWindow` повертає перше вікно |
| `AppShell.xaml` | Оболонка (Shell) — структура навігації |
| `MainPage.xaml`, `MainPage.xaml.cs` | Сторінка: розмітка і код-behind |
| `Platforms/` | По одній папці для кожної платформи: код запуску й специфічні ресурси. Під час збірки використовується лише папка поточної платформи |
| `Resources/` | Спільні ресурси застосунку |

Ресурси в папці `Resources` мають власні дії збірки:

| Ресурс | Папка | Дія збірки |
|--------|-------|------------|
| Значок застосунку | `Resources\AppIcon` | `MauiIcon` |
| Заставка | `Resources\Splash` | `MauiSplashScreen` |
| Зображення | `Resources\Images` | `MauiImage` |
| Шрифти | `Resources\Fonts` | `MauiFont` |
| Інші файли | `Resources\Raw` | `MauiAsset` |

Мінімальний вигляд `MauiProgram.cs`:

```csharp
namespace MyMauiApp;

public static class MauiProgram
{
    public static MauiApp CreateMauiApp()
    {
        var builder = MauiApp.CreateBuilder();
        builder.UseMauiApp<App>();
        return builder.Build();
    }
}
```

> 💡 У шаблоні для .NET 10 застосунок використовує оболонку: `App.CreateWindow` повертає `new Window(new AppShell())`.

## 18.4 Створення проєкту у Visual Studio 2026

1. Встановіть навантаження **«Розробка мультиплатформних застосунків .NET»** (.NET Multi-platform App UI development) у Visual Studio Installer.
2. **Створити проєкт → .NET MAUI App**, платформа **.NET 10.0**.
3. У панелі вибору цілі запуску оберіть **Windows Machine** або емулятор Android.
4. Запустіть застосунок (`F5`).

На початку роботи в .NET 10 корисно пам’ятати про зміни: застарілі `ListView`/`TableView` (замість них — `CollectionView`), синхронні `DisplayAlert` і `DisplayActionSheet` замінено на `DisplayAlertAsync` і `DisplayActionSheetAsync`, а шаблони за замовчуванням націлені на Android API 24.

## 18.5 XAML

**XAML** (eXtensible Application Markup Language) — декларативна мова розмітки на основі XML для опису інтерфейсу. Кожен елемент XAML є **об’єктом** класу .NET, а атрибут — **властивістю** об’єкта.

```xml
<ContentPage xmlns="http://schemas.microsoft.com/dotnet/2021/maui"
             xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml"
             x:Class="MyMauiApp.MainPage">

    <VerticalStackLayout Padding="20" Spacing="12">
        <Label x:Name="Greeting" Text="Привіт, MAUI!" FontSize="28" />
        <Button Text="Натисни" Clicked="OnClicked" />
    </VerticalStackLayout>
</ContentPage>
```

```csharp
public partial class MainPage : ContentPage
{
    public MainPage() => InitializeComponent();

    private void OnClicked(object? sender, EventArgs e)
        => Greeting.Text = "Кнопку натиснуто";
}
```

**Переваги XAML над інтерфейсом у C#:** розмітка відокремлена від логіки, структура елементів наочна (дерево), підтримується візуальний конструктор і XAML Hot Reload.

Ключові поняття:

1. **Простори імен**: `xmlns` підключає типи .NET MAUI, `xmlns:x` — службові можливості (`x:Class`, `x:Name`, `x:Key`, `x:DataType`).
2. **Типи та властивості.** Прості значення задаються атрибутами; складні — синтаксисом **елемента властивості**: `<Label.TextColor>…</Label.TextColor>`.
3. **Події** прив’язуються атрибутом (`Clicked="OnClicked"`); обробник — метод у код-behind.
4. **Розширення розмітки** — спеціальний запис у фігурних дужках: `{Binding …}`, `{StaticResource …}`, `{x:Static …}`.
5. **Значення, специфічні для платформи**, задаються `OnPlatform` і `OnIdiom`:

```xml
<Label Text="Платформа">
    <Label.FontSize>
        <OnPlatform x:TypeArguments="x:Double">
            <On Platform="Android" Value="18" />
            <On Platform="WinUI" Value="24" />
            <On Platform="iOS, MacCatalyst" Value="20" />
        </OnPlatform>
    </Label.FontSize>
</Label>
```

## 18.6 Базові елементи керування

| Елемент | Призначення | Приклади властивостей і подій |
|---------|-------------|-------------------------------|
| `Label` | Текст | `Text`, `FontSize`, `TextColor` |
| `Entry` | Однорядкове поле введення | `Text`, `Placeholder`, `Keyboard`, `TextChanged`, `Completed` |
| `Editor` | Багаторядкове поле | `Text`, `AutoSize` |
| `Button` | Кнопка | `Text`, `Clicked`, `IsEnabled`, `Command` |
| `Image` | Зображення | `Source`, `Aspect` |
| `Switch` / `Slider` / `CheckBox` | Перемикач, повзунок, прапорець | `IsToggled` / `Value` / `IsChecked` |

Доступ до можливостей пристрою надають класи простору імен `Microsoft.Maui.ApplicationModel` (наприклад, `PhoneDialer.Default.Open(number)` викликає набір номера).

## 18.7 Макети (Layouts)

**Розмір і відступи елемента:**

- `WidthRequest`, `HeightRequest` — бажані розміри;
- `Margin` — зовнішній відступ, `Padding` — внутрішній (`"10"`, `"10,5"`, `"left,top,right,bottom"`);
- `HorizontalOptions`, `VerticalOptions` — вирівнювання: `Start`, `Center`, `End`, `Fill`.

**Макети стеку:**

| Макет | Розташування |
|-------|--------------|
| `VerticalStackLayout` | Елементи один під одним |
| `HorizontalStackLayout` | Елементи в один рядок |
| `StackLayout` | Універсальний (`Orientation`) |

Властивість `Spacing` задає відстань між елементами.

**Grid** — розташування в рядках і стовпцях:

```xml
<Grid RowDefinitions="Auto,*,Auto" ColumnDefinitions="*,2*"
      RowSpacing="10" ColumnSpacing="10" Padding="15">
    <Label  Grid.Row="0" Grid.ColumnSpan="2" Text="Заголовок" />
    <Entry  Grid.Row="1" Grid.Column="0" Placeholder="Ім’я" />
    <Entry  Grid.Row="1" Grid.Column="1" Placeholder="Прізвище" />
    <Button Grid.Row="2" Grid.ColumnSpan="2" Text="Зберегти" />
</Grid>
```

Розмір рядка або стовпця: `Auto` — за вмістом, `*` — частка вільного простору (`2*` — удвічі більше), число — фіксований розмір.

## Контрольні запитання

1. Що таке .NET MAUI і які платформи він підтримує?
2. Яку роль виконують обробники (handlers)?
3. Які складові має єдиний проєкт MAUI? Для чого потрібна папка `Platforms`?
4. Які дії збірки мають ресурси (`MauiIcon`, `MauiImage`, `MauiFont` тощо)?
5. Які переваги дає XAML? Що таке розширення розмітки?
6. Як задати різні значення властивості для різних платформ?
7. Чим відрізняються `Margin` і `Padding`? Як працює `Grid`?

## Література

- [Що таке .NET MAUI? (Microsoft Learn)](https://learn.microsoft.com/dotnet/maui/what-is-maui)
- [Єдиний проєкт .NET MAUI (Microsoft Learn)](https://learn.microsoft.com/dotnet/maui/fundamentals/single-project)
- [Створення кросплатформної програми за допомогою .NET MAUI](https://learn.microsoft.com/uk-ua/training/modules/build-mobile-and-desktop-apps/)
- [Створення інтерфейсу користувача в .NET MAUI за допомогою XAML](https://learn.microsoft.com/uk-ua/training/modules/create-user-interface-xaml/)
- [Настроювання макета на сторінках .NET MAUI XAML](https://learn.microsoft.com/uk-ua/training/modules/customize-xaml-pages-layout/)
- [Що нового в .NET MAUI для .NET 10](https://learn.microsoft.com/en-us/dotnet/maui/whats-new/dotnet-10)

Практика: [лабораторна робота №23](../labs/lab-23/README.md).

---

[◀️ До змісту лекцій](README.md) | [◀️ На головну](../../README.md)
