## 题面

在以下习题中，所考虑的代数除特别声明外均以 C 为基域。

设 U 为 C 中的非空开集。证明 $\mathcal{O}(\mathrm{U})$ 上不存在使 $\mathcal{O}(\mathrm{U})$ 成为 Banach 代数的范数。（利用 I，第 29 页的定理 1，证明 $\mathcal{O}(\mathrm{U})$ 中的函数都将有界。）

## 解答

若有这种 Banach 代数范数，每个 $z\in U$ 的非零乘法泛函 $\operatorname{ev}_z$ 自动有界，且 $|f(z)|\le\rho(f)\le\|f\|$。于是所有 $f\in\mathcal O(U)$ 都在 $U$ 有界。这不可能：若 $U$ 无界，恒等函数已无界；若 $U$ 有界，取 $a\in\partial U$，则 $f(z)=1/(z-a)$ 在 $U$ 全纯且沿 $z\to a$ 的点无界。

---
