## 题面

设 $\Delta$ 为方阵 $X$ （$n$ 阶）的行列式， $\Delta_p$ 为方阵 $\bigwedge^p X$ （其阶为 $\binom{n}{p}$）的行列式。证明

$$
\Delta_ {p} \Delta_ {n - p} = \Delta_ {(p)} ^ {(n)}
$$

（利用第 6 号中的公式 (21) 和 (22)）。

## 解答

等式右边是 $\Delta^{\binom np}$。事实上，楔乘给出两个自由模 $\bigwedge^p A^n$ 与 $\bigwedge^{n-p}A^n$ 间取值于 $\bigwedge^n A^n\simeq A$ 的完美配对。以楔基为坐标，其矩阵 $J$ 是仅含 $\pm1$ 的带符号置换矩阵。相容性给出
$$
(\bigwedge^p X)^{t}J(\bigwedge^{n-p}X)=\Delta J,
$$
因为 $\bigwedge^n X$ 恰为乘以 $\Delta$。在秩 $\binom np$ 的坐标中取行列式，并消去单位 $\det J$，即得所述等式。

---
