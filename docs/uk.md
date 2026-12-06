# Hordeclicker

![Hordeclicker: екран тимчасового блокування створення персонажа за Орду у WoW Forever](../assets/hordeclicker-cover.jpg)

Безкоштовний портативний автоклікер для Windows x64, який автоматизує спроби створити персонажа за Орду у WoW Forever (World of Warcraft).

[Релізи](https://github.com/Lxgivvyl/Hordeclicker/releases) · [Відеодемонстрація](https://youtu.be/86Qr7rZCTDw) · [Повідомити про помилку](https://github.com/Lxgivvyl/Hordeclicker/issues/new?template=bug-report.md) · [English](../README.md)

Hordeclicker надсилає Enter у вибране вікно WoW і розпізнає стан екрана, щоб визначити, коли зупинитися. Програма не розблоковує Орду, не прогнозує відкриття й не гарантує створення персонажа.

> Hordeclicker є незалежною сторонньою програмою, не схваленою Blizzard. Автоматичне введення може порушувати [ліцензійну угоду Blizzard](https://www.blizzard.com/en-gb/legal/08b946df-660a-40e4-a072-1fbde65173b1/blizzard-end-user-license-agreement) і призвести до санкцій щодо акаунта.

## Завантаження та запуск

1. Відкрий [Releases](https://github.com/Lxgivvyl/Hordeclicker/releases), вибери **v1.0.0** і розгорни **Assets**.
2. Завантаж `Hordeclicker-v1.0.0-win-x64.zip`. Архіви GitHub **Source code** (ZIP або TAR.GZ) не містять готової програми для Windows.
3. Звір SHA-256 архіву з [контрольною сумою](../SHA256SUMS.txt). У PowerShell із папки, де лежить ZIP, виконай:

   ```powershell
   Get-FileHash -Algorithm SHA256 -LiteralPath '.\Hordeclicker-v1.0.0-win-x64.zip'
   ```

4. Розпакуй **увесь** ZIP. Залиш папку `_internal` поруч із `Hordeclicker.exe` й запусти EXE з розпакованої папки. Встановлення не потрібне.
5. Вибери мови програми та клієнта WoW і дотримуйся інструкцій на екрані.

Збіг SHA-256 підтверджує цілісність файлу, а не його безпечність. Реліз перевірено на Windows 11 x64; Windows 10 не перевіряли.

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
