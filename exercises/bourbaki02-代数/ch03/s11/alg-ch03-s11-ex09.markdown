## 题面

方阵 $X$ （$n$ 阶，在 $A$ 上）的伴随矩阵是矩阵 $\tilde{X} = (\det(X^{it}))$ （由 $X$ 的 $n - 1$ 阶子式组成）。证明若 $X$ 可逆，则 $\det(\tilde{X}) = (\det X)^{n-1}$ ，且每个子式 $\det(\tilde{X}_{H,K})$ （$\tilde{X}$ 的 $p$ 阶子式）由公式给出

$$
\det (\tilde {X} _ {\mathrm{H}, \mathrm{K}}) = (\det X) ^ {p - 1} (X _ {\mathrm{H} ^ {\prime}, \mathrm{K} ^ {\prime}})\tag{1}
$$

其中 H' 和 K' 分别是 H 和 K 在 $[1, n]$ 中的补集（“雅可比恒等式”；利用第 11 号的关系式 (80)）。

## 解答

这里 $\tilde X$ 是未乘符号且未转置的余子式矩阵。若 $D=\operatorname{diag}((-1)^i)$，则 $\tilde X=D(\operatorname{adj}X)^tD$，所以
$$
\det(\tilde X_{H,K})=(-1)^{\sum H+\sum K}(\det X)^p\det((X^{-1})_{K,H}).
$$
先取通用不定元矩阵，在分式域把 $H,K$ 各自移到前端。重排矩阵的右下块是 $X_{H',K'}$；其逆矩阵的左上块是这个右下块的 Schur 补的逆。因此逆矩阵的该子式等于 $\det(X_{H',K'})$ 除以重排矩阵的行列式。重排符号为 $(-1)^{\sum H+\sum K}$。代回上式，两个符号相消，得到
$$
\det(\tilde X_{H,K})=(\det X)^{p-1}\det(X_{H',K'}).
$$
清分母后的多项式恒等式可特化，故任意可逆原阵均适用。右端最后一因子是补子式的行列式。取 $p=n$ 并以空行列式为 $1$，给出所要求的整个行列式。

---
