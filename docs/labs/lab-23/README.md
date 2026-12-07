# Лабораторна робота №23

[◀️ До змісту лабораторних](../README.md) | [Наступна: №24 ▶️](../lab-24/README.md)

---

## Тема

Основи .NET MAUI: перша кросплатформна програма, інтерфейс на XAML, макети.

## Мета

Ознайомитися з архітектурою .NET MAUI та структурою проєкту, навчитися створювати інтерфейс користувача мовою XAML, обробляти події елементів керування та розміщувати елементи за допомогою `VerticalStackLayout`, `HorizontalStackLayout` і `Grid`.

## Обладнання

Технічне забезпечення: персональний комп’ютер або ноутбук (для запуску емулятора Android потрібна віртуалізація). Програмне забезпечення: Visual Studio 2026 Community з робочим навантаженням **«Розробка мультиплатформних застосунків .NET» (.NET Multi-platform App UI development)** та .NET 10 SDK; емулятор Android або пристрій із увімкненим режимом розробника. Запуск на iOS і macOS (Mac Catalyst) потребує комп’ютера Mac.

## Теоретичні відомості

> 📖 Докладніше: [лекція 18. Основи .NET MAUI](../../lectures/lecture-18.md).

### 1. Що таке .NET MAUI

**.NET MAUI** (Multi-platform App UI) — фреймворк для створення нативних застосунків для **Android, iOS, macOS (Mac Catalyst) і Windows** з **єдиної кодової бази** мовою C# і XAML. Застосунок складається з одного проєкту, у якому спільний код і ресурси (шрифти, зображення, стилі) використовуються на всіх платформах, а специфічний для платформи код розміщено в папці `Platforms`.

Архітектура: елементи керування .NET MAUI (`Button`, `Label`, `Entry`) не малюються самостійно, а через **обробники (handlers)** відображаються на нативні елементи конкретної платформи (наприклад, `Button` → `MaterialButton` в Android, `UIButton` в iOS, `Button` у WinUI).

### 2. Структура проєкту

| Елемент | Призначення |
|---------|-------------|
| `MauiProgram.cs` | Точка входу: створення та налаштування застосунку (`MauiApp.CreateBuilder()`), підключення шрифтів, сервісів |
| `App.xaml` / `App.xaml.cs` | Клас застосунку, глобальні ресурси; метод `CreateWindow` повертає перше вікно (`new Window(new AppShell())`) |
| `AppShell.xaml` | Оболонка (Shell): навігація та структура застосунку |
| `MainPage.xaml` / `.xaml.cs` | Сторінка: розмітка XAML та код-behind |
| `Platforms/` | Код і маніфести для окремих платформ |
| `Resources/` | Шрифти, зображення, стилі (`Styles/Colors.xaml`, `Styles/Styles.xaml`), значок і заставка |
| `*.csproj` | Перелік платформ (`TargetFrameworks`: `net10.0-android`, `net10.0-ios`, `net10.0-maccatalyst`, `net10.0-windows10.0.19041.0`) |

> 💡 Для Windows-розробника найшвидший спосіб перевірки — запуск цілі **Windows Machine**; для мобільних платформ — емулятор Android.

### 3. XAML

**XAML** (eXtensible Application Markup Language) — декларативна мова розмітки на основі XML. Кожен елемент XAML — це **об’єкт** класу .NET, а атрибути — **властивості** цього об’єкта. Перевага XAML над створенням інтерфейсу в коді C# — чітке відокремлення зовнішнього вигляду від логіки, наочна ієрархія елементів, підтримка конструктора та Hot Reload.

```xml
<?xml version="1.0" encoding="utf-8" ?>
<ContentPage xmlns="http://schemas.microsoft.com/dotnet/2021/maui"
             xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml"
             x:Class="Lab23.MainPage"
             Title="Лічильник">

    <VerticalStackLayout Padding="20" Spacing="15">
        <Label x:Name="CounterLabel"
               Text="Натискань: 0"
               FontSize="24"
               HorizontalOptions="Center" />

        <Button Text="Натисни мене"
                Clicked="OnCounterClicked" />
    </VerticalStackLayout>
</ContentPage>
```

```csharp
namespace Lab23;

public partial class MainPage : ContentPage
{
    private int _count;

    public MainPage() => InitializeComponent();

    private void OnCounterClicked(object? sender, EventArgs e)
    {
        _count++;
        CounterLabel.Text = $"Натискань: {_count}";
    }
}
```

Основні поняття:

- **Простори імен** (`xmlns`) — підключають типи: перший — елементи .NET MAUI, `x` — службові можливості XAML (`x:Class`, `x:Name`, `x:Key`).
- **`x:Name`** — ім’я, за яким елемент доступний у код-behind.
- **Синтаксис елемента властивості** — для складних значень:

```xml
<Label Text="Привіт">
    <Label.TextColor>
        <Color>DarkBlue</Color>
    </Label.TextColor>
</Label>
```

- **Події** прив’язуються атрибутом (`Clicked="OnCounterClicked"`), обробник — метод у код-behind з параметрами `(object? sender, EventArgs e)`.
- **Розширення розмітки** записуються у фігурних дужках: `{Binding Name}`, `{StaticResource PrimaryColor}`, `{x:Static ...}`, `{OnPlatform ...}`.
- **Значення, специфічні для платформи**, задаються через `OnPlatform` та `OnIdiom`:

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

### 4. Базові елементи керування

| Елемент | Призначення | Основні властивості / події |
|---------|-------------|-----------------------------|
| `Label` | Текст | `Text`, `FontSize`, `TextColor`, `FontAttributes` |
| `Entry` | Однорядкове поле введення | `Text`, `Placeholder`, `Keyboard`, `TextChanged`, `Completed` |
| `Editor` | Багаторядкове поле введення | `Text`, `AutoSize` |
| `Button` | Кнопка | `Text`, `Clicked`, `IsEnabled` |
| `Image` | Зображення | `Source`, `Aspect` |
| `Switch`, `Slider`, `CheckBox` | Перемикач, повзунок, прапорець | `IsToggled` / `Value` / `IsChecked` |

### 5. Макети (Layouts)

**Розмір і поля елемента:**

- `WidthRequest`, `HeightRequest` — бажаний розмір;
- `Margin` — зовнішній відступ, `Padding` — внутрішній відступ (формат `"10"`, `"10,5"`, `"left,top,right,bottom"`);
- `HorizontalOptions`, `VerticalOptions` — вирівнювання: `Start`, `Center`, `End`, `Fill` (варіанти `…AndExpand` застарілі).

**Макети стеку:**

| Макет | Розташування |
|-------|--------------|
| `VerticalStackLayout` | Елементи один під одним |
| `HorizontalStackLayout` | Елементи в один рядок |
| `StackLayout` | Універсальний стек: `Orientation="Vertical/Horizontal"` |

Властивість `Spacing` задає відстань між елементами.

**Grid** — розташування у рядках і стовпцях:

```xml
<Grid RowDefinitions="Auto,*,Auto"
      ColumnDefinitions="*,2*"
      RowSpacing="10" ColumnSpacing="10" Padding="15">

    <Label Grid.Row="0" Grid.ColumnSpan="2" Text="Заголовок" />
    <Entry Grid.Row="1" Grid.Column="0" Placeholder="Ім’я" />
    <Entry Grid.Row="1" Grid.Column="1" Placeholder="Прізвище" />
    <Button Grid.Row="2" Grid.ColumnSpan="2" Text="Зберегти" />
</Grid>
```

Розмір рядків і стовпців: `Auto` — за вмістом, `*` — частка вільного місця (`2*` — удвічі більше), число — фіксований розмір.

## Порядок виконання роботи

Ознайомитися з теоретичними відомостями.

### 1. Створення першого проєкту

1. У Visual Studio 2026 виберіть **Створити проєкт → .NET MAUI App**.
2. Назвіть проєкт `Lab23`, платформа — **.NET 10.0**.
3. Вивчіть структуру проєкту за таблицею з теоретичних відомостей. Знайдіть у `Lab23.csproj` перелік цільових платформ.
4. Запустіть застосунок: ціль **Windows Machine**, потім — емулятор Android. Перевірте роботу шаблонного лічильника.

### 2. Застосунок «Перекладач телефонних номерів»

Створіть сторінку, яка перетворює літерний номер (наприклад, `1-800-FLOWERS`) на цифровий.

1. Розмітка (XAML): `Entry` для введення, кнопки **«Перекласти»** і **«Подзвонити»**, `Label` для заголовка.
2. Створіть статичний клас `PhonewordTranslator` з методом `ToNumber(string raw)`, який замінює літери цифрами за клавіатурою телефона: `ABC`→2, `DEF`→3, `GHI`→4, `JKL`→5, `MNO`→6, `PQRS`→7, `TUV`→8, `WXYZ`→9 (регістр не враховується; цифри та `-`, `+`, `*`, `#` лишаються; для некоректного символу повертається `null`).
3. Обробник кнопки «Перекласти» викликає `ToNumber`, показує результат у кнопці «Подзвонити» і робить її доступною, лише якщо переклад виконано.
4. Кнопка «Подзвонити» викликає `PhoneDialer.Default.Open(number)` (перед цим перевірте `PhoneDialer.Default.IsSupported`; якщо дзвінки не підтримуються — покажіть повідомлення через `await DisplayAlertAsync(...)`).

### 3. Макет «Візитівка»

Створіть другу сторінку з візитівкою (ім’я, посада, телефон, e-mail, зображення) із використанням `Grid` (не менше 2 стовпців і 3 рядків, об’єднання `Grid.ColumnSpan`) і вкладеного `HorizontalStackLayout`. Налаштуйте `Margin`, `Padding`, `Spacing`, вирівнювання.

### 4. Адаптація під платформу

Додайте у візитівку один елемент зі значенням, що залежить від платформи (`OnPlatform` для розміру шрифту або відступу). Продемонструйте різницю між запуском на Windows і Android.

### Додаткове завдання (для оцінки «відмінно»)

Додайте на сторінку перекладача список **вже набраних номерів** (`VerticalStackLayout` у `ScrollView`), що поповнюється після кожного перекладу.

## Контрольні запитання

1. Що таке .NET MAUI і які платформи він підтримує?
2. Як працює архітектура обробників (handlers) у .NET MAUI?
3. Яке призначення файлів `MauiProgram.cs`, `App.xaml`, `AppShell.xaml` і папки `Platforms`?
4. Які переваги має XAML порівняно зі створенням інтерфейсу в коді C#?
5. Що означають простори імен `xmlns` і `xmlns:x` у XAML? Для чого потрібні `x:Name` і `x:Class`?
6. Як прив’язати обробник події до елемента в XAML?
7. Що таке розширення розмітки? Наведіть приклади.
8. Як задати різні значення властивості для різних платформ?
9. Чим відрізняються `Margin` і `Padding`? Які варіанти має `HorizontalOptions`?
10. Як визначити рядки та стовпці в `Grid`? Що означають значення `Auto`, `*`, `2*`?

## Література

1. [Створення кросплатформної програми за допомогою .NET MAUI (Microsoft Learn)](https://learn.microsoft.com/uk-ua/training/modules/build-mobile-and-desktop-apps/)
2. [Створення інтерфейсу користувача в програмі .NET MAUI за допомогою XAML (Microsoft Learn)](https://learn.microsoft.com/uk-ua/training/modules/create-user-interface-xaml/)
3. [Настроювання макета на сторінках .NET MAUI XAML (Microsoft Learn)](https://learn.microsoft.com/uk-ua/training/modules/customize-xaml-pages-layout/)
4. [Навчальний шлях «Створюйте програми для мобільних пристроїв і настільних комп’ютерів за допомогою .NET MAUI»](https://learn.microsoft.com/uk-ua/training/paths/build-apps-with-dotnet-maui/)
5. [Документація .NET MAUI](https://learn.microsoft.com/uk-ua/dotnet/maui/)

---

[◀️ До змісту лабораторних](../README.md) | [◀️ На головну](../../../README.md)
