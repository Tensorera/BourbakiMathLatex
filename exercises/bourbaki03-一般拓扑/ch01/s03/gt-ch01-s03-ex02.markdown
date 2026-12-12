## 题面

设 A 与 B 是拓扑空间 X 的任意两个子集。

a) 证明 A 与 B 相对于 X 的内部之交含于 $B \cap A$ 相对于 A 的内部。给出一个这两个集合不同的例子。

b) 证明 A 与 B 相对于 X 的闭包之交包含 B ∩ A 相对于 A 的闭包。给出一个这两个集合不同的例子。

## 解答

**(a)** $\operatorname{int}_XA\cap\operatorname{int}_XB$ 是包含于 $A\cap B$ 的相对开集，故含于其相对内部。例 $A=B=\{0\}\subset\mathbb R$ 时左边空，右边为 $\{0\}$。

**(b)** $\overline{A\cap B}^{\,A}=A\cap\overline{A\cap B}^{\,X}\subset A\cap\overline B^{\,X}$。取 $A=\{0\}, B=(0,1)$，左边空而右边含 $0$。

---
