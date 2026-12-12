## 题面

设 X 是一个集；证明映射 $u \to \sup_{x \in X} u(x)$ (从 $\mathcal{B}(X; \mathbf{R})$ 到 R 中)是连续的。

## 解答

对非空 \(X\)，任意 \(u,v\in\mathcal B(X;\mathbf R)\) 都有
\[
 \sup_Xu\le\sup_Xv+\|u-v\|_\infty,\qquad
 \sup_Xv\le\sup_Xu+\|u-v\|_\infty.
\]
故所述映射为 \(1\)-Lipschitz，因而连续。若允许 \(X=\varnothing\)，须排除该情形或另约定空集的上确界，因为通常其上确界不属于 \(\mathbf R\)。

---
