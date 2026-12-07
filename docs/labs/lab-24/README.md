# Лабораторна робота №24

[◀️ До змісту лабораторних](../README.md) | [◀️ Попередня: №23](../lab-23/README.md) | [Наступна: №25 ▶️](../lab-25/README.md)

---

## Тема

Прив’язування даних, шаблон MVVM і спільні ресурси в .NET MAUI.

## Мета

Навчитися відокремлювати інтерфейс від логіки за допомогою прив’язування даних і шаблону MVVM, використовувати команди та конвертери значень, створювати єдиний вигляд застосунку за допомогою ресурсів і стилів.

## Обладнання

Технічне забезпечення: персональний комп’ютер або ноутбук. Програмне забезпечення: Visual Studio 2026 Community з навантаженням .NET Multi-platform App UI development, .NET 10 SDK, емулятор Android (або ціль Windows Machine); пакет NuGet `CommunityToolkit.Mvvm`.

## Теоретичні відомості

> 📖 Докладніше: [лекція 19. Прив’язування даних, шаблон MVVM і спільні ресурси](../../lectures/lecture-19.md).

### 1. Прив’язування даних (Data Binding)

У підході на основі подій (код-behind) інтерфейс оновлюється вручну: `NameLabel.Text = person.Name;`. При **прив’язуванні даних** інтерфейс сам відображає стан об’єкта і **автоматично оновлюється після зміни даних**.

```xml
<Label Text="{Binding Name}" />
<Entry Text="{Binding Name, Mode=TwoWay}" />
```

- **`BindingContext`** — об’єкт-джерело даних. Задається сторінці (успадковується дочірніми елементами): `BindingContext = new PersonViewModel();`
- **`Path`** — властивість джерела (`{Binding Name}` ≡ `{Binding Path=Name}`).
- **`Mode`** — напрямок: `OneWay` (джерело → ціль, за замовчуванням для більшості властивостей), `TwoWay` (в обидва боки, за замовчуванням для `Entry.Text`), `OneTime`, `OneWayToSource`.
- **`StringFormat`** — форматування: `{Binding Price, StringFormat='{0:C}'}`.
- **Прив’язування між елементами**: `{Binding Source={x:Reference MySlider}, Path=Value}`.

Щоб інтерфейс бачив зміни, об’єкт-джерело має сповіщати про них, реалізуючи **`INotifyPropertyChanged`**:

```csharp
public class Person : INotifyPropertyChanged
{
    private string _name = "";
    public string Name
    {
        get => _name;
        set
        {
            if (_name == value) return;
            _name = value;
            PropertyChanged?.Invoke(this, new PropertyChangedEventArgs(nameof(Name)));
        }
    }
    public event PropertyChangedEventHandler? PropertyChanged;
}
```

Для колекцій використовується **`ObservableCollection<T>`**: вона повідомляє інтерфейс про додавання та видалення елементів.

**Компільовані прив’язування.** Атрибут `x:DataType` вказує тип джерела: помилки у `Path` виявляються під час компіляції, а прив’язування працюють швидше:

```xml
<ContentPage xmlns:vm="clr-namespace:Lab24.ViewModels"
             x:DataType="vm:ContactsViewModel"> ... </ContentPage>
```

### 2. Конвертери значень

Якщо тип даних не збігається з типом властивості інтерфейсу (наприклад, `bool` → `Color`), використовується **конвертер** — клас, що реалізує `IValueConverter`:

```csharp
public class BoolToColorConverter : IValueConverter
{
    public object? Convert(object? value, Type targetType, object? parameter, CultureInfo culture)
        => value is true ? Colors.Gold : Colors.Gray;

    public object? ConvertBack(object? value, Type targetType, object? parameter, CultureInfo culture)
        => throw new NotSupportedException();
}
```

```xml
<ContentPage.Resources>
    <local:BoolToColorConverter x:Key="BoolToColor" />
</ContentPage.Resources>
...
<Label Text="★" TextColor="{Binding IsFavorite, Converter={StaticResource BoolToColor}}" />
```

### 3. Шаблон MVVM

**MVVM (Model–View–ViewModel)** відокремлює бізнес-логіку від коду інтерфейсу:

| Складова | Роль | Приклад |
|----------|------|---------|
| **Model** | Дані та бізнес-правила | клас `Contact` |
| **View** | Зовнішній вигляд (XAML) | `ContactsPage.xaml` |
| **ViewModel** | Стан та поведінка сторінки: властивості, що прив’язуються, і команди | `ContactsViewModel` |

View знає про ViewModel лише через `BindingContext` і прив’язування; ViewModel не знає про View. Це дає змогу тестувати логіку окремо й повторно використовувати її.

**Команди.** Замість обробників подій кнопки прив’язуються до **команд** — об’єктів, що реалізують `ICommand` (`Execute`, `CanExecute`, `CanExecuteChanged`):

```xml
<Button Text="Додати" Command="{Binding AddCommand}" />
<Button Text="Видалити" Command="{Binding DeleteCommand}" CommandParameter="{Binding SelectedContact}" />
```

**CommunityToolkit.Mvvm** (пакет NuGet) генерує шаблонний код за допомогою атрибутів:

```csharp
public partial class ContactsViewModel : ObservableObject
{
    [ObservableProperty]
    [NotifyCanExecuteChangedFor(nameof(DeleteCommand))]
    private Contact? selectedContact;               // згенерує властивість SelectedContact

    [ObservableProperty]
    private string newName = "";                     // властивість NewName

    public ObservableCollection<Contact> Contacts { get; } = new();

    [RelayCommand]
    private void Add()                               // згенерує AddCommand
    {
        if (string.IsNullOrWhiteSpace(NewName)) return;
        Contacts.Add(new Contact { Name = NewName });
        NewName = "";
    }

    [RelayCommand(CanExecute = nameof(CanDelete))]
    private void Delete()
    {
        if (SelectedContact is not null) Contacts.Remove(SelectedContact);
    }

    private bool CanDelete() => SelectedContact is not null;
}
```

Класи з атрибутами мають бути `partial`, а поля — `private` з малої літери (генерується властивість з великої).

Відображення списку — елемент **`CollectionView`** (елементи `ListView`/`TableView` у .NET 10 вважаються застарілими):

```xml
<CollectionView ItemsSource="{Binding Contacts}"
                SelectionMode="Single"
                SelectedItem="{Binding SelectedContact}">
    <CollectionView.ItemTemplate>
        <DataTemplate x:DataType="models:Contact">
            <HorizontalStackLayout Padding="8" Spacing="10">
                <Label Text="{Binding Name}" />
                <Label Text="{Binding Phone}" />
            </HorizontalStackLayout>
        </DataTemplate>
    </CollectionView.ItemTemplate>
</CollectionView>
```

### 4. Спільні ресурси та стилі

**Ресурс** — об’єкт (колір, розмір, стиль, конвертер), оголошений один раз у `ResourceDictionary` і використаний у багатьох місцях. Рівні оголошення:

- **елемента** і **сторінки** — у `Resources` елемента або `ContentPage.Resources`;
- **застосунку** — у `App.xaml` або у підключеному словнику (`Resources/Styles/Colors.xaml`, `Styles.xaml`).

Ключ задається `x:Key`. Підключення:

- **`{StaticResource Key}`** — значення береться один раз під час завантаження XAML;
- **`{DynamicResource Key}`** — елемент стежить за ресурсом і оновлюється, якщо ресурс змінюється під час роботи (наприклад, зміна теми).

**Стилі** об’єднують набір значень властивостей:

```xml
<Application.Resources>
    <ResourceDictionary>
        <Color x:Key="AccentColor">#512BD4</Color>

        <!-- явний стиль: застосовується за ключем -->
        <Style x:Key="PrimaryButton" TargetType="Button">
            <Setter Property="BackgroundColor" Value="{StaticResource AccentColor}" />
            <Setter Property="TextColor" Value="White" />
            <Setter Property="CornerRadius" Value="8" />
        </Style>

        <!-- неявний стиль: без x:Key застосовується до всіх Label -->
        <Style TargetType="Label">
            <Setter Property="FontSize" Value="16" />
        </Style>
    </ResourceDictionary>
</Application.Resources>
```

```xml
<Button Text="Додати" Style="{StaticResource PrimaryButton}" />
```

Для світлої та темної тем використовується **`AppThemeBinding`**: `TextColor="{AppThemeBinding Light=Black, Dark=White}"`.

## Порядок виконання роботи

Ознайомитися з теоретичними відомостями.

### 1. Підготовка

Створіть проєкт `.NET MAUI App` з назвою `Lab24` (.NET 10). Додайте пакет NuGet **`CommunityToolkit.Mvvm`** (у файлі `MauiProgram.cs` додатково нічого підключати не потрібно). Створіть папки `Models`, `ViewModels`, `Views`, `Converters`.

### 2. Прив’язування даних без MVVM

На сторінці з `Slider` (0–100) і `Label` налаштуйте прив’язування `Label.Text` до `Slider.Value` через `x:Reference` (з `StringFormat`), без жодного рядка в код-behind. Додайте `Switch`, що вмикає/вимикає `Slider` (`IsEnabled="{Binding Source={x:Reference MySwitch}, Path=IsToggled}"`).

### 3. Застосунок «Контакти» за шаблоном MVVM

1. **Model:** клас `Contact` (`Name`, `Phone`, `IsFavorite`).
2. **ViewModel:** `ContactsViewModel` (на основі `ObservableObject`): колекція `ObservableCollection<Contact>`, властивості `NewName`, `NewPhone`, `SelectedContact`, команди `AddCommand`, `DeleteCommand` (доступна, лише якщо контакт обрано), `ToggleFavoriteCommand`.
3. **View:** сторінка з `Entry` для імені й телефону, кнопками та `CollectionView`. Задайте `BindingContext` і `x:DataType`. Код-behind не повинен містити бізнес-логіки.
4. **Конвертер:** `BoolToColorConverter` (або `BoolToStarConverter`) для відображення позначки «обране».
5. Додайте валідацію: порожнє ім’я не додається; номер має містити лише цифри та символи `+ - ( )`.

### 4. Ресурси та стилі

1. У `App.xaml` (або у `Styles.xaml`) створіть кольори, явний стиль `PrimaryButton`, неявні стилі для `Label` і `Entry`.
2. Застосуйте стилі до всіх елементів сторінки «Контакти» — у XAML сторінки не повинно бути дублювання `BackgroundColor`, `FontSize` тощо.
3. Додайте `DynamicResource` для кольору заголовка та кнопку, що змінює його під час роботи програми.
4. Додайте `AppThemeBinding` для фону сторінки (світла/темна тема) і перевірте перемикання теми.

### Додаткове завдання (для оцінки «відмінно»)

Додайте пошук за іменем (властивість `SearchText` у ViewModel + фільтрація колекції з LINQ) і лічильник «Обраних контактів» через `StringFormat`.

## Контрольні запитання

1. У чому різниця між інтерфейсом, керованим подіями, і інтерфейсом із прив’язуванням даних?
2. Що таке `BindingContext` і як він успадковується елементами?
3. Які існують режими прив’язування (`Mode`) і коли використовується `TwoWay`?
4. Для чого потрібні `INotifyPropertyChanged` та `ObservableCollection<T>`?
5. Що дає атрибут `x:DataType` (компільовані прив’язування)?
6. Для чого потрібен конвертер значень і який інтерфейс він реалізує?
7. З яких складових складається шаблон MVVM? Яка роль ViewModel?
8. Що таке команда (`ICommand`)? Як прив’язати її до кнопки?
9. Які можливості дає `CommunityToolkit.Mvvm` (`[ObservableProperty]`, `[RelayCommand]`)? Чому клас має бути `partial`?
10. Чим відрізняються `StaticResource` і `DynamicResource`? Що таке неявний і явний стиль?

## Література

1. [Створіть інтерфейс користувача, який використовує зв’язування даних у .NET MAUI (Microsoft Learn)](https://learn.microsoft.com/uk-ua/training/modules/separate-ui-and-logic-with-data-binding/)
2. [Створення модуля перегляду MVVM для .NET MAUI (Microsoft Learn)](https://learn.microsoft.com/uk-ua/training/modules/design-mvvm-viewmodel/)
3. [Узгоджене оформлення сторінок .NET MAUI XAML за допомогою спільних ресурсів (Microsoft Learn)](https://learn.microsoft.com/uk-ua/training/modules/use-shared-resources/)
4. [MVVM Toolkit (CommunityToolkit.Mvvm)](https://learn.microsoft.com/uk-ua/dotnet/communitytoolkit/mvvm/)
5. [Навчальний шлях «Створюйте програми для мобільних пристроїв і настільних комп’ютерів за допомогою .NET MAUI»](https://learn.microsoft.com/uk-ua/training/paths/build-apps-with-dotnet-maui/)

---

[◀️ До змісту лабораторних](../README.md) | [◀️ На головну](../../../README.md)
