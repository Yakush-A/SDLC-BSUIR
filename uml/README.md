# UML-модели Sheet Export

Модели динамического и статического поведения модуля **Sheet Export** проекта Live D&D List. Диаграммы построены по документации предыдущих лабораторных работ: SRS v0.2 (`../srs/srs.md`) и SDD (`../sdd/sdd.md`).

## Документы

| Файл | Назначение |
|------|------------|
| [`use-cases.md`](use-cases.md) | Актёры, перечень прецедентов и описания UC-01 … UC-10: пояснение, предусловия, потоки, постусловия |
| [`glossary.md`](glossary.md) | Глоссарий проекта в виде таблицы |
| [`supplementary-spec.md`](supplementary-spec.md) | Дополнительные спецификации `SS-001 … SS-083`, действующие на все прецеденты |
| [`diagrams/`](diagrams/) | Исходники PlantUML и PNG динамических диаграмм |
| [`static/`](static/) | Исходники PlantUML и PNG статических диаграмм |

## Состав диаграмм

| Файл | Тип диаграммы | Что показывает | Связанные требования |
|------|---------------|----------------|----------------------|
| [`diagrams/uc-01-use-case.puml`](diagrams/uc-01-use-case.puml) | Вариантов использования | Актёры и прецеденты UC-01 … UC-10, связи `include` и `extend` | REQ-INT-004, REQ-INT-009, REQ-INT-011, REQ-FUNC-001 … 008, 021, REQ-SEC-001, REQ-REL-001, 003 |
| [`diagrams/ad-01-export-pdf.puml`](diagrams/ad-01-export-pdf.puml) | Активности | Поток экспорта листа: выбор файла, сохранение правок, запрос, проверки backend, вызов Renderer, запись PDF и обработка ошибок | REQ-FUNC-001 … 008, 021; REQ-REL-003; REQ-INT-004, 011 |
| [`diagrams/sm-01-export-button.puml`](diagrams/sm-01-export-button.puml) | Состояний | Жизненный цикл кнопки «Export to PDF»: `Disabled`, `Idle`, `ChoosingLocation`, `Busy`, `Failed` | REQ-INT-007; REQ-FUNC-006, 007, 021 |
| [`diagrams/sm-02-render-job.puml`](diagrams/sm-02-render-job.puml) | Состояний | Жизненный цикл задания в Typst Renderer: проверка, ожидание слота, подготовка, компиляция, финализация, ошибки | REQ-INT-011; REQ-SEC-006; REQ-REL-003 |
| [`diagrams/sd-01-export-pdf.puml`](diagrams/sd-01-export-pdf.puml) | Последовательности | Успешный сценарий экспорта: frontend → backend → Typst Renderer → файловая система | REQ-INT-004, 011; REQ-FUNC-003 … 008 |
| [`diagrams/sd-02-handle-errors.puml`](diagrams/sd-02-handle-errors.puml) | Последовательности | Обработка ошибок: 401/404, 4xx Renderer, 503, 504, 500 и отмена записи | REQ-SEC-001; REQ-REL-003; REQ-INT-011 |

Исходники `.puml` — основной источник диаграмм; PNG в том же каталоге получены из них и предназначены для вставки в SDD и отчёт.

## Состав статических диаграмм

| Файл | Тип диаграммы | Что показывает | Связанные требования |
|------|---------------|----------------|----------------------|
| [`static/cd-01-backend-classes.puml`](static/cd-01-backend-classes.puml) | Классов | Frontend и backend: контроллер, фасад, SPI, модель и адаптеры | REQ-FUNC-001 … 013, REQ-REUSE-001 … 004, REQ-INT-004, 009 |
| [`static/cd-02-renderer-classes.puml`](static/cd-02-renderer-classes.puml) | Классов | Внутренние классы Typst Renderer на Java/Spring | REQ-INT-011, REQ-SEC-006, REQ-REL-003 |
| [`static/cmp-01-components.puml`](static/cmp-01-components.puml) | Компонентов | Frontend, backend, Renderer, PostgreSQL и внешний хост портрета | REQ-INT-001 … 004, 010, 011; REQ-REUSE-001 |
| [`static/dep-01-deployment.puml`](static/dep-01-deployment.puml) | Развёртывания | Браузер, Docker host, контейнеры, `render-net` и артефакты | REQ-INT-001, 002, 011; REQ-PORT-001; REQ-SEC-006 |

## Оформление

Диаграммы оформлены в монохромном стиле, близком к примерам из задания на лабораторную работу №5:

- белый фон, чёрные линии и текст, без теней и цветовых заливок;
- стандартная нотация UML 2.x (`skinparam style strictuml`);
- шрифт DejaVu Sans;
- у актёров, прецедентов, состояний, дорожек и участников белая заливка и чёрная рамка;
- «человечками» показаны только люди (Игрок, Разработчик, Оператор), а внешние системы (Typst Renderer, хост портрета) — прямоугольниками со стереотипом `<<system>>`;
- связи на диаграммах вариантов использования, активности и последовательности ортогональные (`skinparam linetype ortho`); на диаграммах состояний переходы кривые, как в примере задания, а названия состояний даны на английском с русским пояснением в скобках.

Общий стиль задаётся блоком `skinparam` в начале каждого `.puml`, поэтому диаграммы можно перерисовать без изменения содержания.

## Перерисовка PNG

Требуется Java 17+ и [PlantUML](https://plantuml.com/):

```bash
cd uml/diagrams
java -DPLANTUML_LIMIT_SIZE=16384 -jar plantuml.jar -tpng -scale 2 *.puml
cd ../static
java -DPLANTUML_LIMIT_SIZE=16384 -jar plantuml.jar -tpng -scale 2 *.puml
```

PNG создаются рядом с исходниками. Имя файла PNG определяется строкой `@startuml <name>`, поэтому оно совпадает с именем `.puml`.

## Связь с документацией

- Требования и критерии приёмки — в `../srs/srs.md`.
- Компоненты, интерфейсы и алгоритмы — в `../sdd/sdd.md`.
- Архитектурные решения — в `../sdd/ADR-*.md`; решение о генерации PDF — `../sdd/ADR-0001-typst-renderer.md`, решение о моделировании UML — `../sdd/ADR-0007-uml-dynamic-modeling.md`, решение о статической структуре — `../sdd/ADR-0008-static-structure-modeling.md`.
