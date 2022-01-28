Event system

```mermaid
graph TD;
    M[Mouse]-->|ClickDn| S[Scene];
    M[Mouse]-->|ClickUp| S[Scene];
    M[Mouse]-->|DblClickDn| S[Scene];
    M[Mouse]-->|...| S[Scene];
```

```mermaid
graph TD;
    K[Keyboard]-->|KeyDn_A| S[Scene];
    K[Keyboard]-->|KeyDn_B| S[Scene];
    K[Keyboard]-->|KeyDn_C| S[Scene];
    K[Keyboard]-->|...| S[Scene];
```
