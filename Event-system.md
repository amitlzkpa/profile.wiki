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
