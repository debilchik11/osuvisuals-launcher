# Авто-обновление через GitHub — пошагово

Схема: **GitHub Releases хранят файлы**, файл `latest.json` в ветке `main` — «манифест».
`updater.exe` читает манифест по raw-ссылке, сравнивает версию, качает `.exe`, проверяет SHA-256 и запускает.

```
тег v0.1.1  ──►  GitHub Actions  ──►  Release с OsuVisualsLauncher.exe
                        │
                        └──────────►  latest.json в main (version/url/sha256/size)
                                              │
updater.exe ── читает ────────────────────────┘
        └── качает по url → проверяет sha256 → пишет version.txt → запускает новый exe
```

---

## 0. Что уже готово в воркспейсе

| файл | что это |
|---|---|
| `launcher/src/updater.c` | апдейтер: HTTP(S) через WinHTTP, JSON, SHA-256, версии, лог |
| `launcher/src/launcher_stub.c` | тестовая «заглушка» лаунчера (показывает версию из `version.txt`) |
| `launcher/build.sh` | сборка обоих `.exe` (zig/mingw), генерит `latest.json` и `config.ini` |
| `build/updater.exe`, `build/OsuVisualsLauncher.exe` | уже собранные PE32+ (x86-64) |
| `.github/workflows/release.yml` | сборка по тегу + публикация релиза + обновление `latest.json` |
| `latest.json` | шаблон манифеста в корне репозитория |

---

## 1. Создать репозиторий

1. Зайди на github.com → **New repository**.
2. Имя: `osuvisuals-launcher`. Видимость: **Public** (важно: raw-ссылки из приватного репо
   обычным `updater.exe` не читаются, нужен токен).
3. **Не** добавляй README/лицензию — проще залить готовое.

Локально:

```bash
cd /путь/к/воркспейсу
git init
git add .
git commit -m "updater + workflow"
git branch -M main
git remote add origin https://github.com/debilchik11/osuvisuals-launcher.git
git push -u origin main
```

Если git просит пароль — используй **Personal Access Token** (`Settings → Developer settings →
Tokens (classic) → Generate new token`, права `repo`) вместо пароля, или `gh auth login`.

---

## 2. Включить Actions

`Settings → Actions → General → Workflow permissions` → **Read and write permissions** → Save.
Без этого шаг «Обновить latest.json» не сможет пушить.

---

## 3. Логин уже прописан

Ник **`debilchik11`** уже вписан в `launcher/build.sh` и `latest.json`, поэтому ссылки
`https://raw.githubusercontent.com/debilchik11/osuvisuals-launcher/main/latest.json`
работают сразу. Если назовёшь репозиторий иначе — поменяй имя в этих двух файлах.

---

## 4. Первый релиз: `v0.1.0`

```bash
git tag v0.1.0
git push origin v0.1.0
```

Что произойдёт автоматически:
1. Actions соберёт `OsuVisualsLauncher.exe` и `updater.exe`;
2. создаст релиз `v0.1.0` и приложит файлы;
3. закоммитит `latest.json` с правильными `sha256`, `size` и ссылкой на ассет.

Проверить: вкладка **Actions** (зелёная галочка) → **Releases** (файлы) → файл `latest.json`
в `main` (внутри должен быть твой `sha256`).

---

## 5. Локальный тест на ПК

1. Скачай из релиза `updater.exe` и положи в любую папку, например `C:\OV\`.
2. Рядом создай `config.ini`:

```ini
[update]
manifest_url=https://raw.githubusercontent.com/debilchik11/osuvisuals-launcher/main/latest.json
channel=stable
install_dir=
```

3. Запусти `updater.exe --check` — покажет, какой установлен и какой в сети.
4. `updater.exe` — скачает сборку в `C:\OV\install\downloads\`, сверит sha256,
   запишет `install\version.txt` и запустит `.exe`. Лог — `updater.log`.

Полезные ключи:

| ключ | смысл |
|---|---|
| `--check` | только проверить, ничего не качать |
| `--json` | вывод в JSON (удобно для лаунчера) |
| `--silent` | без консольного вывода |
| `--no-run` | скачать, но не запускать |
| `--url=...` | подменить манифест (тест ветки/другого канала) |

---

## 6. Выпуск обновления: `v0.1.1`

```bash
# что-то поправил в launcher/src/...
git add -A && git commit -m "fix: ..." && git push
git tag v0.1.1
git push origin v0.1.1
```

`latest.json` обновится сам. У пользователей `updater.exe` при следующем запуске
увидит `1.1 > 1.0`, скачает новый файл, проверит хеш и запустит.

---

## 7. Как это встроить в настоящий лаунчер (следующий этап)

Порядок запуска у пользователя:

1. `OsuVisualsLauncher.exe` стартует;
2. в фоне запускает `updater.exe --json --no-run` и читает его stdout:
   `{"status":"update-available","local":"0.1.0","latest":"0.1.1","size":34816}`
3. если есть обновление — показывает полосу прогресса (апдейтер уже пишет `%` в лог);
4. после `"status":"ok"` подменяет свой exe: скачанный файл лежит в
   `install\downloads\` — либо просто запускает его, либо копирует поверх себя через
   `MoveFileEx(..., MOVEFILE_REPLACE_EXISTING)` при выходе.

Что добавить позже (могу сделать):
- **каналы** `stable` / `beta` — разные манифесты (`latest.json`, `latest-beta.json`);
- **инкрементальные обновления** (только изменённые файлы, zip + манифест со списком);
- **подпись манифеста** ed25519, чтобы нельзя было подсунуть свой `.exe` (сейчас защита — только HTTPS + sha256 из того же репозитория);
- **свой домен** (`updates.osuvisuals.xx`) вместо raw.githubusercontent — быстрее и не блокируется.

---

## Частые проблемы

| симптом | причина |
|---|---|
| `HTTP 404` на манифест | неверный логин/репо, или файл `latest.json` не в `main` |
| `HTTP 403` | репозиторий приватный, либо сработал лимит GitHub API |
| «Размер не совпал» | файл ещё докачивается/перезаписан; в манифесте `size` от другого файла |
| «SHA-256 не совпал» | в манифесте хеш от старой сборки — пересобери релиз |
| Апдейтер ничего не пишет | запусти без `--silent`, смотри `updater.log` |
| Windows SmartScreen | неподписанный exe; подпись требует сертификат code signing |
