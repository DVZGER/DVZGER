[English](README.en.md)

<picture>
  <source media="(max-width: 600px)" srcset="assets/profile-m-ru.png">
  <img src="assets/profile-ru.png" alt="Даниил Агафонов · Full-stack разработчик · DRAGAI">
</picture>

Разрабатываю веб-сервисы и внедряю ИИ в рабочие процессы. Сначала разбираю, кто принимает решение и какие данные для этого нужны. Затем проектирую API, интерфейс и проверки. Веду продукт от первого прототипа до запуска и поддержки.

## [CoachFlow ↗](https://github.com/DVZGER/coachflow-showcase/blob/main/README.md)

**Платформа для тренеров и клиентов в Telegram.** Мой личный проект. Я единственный разработчик.

В **Telegram Mini App (TMA)** тренер составляет программы, ведёт расписание и следит за прогрессом клиентов. Клиент подтверждает занятие в чате с ботом, а на тренировке открывает мини-приложение и записывает вес и повторения.

| Задача | Как я её решил |
| --- | --- |
| [Клиент дважды подтвердил запись](https://github.com/DVZGER/coachflow-showcase/blob/main/README.md#запись-на-занятие) | Списание зависит от изменения статуса участия. Повторный ответ сохраняет остаток. |
| [Клиент поднял меньше, чем планировал](https://github.com/DVZGER/coachflow-showcase/blob/main/README.md#аналитика) | Силовой профиль учитывает фактический результат, даже если он ниже планового. |
| [Нужно подготовить сводку](https://github.com/DVZGER/coachflow-showcase/blob/main/README.md#ии-и-интеграции) | Сервис сравнивает рабочие веса и замеры. Языковая модель пишет комментарий по готовым числам. |

`TypeScript` `Next.js` `React` `PostgreSQL` `Telegram Mini App` `Telegram Bot API` `RAG`

[**Разбор CoachFlow →**](https://github.com/DVZGER/coachflow-showcase/blob/main/README.md) &nbsp; · &nbsp; [BPMN и UML](https://github.com/DVZGER/coachflow-showcase/blob/main/README.md#bpmn-и-uml) &nbsp; · &nbsp; [Качество кода](https://github.com/DVZGER/coachflow-showcase/blob/main/README.md#качество-кода)

## Инженерная практика

[**Python и FastAPI**](practice.md#fastapi) — как показать ход распознавания документа, пока сервер обрабатывает файл.

[**XML и XSD**](practice.md#xml) — почему корректный акт на 500 000,01 может не пройти проверку по договору.
