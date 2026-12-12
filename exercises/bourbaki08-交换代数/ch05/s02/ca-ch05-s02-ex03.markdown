## 题面

**第 3 题**

设 A 是环，A' 是包含 A 且在 A 上整的环。证明：对 A 的每个理想 a，a 的根等于 A 与 aA' 的根之交。并证明后者是由满足下述条件的元素 $x \in A'$ 组成的集合：其整依赖方程的系数（首项系数除外）都属于 a（注意，若 y、z 是 A' 的满足这样一个整依赖方程的两个元素，则 y - z 也满足）。

## 解答

若 $\mathfrak p\supset\mathfrak a$ 为 $A$ 的素理想，由整扩张的上升定理取 $\mathfrak p'$ 位于其上。它包含 $\mathfrak a A'$。对所有这样的 $\mathfrak p$ 取交，得到 $A\cap\sqrt{\mathfrak aA'}\subset\sqrt{\mathfrak a}$；反向显然。

在 $A'$ 中，$\sqrt{\mathfrak aA'}$ 正是能满足
$x^n+a_1x^{n-1}+\cdots+a_n=0$（$a_i\in\mathfrak a$）的元素。这样的方程使 $x^n\in\mathfrak aA'$，证明一向。反之，若 $x^m=\sum_i a_i y_i$（$a_i\in\mathfrak a,y_i\in A'$），取由 $x,y_i$ 生成的有限 $A$-代数 $C$。乘以 $x^m$ 将有限 $A$-模 $C$ 送入 $\mathfrak a C$，由行列式技巧有首一方程，其各非首项系数在 $\mathfrak a$ 内。代回 $x^m$ 得 $x$ 的所需方程。因而题面此处的“后者”作为 $A'$ 中的集合应指 $\sqrt{\mathfrak aA'}$，在 $A$ 中再取交即得上式。这些元素对差闭合也随其为一个理想而得。

---
