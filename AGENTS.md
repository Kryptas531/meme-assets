# AGENTS.md — meme-assets

Репозиторий публичных статических ассетов (изображения и `meta*.json`).

## Специфика репозитория

- Публичный репозиторий: **никаких приватных данных, ключей, кошельков или внутренних URL**.
- Не удаляй и не переименовывай существующие `.png` / `meta*.json`, на которые ссылается `cdn.jsdelivr.net`.

<!-- BEGIN canon:git-workflow (source: canon/git-workflow.md, do not edit here) -->
# Canonical Git Workflow (GitHub & GitLab)

> Единый стандарт работы с git-репозиториями на `jarvis-v2`, `asus` и `huawei`.

1. **Перед началом работы**
   - Выполни `git fetch --all --prune` и `git pull --rebase` на дефолтной ветке (`main` / `master`).
   - Никогда не начинай изменения на устаревшем (stale) дереве или при расхождении с `origin`.

2. **Ветвление и PR / MR**
   - Базовая точка — актуальная дефолтная ветка (`main`).
   - Небольшие безопасные правки допускается коммитить прямо в `main` после `pull --rebase`, затем сразу `git push`.
   - Крупные или рискованные изменения выносятся от свежего `main` в ветку `<type>/<short-name>-<KEY>` при наличии Jira-ключа (`feat/<short-name>-<KEY>`, `fix/<short-name>-<KEY>`, `chore/<short-name>-<KEY>`, например `feat/k2-odbc-query-DWH-1379`, `fix/register-labels-heatmap-DWH-1378`) или `<type>/<short-name>` без ключа (например `chore/agents-canon`).
   - Регулярно делай `git rebase main` в рабочей ветке. Для слияния открывай Pull Request (GitHub) или Merge Request (GitLab), используй squash-merge и удаляй ветку после merge.
   - Корпоративные GitLab-репозитории: любые изменения инструкций/кода идут строго через ветку и Merge Request, без прямого push в `main`.

3. **Коммиты, теги и защита веток**
   - Используй Conventional Commits (`feat:`, `fix:`, `docs:`, `chore:`, `refactor:`, `test:`) и маленькие атомарные коммиты.
   - **Никогда не делай `git push --force` в `main`**; включай branch protection на `main`.
   - Для фиксации состояния и релизов ставь теги `checkpoint-YYYY-MM-DD` или semver (`vX.Y.Z`) и пушь теги (`git push --tags`).

4. **Секреты и `.gitignore`**
   - Исключай секреты, `.env`, ключи, кэши и runtime-состояние через `.gitignore`.
   - Никогда не коммить секреты, токены или учётные данные. Перед каждым `git push` выполняй проверку `gitleaks` или grep-скан по diff/дереву.

5. **Документация и завершение сессии**
   - Поддерживай `README.md` в актуальном состоянии (что это за репозиторий, как запустить, текущий статус).
   - Единый канонический файл инструкций для агентов — `AGENTS.md` (до 24 KB для `agy`): его нативно читают Antigravity (`agy`), Codex, OpenClaw и Claude (через `CLAUDE.md`, содержащий только `@AGENTS.md`), поэтому отдельный файл инструкций для `agy` не нужен.

6. **Clean exit (GitHub & GitLab)**
   - Чистое рабочее дерево (`git status` clean, без незакоммиченных изменений и untracked-хвостов).
   - В репозитории не оставлены `tmp`, отладочные файлы или выгрузки данных (`*.csv`, `*.xlsx`, `*.parquet`, дампы).
   - Смерженные ветки удалены, временные `worktree` убраны (`git worktree prune`).
   - `.gitignore` актуален и закрывает секреты, кеши, runtime-артефакты и данные.
   - `README.md` и `STATE.md` (где используется, включая `stories/<KEY>/STATE.md`) обновлены под фактическое состояние.
   - Перед push выполнен secrets scan; все коммиты и теги запушены в `origin` (`git push` / MR открыт и актуален).

7. **Доставка на Windows-ноды (`asus` и `huawei`) для Desktop-проверки**
   - Рабочий SoT агентов — `jarvis-v2` (`/home/agent/repos/<repo>`): здесь выполняются правки, офлайн-тесты, коммиты, `secrets-scan.sh`, `push` и MR. Удалённый SoT — GitLab (`gitlab.lime-shop.ru`) / GitHub.
   - Доставка кода на `asus` и `huawei` делается **строго через Git** (`git fetch` → `git worktree add` / `git checkout <SHA>` / `git pull --ff-only`), **никогда** копированием отдельных файлов поверх Git-репозитория. В `C:\WORK\SCRATCH\` передаются только gitignored артефакты (сырые выгрузки / offline-снимки данных).
   - Авторизация без PAT и без окон GCM: на `asus` GitLab (`gitlab.lime-shop.ru`) работает неинтерактивно по SSH через `url."git@gitlab.lime-shop.ru:".insteadOf "https://gitlab.lime-shop.ru/"`; на `huawei` ветки забираются напрямую с `jarvis-v2` по SSH (`git fetch ssh://jarvis/home/agent/repos/<repo> <branch>`).
<!-- END -->
