# Сборка yt-dlp для Windows и перенос веток между форками

## 1. Собрать `yt-dlp.exe` для Windows x64

Установи Python 3.14 x64. Открой PowerShell в корне репозитория и выполни:

```powershell
py -V:3.14 devscripts/install_deps.py --include-group pyinstaller --include-extra pin-curl-cffi
py -V:3.14 devscripts/make_lazy_extractors.py
py -V:3.14 -m bundle.pyinstaller
```

Используй один и тот же Python для установки зависимостей и для сборки. Архитектура `.exe` совпадает с архитектурой Python, а `pin-curl-cffi` устанавливает закреплённую в проекте версию `curl_cffi` для поддержки `--impersonate`. Если эта возможность не нужна, убери `--include-extra pin-curl-cffi` из первой команды.

`bundle.pyinstaller` по умолчанию собирает один файл: `dist\yt-dlp.exe`. Проверь версию и список доступных целей имитации браузера:

```powershell
.\dist\yt-dlp.exe --version
.\dist\yt-dlp.exe --list-impersonate-targets
```

На компьютере, где запускается готовый `.exe`, Python не нужен. `ffmpeg` и `ffprobe` в сборку не входят: для склейки видео и аудио их нужно установить отдельно.

## 2. Забрать ветку из чужого форка в свой

Выполни команды в локальном клоне. Проверь через `git remote -v`, что `origin` указывает **на твой форк**. Замени `OTHER_USER` на владельца чужого форка, а `feature-branch` — на имя исходной ветки:

```powershell
git remote -v
git remote add donor https://github.com/OTHER_USER/yt-dlp.git
git fetch donor feature-branch
git switch -c imported-feature donor/feature-branch
git push -u origin imported-feature
```

Если `donor` уже настроен и указывает на нужный репозиторий, пропусти `git remote add`. После `push` в твоём форке появится ветка `imported-feature` с исходной историей коммитов; основная ветка не изменится. Чтобы включить изменения в неё, открой pull request **внутри своего форка**: из `imported-feature` в `master` (или в основную ветку твоего форка, если она называется иначе).

Если нужны только отдельные коммиты, после `git fetch donor feature-branch` вместо переноса всей ветки выполни:

```powershell
git fetch origin
git switch -c picked-feature origin/master
git cherry-pick SHA_COMMIT
git push -u origin picked-feature
```

Замени `SHA_COMMIT` на хеш нужного коммита, а `origin/master` — на основную ветку своего форка, если она называется иначе.
