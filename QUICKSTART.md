# Швидкий старт / Quick Start Guide

## 🚀 Початок роботи з репозиторієм

### Крок 1: Клонування репозиторію

```bash
git clone https://github.com/yourusername/csharp-programming-course.git
cd csharp-programming-course
```

### Крок 2: Перегляд структури

```
csharp-programming-course/
├── docs/
│   ├── lectures/      # 14 лекцій з теорії
│   ├── labs/          # 21 лабораторна робота
│   ├── appendices/    # Додатки та довідники
│   └── images/        # Зображення та діаграми
├── examples/          # Приклади коду
├── resources/         # Корисні матеріали
└── templates/         # Шаблони для роботи
```

### Крок 3: Встановлення середовища

#### Windows

1. Завантажте [Visual Studio 2022 Community](https://visualstudio.microsoft.com/uk/vs/community/)
2. При встановленні оберіть workload ".NET desktop development"
3. Завантажте [Git for Windows](https://git-scm.com/download/win)

#### macOS

```bash
# Встановлення .NET SDK
brew install --cask dotnet-sdk

# Встановлення Visual Studio Code
brew install --cask visual-studio-code

# Встановлення Git
brew install git
```

#### Linux (Ubuntu/Debian)

```bash
# Встановлення .NET SDK
wget https://packages.microsoft.com/config/ubuntu/22.04/packages-microsoft-prod.deb -O packages-microsoft-prod.deb
sudo dpkg -i packages-microsoft-prod.deb
sudo apt-get update
sudo apt-get install -y dotnet-sdk-8.0

# Встановлення Visual Studio Code
sudo snap install code --classic

# Git зазвичай вже встановлений
sudo apt-get install git
```

### Крок 4: Перевірка встановлення

```bash
dotnet --version
git --version
```

---

## 📚 Як використовувати посібник

### Для студентів

1. **Початок курсу:**
   - Прочитайте [Лекцію 1](docs/lectures/lecture-01.md)
   - Виконайте [Лабораторну роботу №1](docs/labs/lab-01/README.md)

2. **Під час навчання:**
   - Дотримуйтесь послідовності лекцій та лабораторних
   - Звертайтесь до [глосарію](docs/appendices/appendix-03-glossary.md) при необхідності

3. **При виконанні лабораторних:**
   - Ознайомтесь з [вимогами до оформлення](docs/appendices/appendix-01-report-requirements.md)
   - Використовуйте шаблони з папки `templates/`

### Для викладачів

1. **Використання матеріалів:**
   - Матеріали під ліцензією CC BY-SA 4.0 (можна адаптувати)
   - Всі файли у форматі Markdown (легко редагувати)

2. **Адаптація курсу:**
   - Додайте власні приклади у `examples/`
   - Створіть додаткові завдання
   - Модифікуйте лабораторні під свої потреби

---

## 🔧 Робота з Git/GitHub

### Базові команди

```bash
# Отримання оновлень
git pull origin main

# Створення власної гілки
git checkout -b my-modifications

# Додавання змін
git add .
git commit -m "Опис змін"
git push origin my-modifications
```

### Fork для студентів

1. Натисніть "Fork" на сторінці репозиторію
2. Клонуйте свій fork:
   ```bash
   git clone https://github.com/YOUR_USERNAME/csharp-programming-course.git
   ```
3. Виконуйте завдання у своєму fork
4. Створюйте Pull Request при потребі

---

## 📖 GitHub Pages (Веб-версія)

Якщо увімкнено GitHub Pages, посібник доступний онлайн:

```
https://yourusername.github.io/csharp-programming-course/
```

### Налаштування GitHub Pages

1. Перейдіть до Settings → Pages
2. Source: Deploy from a branch
3. Branch: main, папка: / (root)
4. Збережіть та зачекайте ~5 хвилин

---

## 💡 Корисні посилання

### Офіційні ресурси

- [Microsoft Learn C#](https://learn.microsoft.com/uk-ua/dotnet/csharp/)
- [.NET Documentation](https://learn.microsoft.com/uk-ua/dotnet/)
- [Visual Studio Documentation](https://learn.microsoft.com/uk-ua/visualstudio/)

### Спільноти

- [Stack Overflow - C#](https://stackoverflow.com/questions/tagged/c%23)
- [Reddit r/csharp](https://www.reddit.com/r/csharp/)
- [DOU (Українська спільнота)](https://dou.ua/)

### Інструменти

- [LINQPad](https://www.linqpad.net/) - для швидкого тестування коду
- [.NET Fiddle](https://dotnetfiddle.net/) - онлайн C# компілятор
- [Replit](https://replit.com/) - онлайн IDE

---

## 🤝 Як допомогти проекту

### Повідомлення про помилки

Знайшли помилку? Створіть Issue:

1. Перейдіть до Issues
2. Натисніть "New Issue"
3. Опишіть проблему детально

### Внесок коду

1. Fork репозиторію
2. Створіть нову гілку
3. Внесіть зміни
4. Створіть Pull Request

### Що можна покращити

- 📝 Додати більше прикладів коду
- 🎯 Створити додаткові завдання
- 🌍 Перекласти англійською
- 🎨 Покращити оформлення
- 📹 Додати відео-туторіали

---

## 📄 Ліцензія

Цей проект розповсюджується під ліцензією **Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0)**.

Ви можете:
- ✅ Ділитися матеріалами
- ✅ Адаптувати під свої потреби
- ✅ Використовувати комерційно

За умови:
- 📌 Зазначення авторства
- 📌 Поширення на тих самих умовах

Детальніше: [LICENSE](LICENSE)

---

## 📧 Контакти

**Чернігівський національний педагогічний університет імені Т.Г. Шевченка**

- 🌐 Веб-сайт: [chnpu.edu.ua](https://chnpu.edu.ua/)
- 📧 Email: tech.edu@chnpu.edu.ua
- 📍 Адреса: вул. Полуботка, 53, м. Чернігів, 14013, Україна

**Автори:**
- Д.Ю. Борисов
- С.В. Горчинський

---

## ⭐ Підтримайте проект

Якщо цей посібник вам допоміг:

- ⭐ Поставте зірку на GitHub
- 🔄 Поділіться з іншими студентами
- 💬 Залиште відгук
- 🤝 Внесіть свій вклад

---

<div align="center">

**Успіхів у вивченні C#! 🚀**

Made with ❤️ by ЧНПУ ім. Т.Г. Шевченка

</div>
