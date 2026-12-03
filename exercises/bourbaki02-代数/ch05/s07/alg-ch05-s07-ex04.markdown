## 题面

设 $\mathbf{K}$ 是一个域， $\mathbf{E} = \mathbf{K}(x)$ 是 $\mathbf{K}$ 的一个可分代数扩张，且 $f$ 是 $x$ 在 $\mathbf{K}[\mathbf{X}]$ 中的极小多项式.

a) 设 $\mathbf{F}$ 是 $\mathbf{K}$ 的一个扩张；在环 $\mathbf{F}[\mathbf{X}]$ 中，多项式 $f$ 分解为乘积 $f_{1}f_{2}\ldots f_{r}$ ，各因子是不可约、可分且两两互异的多项式。证明代数 $\mathbf{E} \otimes_{\mathbf{K}} \mathbf{F}$ 同构于域的乘积 $\mathbf{F}[\mathbf{X}] / (f_j)$ ( $1 \leqslant j \leqslant r$ ).

b) 假设 $\mathbf{F} = \mathbf{K}(y)$ 是 $\mathbf{K}$ 的可分代数扩张；设 $g$ 为 $y$ 在 $\mathbf{K}[\mathbf{X}]$ 中的极小多项式，并设 $g = g_1g_2\ldots g_s$ 为 $g$ 在E[X]中分解成不可约多项式的乘积。证明 r = s，并且如果 $m = \deg f$ , $n = \deg g$ , $m_j = \deg f_j$ , $n_j = \deg g_j$ ，则我们在必要时对 $g_j$ 作置换后，可假设 $m_j / n_j = m / n$ 对 $1 \leq j \leq r$ 成立.

## 解答

**(a)** 扩标给出 $E\otimes_K F\simeq F[X]/(f)$。$f$ 可分，故在任何扩域上分解时均无重因子，每个不可约因子也是可分的。中国剩余定理给出所述域的直积。

**(b)** 同理交换因子得到 $E\otimes_K F\simeq\prod_j E[X]/(g_j)$。两个直积的坐标由环的非零原始幂等元唯一确定，故 $r=s$，适当重排后每一对域为同一个 $K$-代数因子。其 $K$-维数从 $F$ 一侧为 $n m_j$，从 $E$ 一侧为 $m n_j$，故 $m_j/n_j=m/n$。

---
