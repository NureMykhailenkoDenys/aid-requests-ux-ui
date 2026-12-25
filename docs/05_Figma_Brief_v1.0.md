# Volunteer Warehouse Requests: approved low-fidelity design brief v1.0

## Purpose and scope
Internal desktop web tool for one volunteer warehouse. Include US-01 to US-08 only: create, view, assign, categorize, ask the AI advisor, track status, comment, view urgent active requests. There is one role, volunteer. "Responsible" is a relationship between a volunteer and one request, not a role. Sample users: Волонтер А, Волонтер Б, Волонтер В. All product text is in Ukrainian.

## Design and output
Editable native Figma layers on one page, 1440 px wide, grayscale, low-fidelity, local reusable components, Auto Layout. Frame names start with the Screen ID. Reviewer notes stay outside product frames in REF-01. No page icons, decorative squares, row-selection controls or bulk actions.

## S-01 Authentication boundary [BR-01; D-02]
A neutral block that states the entry mechanism is not defined yet. No fields or login buttons. The demo starts from S-02 as Волонтер А.

## S-02 Requests list [US-02; US-08; D-01]
Header "Запити на допомогу", action "Створити запит", tabs "Усі" and "Термінові". Columns: ID, Назва, Статус, Категорія, Терміновість, Відповідальний. A row opens details. States: S-02-A all, S-02-B urgent, S-02-C empty.

Urgent = urgency is Висока AND status is not DELIVERED AND status is not REJECTED. PACKED stays included. Low, medium and undefined urgency are excluded.

Sample rows:

| ID | Title | Status | Category | Urgency | Responsible | Urgent |
|---|---|---|---|---|---|---|
| REQ-001 | Продуктові набори для гуртожитку | NEW | Їжа | Висока | Волонтер А | yes |
| REQ-002 | Ліки для сільської амбулаторії | APPROVED | Медикаменти | Висока | Волонтер Б | yes |
| REQ-003 | Зимовий одяг для дітей | PACKED | Одяг | Висока | Волонтер А | yes |
| REQ-004 | Дитяче харчування | DELIVERED | Їжа | Висока | Волонтер Б | no |
| REQ-005 | Ноутбуки для навчального класу | NEW | Техніка | Середня | none | no |
| REQ-006 | Генератор для пункту обігріву | NEW | undefined | undefined | none | no |
| REQ-007 | Бинти та антисептики | REJECTED | Медикаменти | Висока | Волонтер В | no |
| REQ-008 | Ковдри та спальники | APPROVED | Одяг | Низька | Волонтер В | no |

## M-01 Create request overlay [US-01; D-01; D-12; D-15]
Inputs: Назва (required, 3–120), Опис (optional, up to 2000), Позиції (at least one row: name, integer quantity above 0, unit шт / уп / кг / л / компл). Actions: "Додати позицію", "Створити", "Скасувати". Hint under description: do not enter recipients' personal data. Show default, filled, missing-title and invalid-quantity examples. Status, category, urgency, responsible, author and ID are not inputs.

## S-03 Request details [US-02 to US-07]
Show ID, title, description, items, status, category, urgency, responsible, author, created time, comments. Action "До списку запитів".

- Responsible: select plus "Призначити". Options: the three volunteers and "Не призначено", which removes the assignment [AC-03.3]. Any volunteer, until the request is finished [BR-07].
- Category and urgency: two selects plus "Зберегти". Undefined value is shown as "Не визначено" and is not an option [BR-05; BR-06; D-03].
- AI advisor: "Отримати пораду". The result shows category, urgency and a short explanation with "Прийняти" and "Відхилити". The advice never changes the request by itself. Show the unavailable state; manual selects stay enabled [BR-11; AC-05.6].
- Status: allowed next statuses plus "Змінити статус". Enabled only for the current responsible volunteer. NEW to APPROVED or REJECTED; APPROVED to PACKED or REJECTED; PACKED to DELIVERED [BR-08.1; BR-09].
- DELIVERED and REJECTED are final: status, responsible, category, urgency and the advisor are disabled; viewing and comments stay available [BR-08.2].
- Disabled controls stay visible with a reason next to them [D-05].
- Comments: input, "Додати коментар", saved entries with author and time. Show ready, empty-text error, saved and save-failure examples [AC-07.1 to AC-07.5].

## REF-01 outside product frames
Four contexts: no responsible; volunteer who is not responsible; responsible volunteer; finished request. Full 5 by 5 status matrix. Urgent predicate with examples. These are annotations, not product controls.

## Navigation intent [D-06; D-07; D-08]
Tabs switch list states. A row opens S-03. Create opens M-01. Cancel closes it. Successful create shows prepared REQ-009. Return goes to the previous list state. All detail actions stay on S-03. Results are prepared examples, not real persistence.

## Exclusions
Editing title, description or items after creation; deletion; attachments; stock levels; dashboards; search; sorting; pagination; notifications; user administration; change history; recipient data; extra roles, statuses or transitions; login form; bulk actions; branding.

## Acceptance checklist
Exactly five statuses, five allowed transitions, four categories, three urgency levels. Urgent list contains REQ-001, REQ-002, REQ-003 only. A static wireframe does not prove authentication, server permissions, saved data, response time, HTTPS or backup.

## Addendum after review D (Wireframes_v2.3)

The approved rules did not change. Four compact state examples were added:

- M-01-E: title longer than 120 and description longer than 2000 characters, error under each field [AC-01.2].
- M-01-F: no item filled in, error under the item row, request is not created [AC-01.3].
- S-03 REQ-001: comment longer than 1000 characters. The limit is shown in the field label in every S-03 state [AC-07.1].
- S-03 REQ-006: "Не призначено" selected, "Призначити" active. After applying, the status block is disabled again [AC-03.3, BR-08.2].
