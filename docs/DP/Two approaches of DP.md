---
date: 2025-10-30
tags:
  - DP
  - tools
---

### Memoization

- Top-down approach
- Stores the results of function calls in a table.
- **Recursive** implementation
- Entries are filled when needed.
### Tabulation
- Bottom-up approach
- Stores the results of subproblems in a table
- **Iterative** implementation
- Entries are filled in a bottom-up manner from the smallest size to the final size.

![fibonacci tree](../images/DP/fibonacci-tree.png)

!!! abstract "Differences"
    Memoization(**Recursive**): *$F_{5}$* to *$F_{0}$* and *$F_{1}$*<br>
    Tabulation(**Iterative**): *$F_{0}$* and *$F_{1}$* to *$F_{5}$*

#### Example: [Rod Cutting Problem](../notes/codes/Rod%20Cutting%20Problem.md).

[Memoization vs Tabulation](https://www.geeksforgeeks.org/dsa/tabulation-vs-memoization/)
![contrast two approaches](../images/DP/contrast-two-approaches.png)
