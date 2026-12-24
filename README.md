<p align="center"><img src="assets/icon.png" width="112" alt=""></p>

<h1 align="center">Altherra Offline</h1>

<p align="center">Лаунчер Minecraft-сервера <b>Altherra</b>. Швидкий, нативний, без зайвого.</p>


> **Гілка `offline`** — Altherra Offline: лише вхід за ніком, без входу Microsoft, червоне оформлення.
> Основна версія лаунчера — у гілці [`main`](../../tree/main). Релізи цієї гілки — `offline-v…`.

---

- **Ліцензія й без неї.** Вхід через Microsoft або просто за ніком; перемикання між акаунтами в один клік.
- **Ставить усе сам.** Java, Minecraft, Fabric і моди сервера: нічого не треба шукати й копіювати руками (на FreeBSD Java ставиться з пакетів).
- **Завжди актуальна збірка.** Коли на сервері оновлюються моди, лаунчер підтягне зміни перед наступним запуском.
- **Легкий.** Один файл на Rust + [Slint](https://slint.dev) без браузера всередині: відкривається миттєво й майже не їсть памʼяті.
- **Надійний.** Кожен файл перевіряється за контрольною сумою, а невдалі завантаження повторюються. Лаунчер ходить в інтернет лише через HTTPS і не дає серверу збірки виконати щось поза грою.

## Дві версії

| | **Altherra** | **Altherra Offline** |
|---|---|---|
| Вхід з ліцензією Microsoft | ✅ | — |
| Гра за ніком | після входу з ліцензійним акаунтом | ✅ одразу |
| Код входу Microsoft і Client ID | є | немає зовсім |
| Оформлення | бірюзове | червоне |

Обидві ставлять Java, Minecraft, Fabric і моди сервера, оновлюються самі й можуть стояти поруч.

Обидві завжди ставлять мод **Altherra Client** (його код — у [`client-mod/`](client-mod)): після кіку чи обриву звʼязку гра сама перепідключається до сервера, а кнопка «Вийти з гри» в меню паузи закриває Minecraft. Якщо на сервері немає Fabric API, лаунчер бере його з Modrinth.

### Гілки
- **`main`** — основна версія **Altherra**, релізи `launcher-v…` (саме вони «останні» на сторінці Releases).
- **`offline`** — **Altherra Offline**, релізи `offline-v…`. Відрізняється лише тим, що збирається без входу Microsoft і має своє оформлення; код спільний, зміни з `main` переносяться сюди.

## Завантажити

Основна версія — [останній реліз](../../releases/latest). Altherra Offline — у [релізах `offline-v…`](../../releases):

| Система | Altherra | Altherra Offline |
|---|---|---|
| Windows 10/11 | `Altherra-Setup-windows-x64.exe` | `Altherra-Offline-Setup-windows-x64.exe` |
| Linux (glibc і musl) | `Altherra-Setup-linux-x64.run` | `Altherra-Offline-Setup-linux-x64.run` |
| macOS 11+ (Apple Silicon та Intel) | `Altherra-macos.zip` | `Altherra-Offline-macos.zip` |
| FreeBSD 15 (x64) | `altherra-launcher-freebsd-x64` | `altherra-offline-freebsd-x64` |

Інсталятор для Linux запускається так: `sh Altherra-Setup-linux-x64.run`.

### FreeBSD

Інсталятора немає, лаунчер — це один файл. Java та OpenAL він бере з пакетів системи, решту скачує сам:

```sh
sudo pkg install openjdk25 openal-soft
mkdir -p ~/.local/bin
fetch -o ~/.local/bin/altherra-launcher https://github.com/b3nzobash/altherra-launcher/releases/latest/download/altherra-launcher-freebsd-x64
chmod +x ~/.local/bin/altherra-launcher
~/.local/bin/altherra-launcher
```

Для Altherra Offline візьми `altherra-offline-freebsd-x64` з останнього релізу `offline-v…`.

Збирача сміття ZGC у Java для FreeBSD немає, тож гра працює з G1. Частина модів має бібліотеки лише для Windows, Linux і macOS: зокрема, Simple Voice Chat не знаходить свого Opus, тому голосовий чат може не працювати.

Встановлений лаунчер оновлюється сам: коли виходить нова версія, зверху зʼявляється кнопка «Оновити». Оновлення підписані ключем Ed25519, тож підмінений файл лаунчер не встановить.

## Як видалити

Видаляється сам лаунчер. Світи, налаштування, скріншоти й акаунти лишаються в теці гри — її можна видалити окремо (останній крок).

### Windows
1. **Параметри → Програми → Встановлені програми** (або **Панель керування → Програми та компоненти**).
2. Знайди **Altherra** або **Altherra Offline** → **Видалити**.

Або: меню «Пуск» → тека **Altherra** → **Видалити Altherra**.

### Linux
- У меню програм: правий клік на **Altherra** → **Видалити Altherra**.
- Або в терміналі:
  ```bash
  sh ~/.local/share/altherra-launcher/uninstall.run --uninstall   # Altherra
  sh ~/.local/share/altherra-offline/uninstall.run --uninstall    # Altherra Offline
  ```

### macOS
Перетягни **Altherra** (або **Altherra Offline**) із «Програм» у Кошик.

### FreeBSD
Видали файл лаунчера: `rm ~/.local/bin/altherra-launcher`.

### Файли гри
Якщо хочеш прибрати й світи, налаштування та акаунти:

| Система | Тека |
|---|---|
| Windows | `%APPDATA%\.altherra` (встав у рядок адреси Провідника) |
| Linux і FreeBSD | `~/.altherra` |
| macOS | `~/Library/Application Support/altherra` |

Тека спільна для обох версій — видаляй її, лише якщо прибираєш обидві.

## Збирання

```bash
cargo build --release                        # Altherra
cargo build --release --no-default-features  # Altherra Offline
```

---

Не є офіційним продуктом Minecraft. Не схвалено Mojang чи Microsoft і не повʼязано з ними. Шрифти Unbounded, Manrope і JetBrains Mono — за ліцензією SIL OFL 1.1 (`ui/fonts`). Made with Slint.

## Ліцензія

[GNU GPL v3](LICENSE) або новіша. Код відкритий: можна читати, перевіряти, збирати самому й змінювати за умовами ліцензії.

## Code signing policy

Windows releases of **Altherra** (`launcher-v…` tags) are built from this repository by GitHub Actions and are intended to be signed.
Free code signing provided by [SignPath.io](https://about.signpath.io), certificate by [SignPath Foundation](https://signpath.org).

- **Committers and reviewers:** [b3nzobash](https://github.com/b3nzobash)
- **Approvers:** [b3nzobash](https://github.com/b3nzobash)

Only binaries built by the CI workflow from tagged commits of this repository are submitted for signing. Nothing built locally is signed.

**Privacy policy.** This program does not transfer any information to other networked systems unless it is needed for what the user asked it to do:
signing in with a Microsoft account (Microsoft, Xbox Live, Mojang), downloading the game, Java and mods (Mojang, Fabric, Modrinth, the Altherra server; on FreeBSD also Maven Central),
checking for launcher updates (GitHub) and checking the server status. The launcher has no analytics or telemetry.
The privacy policy of the Altherra project: https://altherra.com.ua/privacy

