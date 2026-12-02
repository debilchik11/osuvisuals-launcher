# OsuVisuals — лаунчер

Два проекта в одном репозитории:

| папка | что внутри |
|---|---|
| `osuvisuals-src/` | исходники мода (Gradle, Fabric 1.21.11, Java 21), собранный jar кладётся в `build/libs/` |
| `launcher/` | лаунчер: апдейтер на C + сборка под Windows через zig/mingw |

## Быстрый старт (мод)

```bash
cd osuvisuals-src
./gradlew build          # нужен JDK 21 → build/libs/osuvisuals-<version>.jar
```

## Быстрый старт (апдейтер)

```bash
./launcher/build.sh 0.1.0    # → build/updater.exe, build/OsuVisualsLauncher.exe, build/latest.json
```

Кросс-компиляция из Linux: `zig` (0.13+) подставляется автоматически.
На Windows — MSYS2/Git-Bash + zig или mingw-w64 (`x86_64-w64-mingw32-gcc`).

## Автообновление через GitHub

Полная инструкция: **[GITHUB-SETUP.md](GITHUB-SETUP.md)**. Коротко:

```bash
git tag v0.1.0 && git push origin v0.1.0
```

GitHub Actions соберёт `.exe`, создаст релиз и обновит `latest.json` в `main`.
`updater.exe` читает манифест, сверяет версию и SHA-256, качает и запускает новую сборку.

## Ключи апдейтера

`--check` (только проверить) · `--json` · `--silent` · `--no-run` · `--url=...`

Коды выхода: `0` — скачано/актуально, `1` — ошибка, `2` — обновлений нет.
