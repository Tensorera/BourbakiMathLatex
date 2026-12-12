## 题面

**第 25 题**

设 $k$ 为一个域，A 为有限型 $k$-代数，$\operatorname{Lis}(A)$ 为由光滑的 $\mathfrak{p} \in \operatorname{Spec}(A)$ 构成的集合（习题 23）。证明 $\operatorname{Lis}(A)$ 在 $\operatorname{Spec}(A)$ 中是开集。（使用习题 18、23 和 24。）

## 解答

令 $k_\infty=k^{p^{-\infty}}$、$A'=A\otimes_k k_\infty$。由习题 24，$\operatorname{Spec}A'\to\operatorname{Spec}A$ 是同胚。对 $\mathfrak p\in\operatorname{Spec}A$，其上方唯一的素理想记为 $\mathfrak p'$。$A_{\mathfrak p}\otimes_k k_\infty$ 已是局部环：它整于 $A_{\mathfrak p}$，所有极大理想都躺在其极大理想上，且上方唯一。因而它就是 $A'_{\mathfrak p'}$。

由习题 23，$\mathfrak p$ 光滑当且仅当这个局部环正则。$A'$ 在 $k_\infty$ 上有限型，由习题 18，$\operatorname{Reg}(A')$ 开。经同胚传回恰为 $\operatorname{Lis}(A)$。

---
