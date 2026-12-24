# AuthService

- Работай из корня с `AuthService.slnx` и `src/`. SDK задан в `global.json`, общие свойства сборки в `Directory.Build.props`, версии NuGet в `Directory.Packages.props`, правила C# в `.editorconfig`.
- Бизнес-правила принадлежат Domain, оркестрация сценариев принадлежит Application. Infrastructure реализует порты к внешним системам. Web связывает HTTP, DI и middleware. При добавлении проекта проверь ссылки в решении и сборку Docker.
- Для PostgreSQL используй `AuthDbContext`, схему `auth` и ключ `ConnectionStrings:Database` (`ConnectionStrings__Database` в окружении). При изменении настроек проверяй соответствие кода, appsettings, Compose и инструкций запуска.
- Для прикладных операций явно определяй политику доступа и владельца ресурса. Идентификатор вызывающего бери из проверенного контекста. Сохраняй формат ответов используемых протоколов. Исключай секреты, пароли, хеши, токены, cookie и заголовки авторизации из логов, ошибок и фикстур.
- Проверь изменение командой `dotnet build AuthService.slnx`. Используй настроенный NuGet-источник для `Mazeland.*`. Если в решении есть тесты, запусти релевантные тесты через `dotnet test AuthService.slnx`. При изменении модели EF проверь миграции по навыку работы с PostgreSQL. Укажи результат и конкретные причины пропущенных проверок.

## Навыки

- Сквозной сценарий, домен или HTTP-контракт — [dotnet-feature-slice](.agents/skills/dotnet-feature-slice/SKILL.md).
- Схема, запросы, конкурентные записи или фоновая очистка — [dotnet-postgres](.agents/skills/dotnet-postgres/SKILL.md).
- Outbox, события, внешнее хранилище или кэш — [dotnet-reliable-integrations](.agents/skills/dotnet-reliable-integrations/SKILL.md).
- Покрытие и тестовый стенд — [dotnet-service-testing](.agents/skills/dotnet-service-testing/SKILL.md).

[Разбор источников, перенос и обновление набора](docs/dotnet-agent-toolkit.md).
