# :robot: Agent Instructions Repository

A modular collection of reusable, composable instruction sets for AI coding
assistants and development agents. The repository separates universal
engineering principles, user communication preferences, domain-specific
workflows, and language-specific rules into isolated, context-scoped modules.

## Design Principles

- **Separation of concerns:** General engineering standards, personal
  communication preferences, workflow policies, and language-specific rules live
  in independent units rather than a single monolithic prompt.
- **Scoped activation:** Each instruction set targets specific file patterns or
  contexts so that agents load only relevant rules without polluting context
  windows.
- **Bilingual parity:** Instruction modules are maintained in synchronized
  English (`en-US`) and Russian (`ru-RU`) variants with identical structure and
  semantics.
- **Project-agnostic core:** Base guidelines avoid coupling to specific
  repositories, frameworks, or proprietary tools, allowing seamless reuse across
  different codebases alongside optional project-level overrides.

## Instruction Categories

- **Baseline Engineering Guidelines:** Core rules covering English technical
  artifacts, output completeness without placeholders, documentation-as-intent
  alignment, cohesive modularity, justified optimization, scoped edits, and Git
  safety.
- **User Preferences:** Dialogue style, directness, strict respect for user
  decisions, transparency of assumptions, and preferred communication language
  (`ru-RU` dialogue paired with `en-US` code and technical identifiers).
- **Documentation Maintenance:** Protocols for parallel `en-US` / `ru-RU`
  documentation, mirrored directory structures, atomic translation updates,
  separation of confirmed specs from drafts and open questions, and discrepancy
  resolution without regressing working code.
- **Licensing and Compliance:** Mandatory SPDX copyright and license headers,
  `REUSE.toml` precedence, separation of code and asset licenses, third-party
  dependency allowlists, and SBOM/attribution hygiene.
- **Language-Specific Guidelines (Rust):** Split into baseline idioms and
  type-driven architecture, strict safety and memory prohibitions (no `unsafe`,
  panic prevention, allocation discipline, codebase hygiene), and
  measurement-driven performance and memory optimization techniques.

## Usage

1. Select the instruction modules applicable to your environment and tech stack
   (typically baseline engineering rules, user preferences, and relevant domain
   or language rules).
2. Place them in the instruction directory recognized by your AI agent or editor
   configuration.
3. Layer project-specific instructions on top for repository-level domain
   terminology, module graphs, and active architectural decisions.

---

## Репозиторий инструкций для агентов

Модульная коллекция переиспользуемых, компонуемых наборов инструкций для
ИИ-ассистентов разработки и кодинговых агентов. Репозиторий разделяет общие
инженерные принципы, пользовательские предпочтения в общении, сквозные рабочие
регламенты и правила для конкретных языков программирования на изолированные,
контекстно-зависимые модули.

### Принципы организации

- **Разделение ответственности:** Базовые инженерные стандарты, личные
  предпочтения взаимодействия, регламенты процессов и языковые правила оформлены
  в виде независимых модулей, а не единого монолитного промпта.
- **Контекстная активация:** Каждый набор инструкций привязан к определённым
  шаблонам файлов или областям задач, чтобы агент загружал только релевантные
  правила без перегрузки контекстного окна.
- **Двуязычный паритет:** Модули инструкций поддерживаются в синхронизированных
  вариантах на английском (`en-US`) и русском (`ru-RU`) языках с идентичной
  структурой и семантикой.
- **Независимость от конкретного проекта:** Базовые инструкции не привязаны к
  отдельным репозиториям, фреймворкам или узким инструментам, что позволяет
  свободно переиспользовать их в любых кодовых базах, дополняя при необходимости
  проектными правилами.

### Категории инструкций

- **Базовые инженерные инструкции:** Основные правила оформления технических
  артефактов на английском языке, полноты вывода без заглушек, работы с
  документацией как с источником замысла, связной модульности, оправданной
  оптимизации, минимального объёма правок и безопасности работы с Git.
- **Пользовательские предпочтения:** Стиль диалога, прямота и конкретика,
  уважение к принятым решениям пользователя, прозрачность допущений и правила
  языкового разделения (ведение диалога на `ru-RU` при сохранении кода и
  технических идентификаторов на `en-US`).
- **Ведение документации:** Регламент параллельной поддержки документации на
  `en-US` и `ru-RU`, зеркальной структуры директорий, атомарного обновления
  переводов, разграничения утверждённых спецификаций, черновиков и открытых
  вопросов, а также разрешения расхождений без отката рабочего кода.
- **Лицензирование и комплаенс:** Обязательные SPDX-заголовки авторского права и
  лицензий, приоритет правил `REUSE.toml`, разделение лицензионных контуров для
  кода и медиа-ассетов, контроль сторонних зависимостей и актуальность
  атрибуции/SBOM.
- **Языковые инструкции (Rust):** Разделены на базовые идиомы и проектирование
  от типов, строгие запреты по безопасности и памяти (запрет `unsafe`,
  недопустимость паник в продакшн-коде, контроль аллокаций, чистота кодовой
  базы) и приёмы оправданной оптимизации производительности и расхода памяти.

### Использование

1. Выберите модули инструкций, соответствующие вашему окружению и
   технологическому стеку (как правило, базовые инженерные правила,
   пользовательские предпочтения и нужные доменные или языковые модули).
2. Разместите выбранные файлы в директории инструкций, используемой вашим
   ИИ-агентом или конфигурацией редактора.
3. При необходимости дополните набор проектными инструкциями, фиксирующими
   доменную терминологию, архитектуру модулей и актуальные проектные решения
   конкретного репозитория.
