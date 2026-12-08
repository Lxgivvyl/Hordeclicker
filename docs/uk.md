# Hordeclicker

![Hordeclicker: екран тимчасового блокування створення персонажа за Орду у WoW Forever](../assets/hordeclicker-cover.jpg)

Безкоштовний портативний автоклікер для Windows x64, який автоматизує спроби створити персонажа за Орду у WoW Forever (World of Warcraft).

[![Завантажити безкоштовно: Windows x64](https://img.shields.io/badge/Download%20FREE%20%7C%20Windows%20x64-237447?style=for-the-badge)](https://github.com/Lxgivvyl/Hordeclicker/releases/download/v1.0.0/Hordeclicker-v1.0.win-x64.zip) [![Відеоінструкція на YouTube](https://img.shields.io/badge/Video%20tutorial-A92B2B?style=for-the-badge&logo=youtube&logoColor=white)](https://youtu.be/86Qr7rZCTDw)

[![Latest release](https://img.shields.io/github/v/release/Lxgivvyl/Hordeclicker?label=release&color=356baf)](https://github.com/Lxgivvyl/Hordeclicker/releases/latest) [![GitHub release downloads](https://img.shields.io/github/downloads/Lxgivvyl/Hordeclicker/total?label=downloads&color=526075)](https://github.com/Lxgivvyl/Hordeclicker/releases) [![GitHub stars](https://img.shields.io/github/stars/Lxgivvyl/Hordeclicker?label=stars&color=975b17)](https://github.com/Lxgivvyl/Hordeclicker/stargazers)

[Завантажити ZIP](https://github.com/Lxgivvyl/Hordeclicker/releases/download/v1.0.0/Hordeclicker-v1.0.win-x64.zip) · [Останній реліз](https://github.com/Lxgivvyl/Hordeclicker/releases/latest) · [Відеоінструкція](https://youtu.be/86Qr7rZCTDw) · [Повідомити про помилку](https://github.com/Lxgivvyl/Hordeclicker/issues/new?template=bug-report.md)

**Мови:** [English](../README.md) · [Deutsch](de.md) · [Français](fr.md) · [Español](es.md) · [Polski](pl.md) · [Русский](ru.md) · [Português (Brasil)](pt-BR.md) · [Italiano](it.md)

## Не можеш створити персонажа за Орду у WoW Forever?

Обмеження фракції встановлює гра. Hordeclicker надсилає Enter у вибране вікно WoW і розпізнає стан екрана, щоб визначити, коли зупинитися. Програма не розблоковує Орду, не прогнозує відкриття й не гарантує створення персонажа.

**Оновлення v1.0.2 (FIX-01):** Якщо захоплення або розпізнавання екрана недоступне, надсилання Enter може продовжуватися навіть після створення персонажа. Автоматична зупинка спрацьовує лише після достовірного розпізнавання екрана вибору персонажів. Для ручної зупинки натисни STOP або Ctrl+Shift+F8.

> Hordeclicker є незалежною сторонньою програмою, не схваленою Blizzard. Автоматичне введення може порушувати [ліцензійну угоду Blizzard](https://www.blizzard.com/en-gb/legal/08b946df-660a-40e4-a072-1fbde65173b1/blizzard-end-user-license-agreement) і призвести до санкцій щодо акаунта.

## Завантаження та запуск

1. Відкрий [останній реліз](https://github.com/Lxgivvyl/Hordeclicker/releases/latest) і розгорни **Assets**.
2. Завантаж `Hordeclicker-v1.0.win-x64.zip`. Архіви GitHub **Source code** (ZIP або TAR.GZ) не містять готової програми для Windows.
3. Звір SHA-256 архіву з [контрольною сумою](../SHA256SUMS.txt). У PowerShell із папки, де лежить ZIP, виконай:

   ```powershell
   Get-FileHash -Algorithm SHA256 -LiteralPath '.\Hordeclicker-v1.0.win-x64.zip'
   ```

4. Розпакуй **увесь** ZIP. Залиш папку `_internal` поруч із `Hordeclicker.exe` й запусти EXE з розпакованої папки. Встановлення не потрібне.
5. Вибери мови програми та клієнта WoW і дотримуйся інструкцій на екрані.

Збіг SHA-256 підтверджує цілісність файлу, а не його безпечність. Версія 1.0.2 пройшла локальні стендові перевірки на Windows 11 x64. Покращення сумісності з Windows 10 22H2 x64 включено, але практичне тестування Windows 10 і повне приймання цієї збірки у грі ще не завершено.

## Можливості

- Надсилає Enter у вибране вікно WoW, зокрема коли воно у фоні.
- Розпізнає зображення й текст на екрані створення персонажа та зупиняється, коли розпізнає повернення до вибору персонажів.
- Підтримує різні мови інтерфейсу та клієнта гри.

## Приватність і підтримка

Розпізнавання екрана виконується локально. Додаткова діагностика може зберігати знімки екрана на диск. Перед тим як додавати знімки чи журнали, видали дані акаунта та іншу особисту інформацію.

Якщо щось не працює, [створи GitHub Issue](https://github.com/Lxgivvyl/Hordeclicker/issues/new?template=bug-report.md) і вкажи версії програми та Windows, мову клієнта й кроки для відтворення проблеми.

## Добровільні пожертви

Hordeclicker можна безкоштовно завантажити й використовувати. Пожертви добровільні та не відкривають додаткових функцій, доступу до завантажень чи підтримки.

| Актив і мережа | Адреса |
| --- | --- |
| USDT — TRC20 (TRON) | `TLHBHGq5KdrL9quzyJ9BeiVK5mS4sVfk7t` |
| USDT — BEP20 (BNB Smart Chain) | `0xdbb8d08526a7926ffebc3a99348c79c8a90b1080` |
| SOL — Solana | `CdTupSYt234Nooo2apTjgvRMgqX6gUVzH6GwypGUG8sB` |

Для кожної адреси використовуй лише вказані актив і мережу.
