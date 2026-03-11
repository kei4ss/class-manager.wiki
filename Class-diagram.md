```mermaid
classDiagram
    class classModel{
        +int id
        +String name
        +int durationTypeId
        +int weekDayId
        +String classRecording
    }

    class durationType{
        +int id
        +int timeInMinutes
    }

    class weekDay{
        +int id
        +String day
    }

    classModel <|-- durationType
    classModel <|-- weekDay

```