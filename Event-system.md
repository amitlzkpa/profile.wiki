# Widget Grid

```mermaid
stateDiagram
    state PageFull {
        state Layout[1264px+] {
            A
            B
            C
            D
            note left of A
                1-3
            end note
            note left of B
                3-6
            end note
            note left of C
                6-9
            end note
            note left of D
                9-12
            end note
        }
    }
```

```mermaid
stateDiagram
    state PageSmall {
        state Layout[1264px-] {
            A
            B
            note left of A
                1-6
            end note
            note left of B
                6-12
            end note
        }
    }
```

# Event system

```mermaid
graph LR
    IntMgr{"InteractionManager(HTML)"} -->IntMgrEvts[clicks,mouse,buttons,radios]
    IntMgrEvts --> IntOrc
    IntOrc{"InteractionOrchestrator(Layout)"} --> IntOrcEvts[elemSelected,slectionCleared]
    IntOrcEvts --> Int{"Interactable(Widget)"}
    Int --> IntOrcEvts
    IntOrcEvts --> IntOrc
```

# Classes

Interactables

```mermaid
classDiagram
    Interactable <|-- V3D
    Interactable <|-- V2D
    Interactable <|-- PieChart

    class Interactable {
        - Map _localSettings
        - Map _globalSettings
        - Map _positionSettings
        - InteractionOrchestrator[] _intOrcs

        - init()
        - render()

        + initializeInteractable()

        + updateState()
    }

    class V3D{
        - WebGLRenderer scene
        + colourElements()
        + setSelectedElement()
    }

    class V2D{
        - Canvas canvas
        + colourElements()
        + setSelectedElement()
    }

    class PieChart{
        - SVGElement node
        + colourElements()
        + setSelectedElement()
    }
```

Widget  

```mermaid
classDiagram
    Widget

    class Widget {
        - EvtHistory[] eventHistory
        - Map _settings

        - init()
        - render()
    }
```

Event
```mermaid
classDiagram
    Event

    class Event {
        - DateTime timestamp
        - string uuid
        - string parent

        - Map data
    }
```