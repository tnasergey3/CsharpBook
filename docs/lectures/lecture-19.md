# Прив’язування даних, шаблон MVVM і спільні ресурси в .NET MAUI

[◀️ До змісту лекцій](README.md) | [◀️ Попередня: лекція 18](lecture-18.md) | [Наступна: лекція 20 ▶️](lecture-20.md)

---

Інтерфейс, який оновлюється вручну в обробниках подій, швидко стає заплутаним. Сучасні застосунки відокремлюють **дані та логіку** від **вигляду**. Для цього в .NET MAUI використовують прив’язування даних, шаблон MVVM та спільні ресурси.

## 19.1 Інтерфейс на основі подій і на основі даних

**Підхід на основі подій:** обробник читає дані з елементів і вручну записує результат в інші (`Result.Text = …`). Код інтерфейсу змішаний із логікою.

**Підхід на основі прив’язування даних:** елемент інтерфейсу пов’язаний із властивістю об’єкта; коли значення змінюється, інтерфейс **оновлюється автоматично** (і навпаки — для полів введення).

## 19.2 Прив’язування даних

```xml
<Label Text="{Binding Name}" />
<Entry Text="{Binding Name, Mode=TwoWay}" />
```

Складові прив’язування:

| Поняття | Опис |
|---------|------|
| **Ціль (target)** | Властивість елемента інтерфейсу, що прив’язується (має бути `BindableProperty`) |
| **Джерело (source)** | Об’єкт із даними; задається через `BindingContext` |
| **`Path`** | Властивість джерела (`{Binding Name}` ≡ `{Binding Path=Name}`; підтримуються вкладені: `{Binding DateTime.Second}`) |
| **`Mode`** | Напрямок передавання даних |
| **`StringFormat`**, **`Converter`** | Форматування та перетворення значення |

`BindingContext` успадковується дочірніми елементами: якщо його задано сторінці, усі елементи сторінки прив’язуються до цього об’єкта. Задати його можна в коді (`BindingContext = new PersonViewModel();`) або в XAML:

```xml
<ContentPage.BindingContext>
    <local:ClockViewModel />
</ContentPage.BindingContext>
```

**Режими прив’язування:**

| Режим | Напрямок | Типове застосування |
|-------|----------|---------------------|
| `OneWay` | джерело → ціль | Відображення (за замовчуванням, наприклад, для `Label.Text`) |
| `TwoWay` | в обидва боки | Поля введення, повзунки (за замовчуванням для `Entry.Text`, `Slider.Value`) |
| `OneTime` | один раз при створенні | Дані, що не змінюються |
| `OneWayToSource` | ціль → джерело | Рідко |

Прив’язування можна виконувати й до інших елементів: `{Binding Source={x:Reference MySlider}, Path=Value}`.

### INotifyPropertyChanged

Щоб інтерфейс бачив зміни властивості джерела, об’єкт-джерело реалізує **`INotifyPropertyChanged`** і викликає подію `PropertyChanged`:

```csharp
public class PersonViewModel : INotifyPropertyChanged
{
    private string _name = "";

    public string Name
    {
        get => _name;
        set
        {
            if (_name == value) return;            // подія лише за реальної зміни
            _name = value;
            OnPropertyChanged();
        }
    }

    public event PropertyChangedEventHandler? PropertyChanged;

    protected void OnPropertyChanged([CallerMemberName] string name = "")
        => PropertyChanged?.Invoke(this, new PropertyChangedEventArgs(name));
}
```

Перевірка на зміну значення важлива: у двосторонніх прив’язуваннях вона запобігає нескінченному циклу оновлень. .NET MAUI передає оновлення до потоку інтерфейсу, тому властивості ViewModel можна змінювати з будь-якого потоку.

Для колекцій використовується **`ObservableCollection<T>`** — вона сповіщає інтерфейс про додавання та видалення елементів.

### Компільовані прив’язування

Атрибут **`x:DataType`** вказує тип джерела. Тоді прив’язування **компілюються**: помилки в `Path` виявляються під час збірки, працює IntelliSense, прив’язування виконуються швидше (за даними документації Microsoft — приблизно у 8 разів для `OneWay`/`TwoWay`), а це обов’язково для NativeAOT та повного обрізання (trimming).

```xml
<ContentPage xmlns:vm="clr-namespace:MyApp.ViewModels"
             x:DataType="vm:ContactsViewModel">
    <Label Text="{Binding Name}" />
</ContentPage>
```

Усередині `DataTemplate` вказується власний тип: `<DataTemplate x:DataType="models:Contact">`. Обмеження: прив’язування з `Source` за замовчуванням не компілюються, а `x:DataType="x:Object"` вимикає компіляцію для піддерева.

## 19.3 Конвертери значень

Коли тип даних джерела не збігається з типом властивості цілі (наприклад, `bool` → `Color`), використовують **конвертер** — клас, що реалізує `IValueConverter`:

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

<Label Text="★" TextColor="{Binding IsFavorite, Converter={StaticResource BoolToColor}}" />
```

## 19.4 Шаблон MVVM

**MVVM (Model–View–ViewModel)** — шаблон проєктування, що відокремлює бізнес-логіку від коду інтерфейсу.

```mermaid
flowchart LR
    V["View (XAML)"] -- "прив'язування, команди" --> VM["ViewModel"]
    VM -- "PropertyChanged" --> V
    VM --> M["Model (дані, правила)"]
```

| Складова | Роль |
|----------|------|
| **Model** | Дані та бізнес-правила (наприклад, клас `Contact`). У простих прикладах може бути відсутня |
| **View** | Вигляд: XAML-сторінка. Код-behind мінімальний |
| **ViewModel** | Посередник: властивості для прив’язування та команди; зазвичай є `BindingContext` сторінки |

Ні Model, ні ViewModel **не знають про View**. Це дає змогу тестувати логіку без інтерфейсу, повторно використовувати ViewModel та змінювати вигляд, не торкаючись логіки.

### Команди

Замість обробників подій елементи (наприклад, `Button`) прив’язуються до **команд** — об’єктів `ICommand`:

- `Execute(object)` — виконати дію;
- `CanExecute(object)` — чи доступна дія (якщо `false`, кнопка вимикається);
- `CanExecuteChanged` — подія, що сповіщає про зміну доступності.

Кнопка має властивості `Command` і `CommandParameter`. Базові класи — `Command` та `Command<T>`:

```csharp
AddCommand    = new Command(AddContact);
DeleteCommand = new Command(DeleteContact, () => SelectedContact is not null);
// після зміни вибору: ((Command)DeleteCommand).ChangeCanExecute();
```

```xml
<Button Text="Додати"   Command="{Binding AddCommand}" />
<Button Text="Видалити" Command="{Binding DeleteCommand}" />
```

### CommunityToolkit.Mvvm

Бібліотека **CommunityToolkit.Mvvm** (пакет NuGet) за допомогою генераторів коду прибирає шаблонний код:

```csharp
public partial class ContactsViewModel : ObservableObject
{
    [ObservableProperty]
    [NotifyCanExecuteChangedFor(nameof(DeleteCommand))]
    private Contact? selectedContact;            // згенерує властивість SelectedContact

    [ObservableProperty]
    private string newName = "";                  // властивість NewName

    public ObservableCollection<Contact> Contacts { get; } = new();

    [RelayCommand]
    private void Add()                            // команда AddCommand
    {
        if (string.IsNullOrWhiteSpace(NewName)) return;
        Contacts.Add(new Contact { Name = NewName });
        NewName = "";
    }

    [RelayCommand(CanExecute = nameof(CanDelete))]
    private void Delete() => Contacts.Remove(SelectedContact!);

    private bool CanDelete() => SelectedContact is not null;
}
```

Клас має бути `partial`, а поле для `[ObservableProperty]` — `private` із малої літери: властивість генерується з великої.

### Відображення списків

Для списків використовується **`CollectionView`** (елементи `ListView` і `TableView` у .NET 10 вважаються застарілими):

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

## 19.5 Спільні ресурси та стилі

**Ресурс** — об’єкт (колір, розмір, конвертер, стиль), оголошений один раз у `ResourceDictionary` і використаний у багатьох місцях. Це забезпечує **узгоджений вигляд** і дає змогу змінити його в одному місці.

**Рівні ресурсів:**

| Рівень | Де оголошується |
|--------|-----------------|
| Елемент | `Resources` елемента |
| Сторінка | `ContentPage.Resources` |
| Застосунок | `App.xaml` або словники `Resources/Styles/Colors.xaml`, `Styles.xaml` |

Ключ задається `x:Key`. Підключення:

- **`{StaticResource Key}`** — значення береться один раз під час завантаження XAML;
- **`{DynamicResource Key}`** — елемент стежить за ресурсом і оновлюється, якщо той змінюється під час роботи.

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

        <!-- неявний стиль: без x:Key діє на всі Label -->
        <Style TargetType="Label">
            <Setter Property="FontSize" Value="16" />
        </Style>
    </ResourceDictionary>
</Application.Resources>
```

```xml
<Button Text="Додати" Style="{StaticResource PrimaryButton}" />
```

Для світлої й темної тем використовується **`AppThemeBinding`**: `TextColor="{AppThemeBinding Light=Black, Dark=White}"`.

## Контрольні запитання

1. Чим відрізняється інтерфейс на основі подій від інтерфейсу з прив’язуванням даних?
2. Що таке `BindingContext`? Які режими прив’язування існують?
3. Для чого потрібні `INotifyPropertyChanged` і `ObservableCollection<T>`? Чому важлива перевірка зміни значення у `set`?
4. Що дає `x:DataType`?
5. Для чого потрібен конвертер і який інтерфейс він реалізує?
6. Опишіть складові MVVM і залежності між ними.
7. Що таке `ICommand` і як він пов’язаний із кнопкою?
8. Які можливості дає CommunityToolkit.Mvvm?
9. Чим відрізняються `StaticResource` і `DynamicResource`? Що таке неявний стиль?

## Література

- [Прив’язування даних і MVVM (Microsoft Learn)](https://learn.microsoft.com/dotnet/maui/xaml/fundamentals/mvvm)
- [Компільовані прив’язування (Microsoft Learn)](https://learn.microsoft.com/dotnet/maui/fundamentals/data-binding/compiled-bindings)
- [Зв’язування даних у .NET MAUI (Microsoft Learn)](https://learn.microsoft.com/uk-ua/training/modules/separate-ui-and-logic-with-data-binding/)
- [Створення модуля перегляду MVVM](https://learn.microsoft.com/uk-ua/training/modules/design-mvvm-viewmodel/)
- [Спільні ресурси та стилі](https://learn.microsoft.com/uk-ua/training/modules/use-shared-resources/)
- [MVVM Toolkit](https://learn.microsoft.com/uk-ua/dotnet/communitytoolkit/mvvm/)

Практика: [лабораторна робота №24](../labs/lab-24/README.md).

---

[◀️ До змісту лекцій](README.md) | [◀️ На головну](../../README.md)
