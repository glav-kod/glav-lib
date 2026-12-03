# Трекер задач: GitHub

Задачи и спецификации этого репозитория живут как GitHub issues в нём же.
Все операции выполняются через `gh` CLI. Репозиторий `gh` определяет сам по `git remote`,
если команда запущена внутри клона.

Язык issue — русский: заголовок, описание и комментарии пишутся по-русски,
как и сообщения коммитов и pull request'ов (`.claude/rules/language-russian.md`).
Технические идентификаторы — имена файлов, классов, методов, команд, таблиц —
остаются на английском в бэктиках.

## Соглашения

- **Создать issue:** `gh issue create --title "..." --body "..."`. Для многострочного тела используй heredoc.
- **Прочитать issue:** `gh issue view <number> --comments`; метки при необходимости запрашивай отдельно.
- **Список issue:** `gh issue list --state open --json number,title,body,labels,comments --jq '[.[] | {number, title, body, labels: [.labels[].name], comments: [.comments[].body]}]'` с нужными фильтрами `--label` и `--state`.
- **Комментарий:** `gh issue comment <number> --body "..."`
- **Метки:** `gh issue edit <number> --add-label "..."` / `--remove-label "..."`
- **Закрыть:** `gh issue close <number> --comment "..."`

## Pull request'ы

**PR как источник запросов: нет.** _(Поставь `да`, если внешние PR должны попадать в очередь триажа; этот флаг читает `/triage`.)_

Операции с pull request'ами идут через тот же `gh`: создание — `gh pr create --base <ветка>
--title "..." --body-file -`, правка заголовка, описания и базовой ветки — `gh pr edit`,
просмотр — `gh pr view <номер> --comments`, комментарий — `gh pr comment`. Требования
к заголовку, описанию и выбору базовой ветки — в `.claude/rules/git-workflow.md`.

Когда флаг стоит в `да`, pull request'ы проходят через те же метки и состояния, что и issue:

- **Прочитать:** `gh pr view <number> --comments`, diff — `gh pr diff <number>`.
- **Отобрать внешние для триажа:** `gh pr list --state open --json number,title,body,labels,author,authorAssociation,comments`, оставив `authorAssociation` со значением `CONTRIBUTOR`, `FIRST_TIME_CONTRIBUTOR` или `NONE` (отбросив `OWNER`, `MEMBER`, `COLLABORATOR`).
- **Комментарий, метки, закрытие:** `gh pr comment`, `gh pr edit --add-label` / `--remove-label`, `gh pr close`.

Ещё одна особенность GitHub: номера issue и PR лежат в общем пространстве, поэтому голый `#42`
может оказаться и тем и другим — сначала пробуй `gh pr view 42`, потом `gh issue view 42`.

## Когда скилл говорит «опубликовать в трекер задач»

Создай GitHub issue.

## Когда скилл говорит «взять нужную задачу»

Выполни `gh issue view <number> --comments`.

## Операции wayfinder

Используются скиллом `/wayfinder`. **Карта** — одна issue, **задачи** — её дочерние issue.

- **Карта:** issue с меткой `wayfinder:map`, в теле которой лежат разделы «Заметки», «Принятые решения» и «Туман». Создаётся как `gh issue create --label wayfinder:map`.
- **Дочерняя задача:** issue, привязанная к карте как GitHub sub-issue (`gh api` по эндпойнту sub-issues). Где sub-issues не включены — добавь задачу в список задач в теле карты, а в начало тела дочерней issue поставь `Part of #<map>`. Метки: `wayfinder:<type>` (`research`/`prototype`/`grilling`/`task`). После того как задачу взяли в работу, она назначается на ведущего разработчика.
- **Блокировки:** нативные зависимости issue в GitHub — канонический способ, видимый в интерфейсе. Ребро добавляется командой `gh api --method POST repos/<owner>/<repo>/issues/<child>/dependencies/blocked_by -F issue_id=<blocker-db-id>`, где `<blocker-db-id>` — числовой **database id** блокирующей issue (`gh api repos/<owner>/<repo>/issues/<n> --jq .id`, а не `#number` и не `node_id`). GitHub отдаёт `issue_dependencies_summary.blocked_by` — количество открытых блокировок, это и есть живой признак. Где зависимости недоступны, откатывайся на строку `Blocked by: #<n>, #<n>` в начале тела задачи. Задача разблокирована, когда все блокирующие issue закрыты.
- **Запрос фронтира:** возьми открытые дочерние issue карты (`gh issue list --state open`, ограниченный sub-issues или списком задач карты), отбрось те, у которых есть открытая блокировка (`issue_dependencies_summary.blocked_by > 0` либо открытая issue в строке `Blocked by`) или назначенный исполнитель; побеждает первая в порядке карты.
- **Взять в работу:** `gh issue edit <n> --add-assignee @me` — первая запись за сессию.
- **Закрыть вопрос:** `gh issue comment <n> --body "<ответ>"`, затем `gh issue close <n>`, затем допиши указатель на контекст (gist со ссылкой) в раздел «Принятые решения» карты.

## Метки, которых пока нет

Канонического набора меток триажа (`docs/agents/triage-labels.md`) и меток
`wayfinder:*` в репозитории может не оказаться: метка заводится не заранее, а вместе
с первой задачей, которой она понадобилась. Скилл, которому метка нужна, создаёт её
сам: `gh label create <имя> --description "..."`. Отсутствие метки — не повод
пропускать шаг и не повод спрашивать разрешения.
