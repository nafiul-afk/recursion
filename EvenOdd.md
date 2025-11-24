# Recursion Flow for EvenOdd.py

```python
def printEven(n):
    # Base case: stop when n is less than 1
    if n < 1:
        return

    # Recursive call: Go deeper first (Winding phase)
    # This pauses the current function until the called function returns
    printEven(n - 1)
    
    # Action: Execute this after the recursive call returns (Unwinding phase)
    if n % 2 == 0:
        print(n, end=" ")


# Test with 10 to see the output (2 4 6 8 10)
printEven(10)
```
```mermaid
graph TD
    A[printEven 4] -->|Calls| B[printEven 3]
    B -->|Calls| C[printEven 2]
    C -->|Calls| D[printEven 1]
    D -->|Calls| E[printEven 0]
    E -->|n < 1| F[RETURN]
    
    style E fill:#ffcccc
    style F fill:#ff9999
```

## 2. The Execution Flow (Coming Back Up)
This sequence diagram shows how the functions return and execute the print statement *after* the recursive calls return.

```mermaid
sequenceDiagram
    participant Main
    participant P4 as printEven(4)
    participant P3 as printEven(3)
    participant P2 as printEven(2)
    participant P1 as printEven(1)
    participant P0 as printEven(0)

    Main->>P4: Call (n=4)
    P4->>P3: Call (n=3)
    P3->>P2: Call (n=2)
    P2->>P1: Call (n=1)
    P1->>P0: Call (n=0)
    Note right of P0: Base Case Reached<br/>(n < 1) -> Return
    P0-->>P1: Return
    
    Note right of P1: Resume n=1<br/>1 is Odd -> Do nothing
    P1-->>P2: Return
    
    Note right of P2: Resume n=2<br/>2 is Even -> Print 2
    P2-->>P3: Return
    
    Note right of P3: Resume n=3<br/>3 is Odd -> Do nothing
    P3-->>P4: Return
    
    Note right of P4: Resume n=4<br/>4 is Even -> Print 4
    P4-->>Main: Return
```

