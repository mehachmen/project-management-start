# Отчёт. Автоматизация, контроль и маршрут согласования

Репозиторий: https://github.com/mehachmen/project-management-start.git

Проект: https://b24-vgdu60.bitrix24.ru/workgroups/group/1/

Источник требований: https://b24-vgdu60.bitrix24.ru/workgroups/group/1/tasks/task/view/5/

Задача В: https://b24-vgdu60.bitrix24.ru/workgroups/group/1/tasks/task/view/17/

Задача Г: https://b24-vgdu60.bitrix24.ru/workgroups/group/1/tasks/task/view/19/

Бриф: https://b24-vgdu60.bitrix24.ru/doc/6jOebL2XxwN3IdIimLIp/edit

Настройка напоминания или ручной контроль: https://b24-vgdu60.bitrix24.ru/workgroups/group/1/tasks/task/view/19/

Замечание по P3: https://b24-vgdu60.bitrix24.ru/workgroups/group/1/tasks/task/view/19/

Контрольная точка: https://b24-vgdu60.bitrix24.ru/workgroups/group/1/tasks/task/view/19/

Передача на доработку: https://b24-vgdu60.bitrix24.ru/workgroups/group/1/tasks/task/view/19/

## Итог маршрута

- Передача на проверку: исполнитель передаёт материалы (бриф, В, P3) → ссылки и комментарий в Г (ручной шаг) → получатель проверяющий. Автоматическое правило не включалось.
- Возврат на доработку: замечание по P3 сохранено в чате задачи Г; исполнитель получил упоминание с просьбой сохранить ответ о доработке.
- Контрольная точка: сигнал — задача Г остаётся в работе без материала проверки; видит координатор, получает упоминание в Г и напоминание Г (получатель <роль>, <дата и время>, тип <значение поля «Тип напоминания»>, повторение нет).
- Решение человека: приёмка результата, оценка соответствия R3 и P3, изменение срока и состава работы остаются за человеком и роботу не передаются.
- Проверенный путь: `R3 → P3 → В → бриф → Г → замечание или решение`


## Скриншоты

- [Контекст задачи Г](screenshots/01-task-g-context.png)
- [Маршрут и роли](screenshots/02-route-roles.png)
- [Автоматизация или ограничение](screenshots/03-automation-section.png)
- [Передача на проверку](screenshots/04-transfer-rule.png)
- [Возврат с замечанием](screenshots/05-return-rule.png)
- [Контрольная точка](screenshots/06-control-point.png)
- [Замечание или сценарий](screenshots/07-comment-or-scenario.png)
- [Трассировка](screenshots/08-traceability.png)
