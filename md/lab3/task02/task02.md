# Задание 02 Связанные изображения

В этом задании мы создали следующие изображения, связанные с проектированием системы. Эти изображения показывают высокоуровневый вид системы, моделирование бизнес-процессов и проектирование программного обеспечения.

## 1. Большая картинка

- **Описание**: На этом изображении показана общая архитектура системы и взаимосвязи между основными компонентами.

<details>
<summary>код puml</summary>

```
@startuml
package "Большое исследование" {
    rectangle "Изменения в экосистемах озер и рек" as Event1
    rectangle "Влияние человеческой деятельности" as Event2
    rectangle "Сезонные колебания уровня воды" as Event3
    rectangle "Природные катастрофы" as Event4

    Event1 --> Event2
    Event1 --> Event3
    Event2 --> Event4
}
@enduml
```
</details>

![替代文本](./out/lab3/project14-1965823945.wiki/puml/lab3/task02/Big%20Picture/Big%20Picture.png)

## 2. Моделирование процессов

- **Описание**: Эта диаграмма подробно описывает основные бизнес-процессы и их этапы в системе.

<details>
<summary>код puml</summary>

```
@startuml
package "Моделирование процесса" {
    rectangle "Мониторинг состояния водоемов" as Process1
    rectangle "Оценка качества воды" as Process2
    rectangle "Программы по охране окружающей среды" as Process3
    rectangle "Туризм и рекреация" as Process4

    Process1 --> Process2
    Process2 --> Process3
    Process3 --> Process4
}
@enduml
```
</details>

![替代文本](./out/lab3/project14-1965823945.wiki/puml/lab3/task02/Process%20Modeling/Process%20Modeling.png)

## 3. Разработка программного обеспечения

- **Описание**: На этой диаграмме показан архитектурный дизайн системы, включая разделение на микросервисы и поток данных.

<details>
<summary>код puml</summary>

```
@startuml
package "Проектирование" {
    rectangle "База данных" as DB
    rectangle "API" as API
    rectangle "Пользовательский интерфейс" as UI

    DB --> API : Хранение и извлечение данных
    API --> UI : Предоставление интерфейса данных
}
@enduml
```
</details>

![替代文本](./out/lab3/project14-1965823945.wiki/puml/lab3/task02/Software%20Design/Software%20Design.png)

