<div align="center">
  <img src="assets/lumen.svg" width="96" height="96" alt="Lumen Browser">
  <h1>L U M E N</h1>
  <p><strong>Быстро. Тихо. Без рекламы.</strong></p>
  <p>Современный браузер на Rust блокировкой рекламы и гибкой персонализацией.</p>
  <p>
    <a href="https://github.com/L4NOTTE/LUMEN-IS-Web-browser/releases/latest"><img src="https://img.shields.io/github/v/release/L4NOTTE/LUMEN-IS-Web-browser?style=for-the-badge&amp;color=e76aa8&amp;label=Release" alt="Последний релиз"></a>
    <img src="https://img.shields.io/badge/Rust-native-24262c?style=for-the-badge&amp;logo=rust" alt="Rust">
    <img src="https://img.shields.io/badge/Windows-x64-24262c?style=for-the-badge" alt="Windows x64">
    <img src="https://img.shields.io/badge/Linux-Preview-24262c?style=for-the-badge&amp;logo=linux" alt="Linux Preview">
  </p>
  <p>
    <a href="https://github.com/L4NOTTE/LUMEN-IS-Web-browser/releases/latest"><strong>Скачать Lumen</strong></a> ·
    <a href="#возможности">Возможности</a> ·
    <a href="#встроенный-vpn">VPN</a> ·
    <a href="https://github.com/L4NOTTE/LUMEN-IS-Web-browser/issues">Обратная связь</a>
  </p>
</div>

---

## О проекте

**Lumen Browser** — браузер для повседневной работы, созданный с акцентом на удобство, лаконичный интерфейс и управляемое потребление ресурсов. В одном приложении объединены привычная навигация, персонализация, блокировка рекламы, инструменты разработчика.

Основная логика написана на **Rust**, а пользовательский интерфейс — на HTML, CSS и JavaScript. Для отображения веб-страниц Windows использует Microsoft Edge WebView2 на базе Chromium, а Linux — WebKitGTK.

Lumen — самостоятельное приложение со своим интерфейсом и логикой управления браузером, а не новый движок рендеринга веб-страниц.

## Возможности

| Возможность | Описание |
| :--- | :--- |
| **Встроенный VPN** | VLESS, HTTPS-подписки, выбор серверов и проверка подключения через Xray-core. |
| **Блокировка рекламы** | Сетевые и косметические фильтры для скрытия рекламных элементов. |
| **Персонализация** | Светлая и тёмная темы, акцентные цвета, шрифты и собственный фон новой вкладки. |
| **Вкладки и окна** | Перетаскивание вкладок, перенос между окнами, восстановление закрытых вкладок и сеанса. |
| **Стартовая страница** | Поиск, быстрые ссылки, настраиваемый фон и подсказки из локальной истории. |
| **Оптимизация памяти** | Усыпление неактивных вкладок и экономный режим. |
| **Расширения** | Экспериментальная поддержка расширений на Windows, включая интеграцию Shazam. |
| **DevTools** | Инструменты разработчика WebView2 и WebKit Inspector. |
| **Загрузки** | Прогресс, отмена, история, поиск и открытие скачанных файлов. |
| **Инкогнито** | Отдельный сеанс без записи истории посещений и загрузок в обычный профиль. |
| **Масштабирование** | Индивидуальный масштаб для сайтов с сохранением между запусками. |
| **Обновления** | Проверка новых выпусков через GitHub Releases и подписанный манифест обновления. |

Перечисленные возможности относятся прежде всего к Windows. Linux находится на стадии Preview и пока не достиг полного функционального равенства с Windows.

## Скачать Lumen

**Актуальный релиз: 0.6.0 · 6 декабря 2026 года.**

| Платформа | Сборка | Скачать |
| :--- | :--- | :--- |
| Windows x64 | Установщик | [LumenSetup.exe](https://github.com/L4NOTTE/LUMEN-IS-Web-browser/releases/download/v0.6.0/LumenSetup.exe) |
| Windows x64 | Portable | [Portable.x64.zip](https://github.com/L4NOTTE/LUMEN-IS-Web-browser/releases/download/v0.6.0/Portable.x64.zip) |
| Ubuntu x64 · Preview | DEB | [lumen_0.6.0_amd64.deb](https://github.com/L4NOTTE/LUMEN-IS-Web-browser/releases/download/v0.6.0/lumen_0.6.0_amd64.deb) |
| Linux x86_64 · Preview | TAR.GZ | [lumen-0.6.0-linux-x86_64.tar.gz](https://github.com/L4NOTTE/LUMEN-IS-Web-browser/releases/download/v0.6.0/lumen-0.6.0-linux-x86_64.tar.gz) |

[Последний релиз](https://github.com/L4NOTTE/LUMEN-IS-Web-browser/releases/latest) · [Все версии](https://github.com/L4NOTTE/LUMEN-IS-Web-browser/releases) · [Контрольные суммы SHA-256](https://github.com/L4NOTTE/LUMEN-IS-Web-browser/releases/download/v0.6.0/SHA256SUMS.txt)

### Установка на Windows

Для запуска требуется Windows x64 и установленный [Microsoft Edge WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/).

1. Скачайте `LumenSetup.exe`.
2. Если Lumen уже установлен, закройте все его окна.
3. Запустите установщик и следуйте инструкциям.
4. Откройте браузер и настройте его под себя.

Для портативной версии распакуйте архив целиком и запустите `Lumen.cmd`. Профиль хранится рядом с браузером. Для работы VPN необходим комплектный `xray.exe`.

### Linux Preview

Для Ubuntu x64 доступен пакет DEB. После загрузки выполните в каталоге со скачанным файлом:

```bash
sudo apt install ./lumen_0.6.0_amd64.deb
```

Также доступен архив TAR.GZ для запуска при наличии необходимых системных зависимостей. Подробнее о Linux, совместимости и ограничениях — в [LINUX.md](LINUX.md) и [LINUX-PARITY.md](LINUX-PARITY.md).

## Что нового в Lumen 0.6.0

### Windows

- Добавлена отдельная ручка перемещения окна рядом с кнопкой новой вкладки. Она доступна даже при большом количестве открытых вкладок.
- Двойной щелчок по ручке разворачивает окно или восстанавливает его прежний размер.
- Добавлена раздельная очистка кэша и cookie. По умолчанию выбран только кэш.

### Linux

- Опубликованы DEB-пакет и архив Ubuntu x64 на WebKitGTK.
- Добавлена выборочная очистка кэша и cookie.

[Подробности релиза](https://github.com/L4NOTTE/LUMEN-IS-Web-browser/releases/tag/v0.6.0) · [История обновлений](UPDATES.md)

## Горячие клавиши

<details>
<summary><strong>Показать все сочетания клавиш</strong></summary>

| Сочетание | Действие |
| :--- | :--- |
| `Ctrl + T` | Новая вкладка |
| `Ctrl + W` | Закрыть вкладку |
| `Ctrl + Shift + T` | Восстановить закрытую вкладку |
| `Ctrl + Tab` / `Ctrl + Shift + Tab` | Следующая / предыдущая вкладка |
| `Ctrl + 1…9` | Перейти к вкладке по номеру |
| `Ctrl + L` / `F6` | Выделить адресную строку |
| `Alt + ←` / `Alt + →` | Назад / вперёд |
| `Ctrl + R` / `F5` | Обновить страницу |
| `Ctrl + +` / `Ctrl + −` | Изменить масштаб |
| `Ctrl + колесо` | Изменить масштаб |
| `Ctrl + 0` | Сбросить масштаб |
| `Ctrl + H` | История |
| `Ctrl + J` | Загрузки |
| `Ctrl + Shift + N` | Окно инкогнито |
| `Ctrl + ,` | Настройки |
| `F12` / `Ctrl + Shift + I` | DevTools |
| `F11` | Полноэкранный режим |

</details>

## Технологии и платформы

| Компонент | Технология |
| :--- | :--- |
| Основная логика | Rust |
| Оконная подсистема | tao, wry |
| Движок Windows | WebView2 / Chromium |
| Движок Linux | GTK / WebKitGTK |
| Интерфейс | HTML, CSS, JavaScript |
| VPN на Windows | Xray-core |

Windows x64 — основная платформа. Linux Preview развивается на отдельном движке и имеет ограничения в поддержке расширений, сетевых фильтров и оптимизации памяти.

В этом репозитории опубликованы готовые сборки и документация. Для самостоятельной сборки Rust-приложения необходим полный исходный комплект проекта; простого клонирования текущего репозитория недостаточно.

## Безопасность и конфиденциальность

Lumen предусматривает отдельный режим инкогнито, проверки подписи манифеста обновления, проверку целостности артефактов и ограничения взаимодействия веб-страниц с нативной логикой. Результаты проверок конкретных версий опубликованы в документации проекта.

Важно учитывать:

- режим инкогнито не обеспечивает анонимность в интернете;
- блокировка рекламы не гарантирует удаление всех рекламных элементов;
- совместимость расширений зависит от API WebView2;
- WebView2 Runtime обновляется отдельно через Microsoft;
- очистка истории загрузок не удаляет скачанные файлы;
- Linux Preview не обладает всеми возможностями Windows-версии.

Lumen продолжает развиваться. Результаты предыдущих аудитов не являются гарантией отсутствия уязвимостей в новых версиях.

## Документация

| Документ | Назначение |
| :--- | :--- |
| [CHECKS.md](CHECKS.md) | Проверки и известные ограничения |
| [SECURITY.md](SECURITY.md) | Безопасность и результаты аудитов |
| [PERFORMANCE.md](PERFORMANCE.md) | Производительность и методика измерений |
| [UPDATES.md](UPDATES.md) | История обновлений |
| [LINUX.md](LINUX.md) | Документация Linux Preview |
| [LINUX-PARITY.md](LINUX-PARITY.md) | Сравнение возможностей Windows и Linux |
| [SIGNING.md](SIGNING.md) | Подписание сборок |
| [REPORT.md](REPORT.md) | Отчёты разработки |

## Обратная связь

Нашли ошибку или хотите предложить новую возможность? Откройте [Issues](https://github.com/L4NOTTE/LUMEN-IS-Web-browser/issues) и укажите версию браузера, операционную систему, шаги воспроизведения и ожидаемое поведение.

Не публикуйте личные VPN-ключи, ссылки на подписки, cookie и другие конфиденциальные данные.

---

<div align="center">
  <img src="assets/lumen.svg" width="42" height="42" alt="Lumen">
  <p><strong>Lumen Browser</strong></p>
  <p>Быстро. Тихо. Без рекламы.</p>
  <p><a href="https://github.com/L4NOTTE/LUMEN-IS-Web-browser/releases/latest">Скачать</a> · <a href="https://github.com/L4NOTTE/LUMEN-IS-Web-browser/issues">Обратная связь</a></p>
</div>
