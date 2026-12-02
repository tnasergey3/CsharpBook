# 🛠 Встановлення середовища розробки

[◀️ На головну](../README.md)

---

## 📋 Зміст

- [Що потрібно встановити](#-що-потрібно-встановити)
- [Вибір середовища розробки](#-вибір-середовища-розробки)
- [.NET 10 SDK](#-net-10-sdk)
- [Visual Studio 2026 Community](#-visual-studio-2026-community)
- [JetBrains Rider](#-jetbrains-rider)
- [Visual Studio Code](#-visual-studio-code)
- [Git та GitHub](#-git-та-github)
- [Перевірка встановлення](#-перевірка-встановлення)
- [Перший проєкт](#-перший-проєкт)
- [Типові проблеми](#-типові-проблеми)

---

## 📦 Що потрібно встановити

| Компонент | Версія | Навіщо |
|-----------|--------|--------|
| [.NET SDK](https://dotnet.microsoft.com/download) | **10** (C# 14) | Компілятор і середовище виконання |
| Середовище розробки (IDE) | на вибір, див. нижче | Написання, запуск і налагодження коду |
| [Git](https://git-scm.com/downloads) | остання | Контроль версій (лабораторні 11–12, модульний контроль 2) |
| Обліковий запис [GitHub](https://github.com/) | — | Публікація проєктів |

---

## 🧭 Вибір середовища розробки

| Середовище | Windows | macOS | Linux | Вартість для навчання |
|------------|:-------:|:-----:|:-----:|-----------------------|
| **Visual Studio 2026 Community** | ✅ | ❌ | ❌ | Безкоштовно |
| **JetBrains Rider** | ✅ | ✅ | ✅ | Безкоштовно для некомерційного використання |
| **Visual Studio Code** + C# Dev Kit | ✅ | ✅ | ✅ | Безкоштовно |

- **Windows** — рекомендовано Visual Studio 2026 (за ним написані лекції та лабораторні).
- **macOS / Linux** — Rider (повноцінна IDE) або VS Code (легкий редактор).
- Матеріали курсу однакові для всіх середовищ: відрізняються лише кроки створення проєкту та меню.

---

## ⚙️ .NET 10 SDK

1. Відкрийте [dotnet.microsoft.com/download](https://dotnet.microsoft.com/download).
2. Завантажте **.NET 10 SDK** (саме SDK, а не лише Runtime) для вашої ОС.
3. Запустіть інсталятор і дотримуйтесь підказок.
4. Перезапустіть термінал і виконайте перевірку: `dotnet --version`.

> 💡 Visual Studio 2026 встановлює .NET SDK разом із робочим навантаженням, тож окремо його ставити не обов’язково. Rider і VS Code потребують окремо встановленого SDK.

---

## 🟣 Visual Studio 2026 Community

**Лише Windows.**

### Системні вимоги

- Windows 11 (64-розрядна), включно з ARM64; Windows Server 2019/2022/2025.
- ОЗП: мінімум 4 ГБ, рекомендовано 16 ГБ.
- Диск: типове встановлення потребує 20–50 ГБ вільного місця; рекомендовано SSD.
- Екран: мінімум 1366 × 768, рекомендовано 1920 × 1080.

Джерело: [Visual Studio 2026 System Requirements](https://learn.microsoft.com/en-us/visualstudio/releases/2026/vs-system-requirements).

### Кроки

1. Завантажте інсталятор зі сторінки [visualstudio.microsoft.com](https://visualstudio.microsoft.com/) → **Community**.
2. Запустіть **Visual Studio Installer**.
3. На вкладці **Робочі навантаження** (Workloads) виберіть **Розробка настільних застосунків .NET** (.NET desktop development).
4. Натисніть **Встановити** і дочекайтеся завершення.
5. Запустіть Visual Studio та увійдіть з обліковим записом Microsoft (за бажанням).

> 💡 Якщо потрібно додати навантаження пізніше: **Visual Studio Installer → Змінити**.

---

## 🟠 JetBrains Rider

Кросплатформна IDE для .NET: **Windows, macOS, Linux**.

### Системні вимоги

- Процесор: 4 ядра, x86_64 або arm64.
- ОЗП: 8 ГБ (3 ГБ доступно для IDE).
- Диск: 10 ГБ вільного місця.
- Екран: мінімум 1280 × 720.
- ОС: Windows 10/11; macOS 15 і 26; Ubuntu 24.04/26.04 LTS, Fedora 43/44, Debian 13 (GNOME або KDE Plasma).
- Java встановлювати не потрібно — JetBrains Runtime входить до складу IDE.

Джерело: [Rider — Installation guide](https://www.jetbrains.com/help/rider/Installation_guide.html).

### Встановлення (рекомендований спосіб — Toolbox)

1. Встановіть **.NET 10 SDK** (див. розділ вище).
2. Завантажте **JetBrains Toolbox App** зі сторінки [jetbrains.com/toolbox-app](https://www.jetbrains.com/toolbox-app/) і встановіть його.
3. У Toolbox знайдіть **Rider** та натисніть **Install**. Toolbox також керує оновленнями.

Альтернатива — окремий інсталятор зі сторінки [jetbrains.com/rider](https://www.jetbrains.com/rider/):

| ОС | Формат |
|----|--------|
| Windows | `.exe` |
| macOS | `.dmg` (окремі збірки для Intel і Apple Silicon) |
| Linux | `.tar.gz`: розпакуйте в окрему чисту папку (наприклад, `/opt`) і запустіть `./bin/Rider.sh` |

> ⚠️ Для Linux не рекомендується встановлення через Snap (можливе зниження продуктивності) — краще Toolbox.

### Активація безкоштовної ліцензії

Rider безкоштовний для **некомерційного використання**, зокрема для навчання та самоосвіти (потрібна версія 2024.2.7 або новіша).

1. Запустіть Rider і виберіть **Help → Manage Licenses** (на екрані привітання — **Licenses**).
2. Оберіть **Non-commercial use** і прийміть умови.
3. Увійдіть у **JetBrains Account** (його можна створити безкоштовно) і натисніть **Start Non-Commercial Use**.

Ліцензія діє один рік і продовжується автоматично, якщо ви користувалися Rider протягом останніх шести місяців. Активація потребує інтернету, після неї Rider працює офлайн. Якщо ви плануєте випускати продукт із комерційною метою, потрібна комерційна ліцензія.

Джерело: [Rider — Register](https://www.jetbrains.com/help/rider/Register.html).

### Налаштування

1. На екрані привітання виберіть **New Solution** → шаблон **Console Application** (Консольний застосунок).
2. У полі **Target framework** вкажіть **net10.0**; у полі **Language** — **C#**.
3. Якщо Rider не знаходить SDK: **Settings → Build, Execution, Deployment → Toolset and Build** → вкажіть шлях до .NET CLI (`dotnet`).
4. Для зручності: у **Settings → Editor → Font** збільшіть шрифт для екрана проєктора.

### Відповідність меню Visual Studio та Rider

| Дія | Visual Studio 2026 | Rider |
|-----|--------------------|-------|
| Запустити | `Ctrl+F5` (без налагодження) / `F5` | `Ctrl+F5` / `Shift+F10` (Run) |
| Налагодження | `F5` | `Shift+F9` (Debug) |
| Крок з заходом | `F11` | `F7` |
| Крок з обходом | `F10` | `F8` |
| Форматувати код | `Ctrl+K, Ctrl+D` | `Ctrl+Alt+Enter` (Reformat Code) |
| Швидкі дії | `Ctrl+.` | `Alt+Enter` |

> ⚠️ Клавіші залежать від обраної схеми (keymap): наведено схеми за замовчуванням для Windows. Якщо ви звикли до Visual Studio, у Rider можна вибрати схему **Visual Studio** (**Settings → Keymap**).

---

## 🔵 Visual Studio Code

Легкий редактор для **Windows, macOS, Linux**.

1. Встановіть [Visual Studio Code](https://code.visualstudio.com/).
2. Встановіть **.NET 10 SDK** (див. вище).
3. У панелі розширень (`Ctrl+Shift+X`) встановіть **C# Dev Kit** (разом із ним підтягнеться розширення C#).
4. Відкрийте папку з проєктом (**File → Open Folder**) і запускайте з вбудованого терміналу: `dotnet run`.

---

## 🐙 Git та GitHub

1. Встановіть [Git](https://git-scm.com/downloads).
2. Створіть обліковий запис на [github.com](https://github.com/).
3. Налаштуйте ім’я та пошту (вони потрапляють у кожен коміт):

```bash
git config --global user.name "Ваше Ім'я Прізвище"
git config --global user.email "your@email.com"
```

4. Перевірте: `git config --global --list`.

> 💡 Студентам доступний [GitHub Student Developer Pack](https://education.github.com/pack).

---

## ✅ Перевірка встановлення

```bash
dotnet --version
dotnet --list-sdks
git --version
```

Очікуваний результат:

- `dotnet --version` — номер, що починається з `10.` (наприклад, `10.0.xxx`);
- `dotnet --list-sdks` — у списку є рядок `10.0.xxx`;
- `git --version` — наприклад, `git version 2.x.x`.

---

## 🚀 Перший проєкт

### Через термінал (будь-яка ОС і середовище)

```bash
dotnet new console -n MyFirstProject
cd MyFirstProject
dotnet run
```

У консолі має з’явитися `Hello, World!`.

### Visual Studio 2026

**Файл → Створити → Проєкт** → шаблон **Консольний застосунок** (C#) → вкажіть назву → платформа **.NET 10.0** → **Створити** → `Ctrl+F5`.

### Rider

**New Solution** → **Console Application** → Target framework **net10.0** → **Create** → `Ctrl+F5`.

---

## 🩹 Типові проблеми

| Проблема | Що робити |
|----------|-----------|
| `dotnet` не розпізнається як команда | Перезапустіть термінал або комп’ютер; переконайтеся, що каталог .NET додано до змінної `PATH` |
| `dotnet --version` показує стару версію | Установіть .NET 10 SDK; перегляньте `dotnet --list-sdks` |
| У списку шаблонів немає «Консольний застосунок» | Visual Studio Installer → **Змінити** → додайте навантаження **Розробка настільних застосунків .NET** |
| Rider не бачить SDK | Установіть .NET 10 SDK та перезапустіть Rider; перевірте шлях у **Toolset and Build** |
| Rider просить ліцензію | **Help → Manage Licenses → Non-commercial use** і увійдіть у JetBrains Account |
| Повільний запуск Rider у Windows | Додайте каталог IDE у винятки Windows Defender |
| Помилка «немає місця на диску» під час встановлення VS | Звільніть 20–50 ГБ або виберіть менше компонентів |

---

[◀️ На головну](../README.md) | [📖 Лекція 1 ▶️](lectures/lecture-01.md)
