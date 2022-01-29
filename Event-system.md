Event system

```mermaid
graph LR
    IntMgr{"InteractionManager(HTML)"} -->IntMgrEvts[clicks,mouse,buttons,radios]
    IntMgrEvts --> IntOrc
    IntOrc{"InteractionOrchestrator(Layout)"} --> IntOrcEvts[elemSelected,slectionCleared]
    IntOrcEvts --> Int{"Interactable(Widget)"}
    Int --> IntOrcEvts
    IntOrcEvts --> IntOrc
```


Widget Grid

```mermaid
stateDiagram-v2
    state PageFull {
        state Layout[1263px+] {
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

stateDiagram-v2
    state PageSmall {
        state Layout[1263px-] {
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