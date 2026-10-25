# Homebrew Cask для SystemEQ for Mac

> 🇺🇦 Українська | 🇬🇧 [English](README.md) | 🇮🇹 [Italiano](README.it.md)

Системний параметричний еквалайзер для macOS 13+ — [основний репозиторій](https://github.com/denzam/SystemEQ-for-Mac).

## Встановлення

```bash
brew trust denzam/systemeq
brew install --cask denzam/systemeq/systemeq
```

Починаючи з Homebrew 6.0, сторонні тапи треба явно позначити довіреними —
без `brew trust` встановлення падає з `Refusing to load cask ... from untrusted
tap`. Власник тапу зробити це за вас не може, тому команда виконується один раз
на кожному Mac. На Homebrew 5 і старіших такої команди немає — пропустіть її.

Починаючи з v1.4.6, офіційні релізи містять застосунок із підписом Developer ID
та нотаризацією Apple; DMG також підписаний і нотаризований. Відкривайте застосунок
звичайним способом, без ручного зняття quarantine. Релізи до v1.4.4 включно мають
ad-hoc підпис; для них дотримуйтесь інструкцій у відповідних старих релізах.

## Оновлення

```bash
brew upgrade --cask systemeq
```

## Видалення

```bash
brew uninstall --cask systemeq
```

Секція `zap` у Cask також прибирає Application Support, Preferences та Caches:

```bash
brew uninstall --cask --zap systemeq
```

## Усунення несправностей

### `Error: Refusing to load cask ... from untrusted tap`

Homebrew 6.0 не завантажує сторонні тапи, поки ви не позначите їх довіреними, і
власник тапу зробити це за вас не може. Виконайте один раз на кожному Mac, а далі
встановлюйте чи оновлюйте як завжди:

```bash
brew trust denzam/systemeq
brew upgrade --cask systemeq   # або: brew install --cask denzam/systemeq/systemeq
```

У Homebrew 5 і старіших команди `trust` не існує — пропустіть її.

### Після оновлення застосунок знову просить доступ до мікрофона

Перший дозвіл на аудіо потрібен і підписаному, нотаризованому застосунку.
Ad-hoc збірка або зміна ідентичності підпису можуть спричинити повторний запит;
сумісні підписи Developer ID дозволяють macOS розпізнавати оновлення як той самий застосунок.
Див. [пояснення Apple](https://developer.apple.com/documentation/technotes/tn3127-inside-code-signing-requirements).

## Вимоги

- macOS 13 (Ventura) або новіша
- Apple Silicon або Intel Mac
- Аудіобекенд: на macOS 14.4+ SystemEQ автоматично захоплює системний звук через Native Process Tap; [BlackHole 2ch](https://github.com/ExistentialAudio/BlackHole) потрібен лише на macOS 13–14.3 або як резервний/ручний backend (встановлюється через вбудований Setup Assistant).

## Для розробників і мейнтейнерів

Оновлення Cask повністю автоматизоване: релізний workflow в [основному репозиторії](https://github.com/denzam/SystemEQ-for-Mac) автоматично оновлює `Casks/systemeq.rb` з новою версією та SHA-256 після кожної публікації релізу.

Ручне редагування `Casks/systemeq.rb` потрібне лише у разі зміни метаданих, залежностей або структури каска.

## Ліцензія

Формула в цьому репозиторії випущена під тією ж ліцензією, що й сам
SystemEQ for Mac — [GNU GPL v3](https://github.com/denzam/SystemEQ-for-Mac/blob/main/LICENSE).
