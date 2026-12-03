## 题面

设 $\alpha_{i}$ ( $1 \leqslant i \leqslant n$ ) 为 $n$ 个互异元素（属于一个交换域 $\mathbf{K}$ ）， $\beta_{i}$ ( $1 \leqslant i \leqslant n$ ) 与 $\gamma_{i}$ ( $1 \leqslant i \leqslant n$ ) 为 $2n$ 个任意元素（属于 $\mathbf{K}$ ）。证明：存在且仅存在一个多项式 $f \in \mathbf{K}[\mathbf{X}]$ ，次数 $\leqslant 2n - 1$ ，使得 $f(\alpha_{i}) = \beta_{i}$ 且 $f'(\alpha_{i}) = \gamma_{i}$ （对 $1 \leqslant i \leqslant n$ ）（埃尔米特插值公式）（首先考虑 $2n - 1$ 个（在 $2n$ 个元素 $\beta_{i}, \gamma_{i}$ 中）为零的情形）。

## 解答

令

$$
L_i(X)=\prod_{j\ne i}\frac{X-\alpha_j}{\alpha_i-\alpha_j},
\qquad
H_i(X)=\bigl(1-2L_i'(\alpha_i)(X-\alpha_i)\bigr)L_i(X)^2,\qquad
J_i(X)=(X-\alpha_i)L_i(X)^2.
$$

在 $\alpha_j$（$j\ne i$），两个式子都被 $(X-\alpha_j)^2$ 整除，所以其值和导数值均为零。在 $\alpha_i$，因为 $L_i(\alpha_i)=1$，有 $H_i(\alpha_i)=1$、$H_i'(\alpha_i)=-2L_i'(\alpha_i)+2L_i'(\alpha_i)=0$，且 $J_i(\alpha_i)=0$、$J_i'(\alpha_i)=1$。这些计算在特征 $2$ 中也成立。于是

$$
f=\sum_i\bigl(\beta_iH_i+\gamma_iJ_i\bigr)
$$

次数至多 $2n-1$，并满足全部要求。

若有两个解，其差 $g$ 在每个 $\alpha_i$ 处值和导数都为零。先提出 $X-\alpha_i$，再由导数条件知商也在该点消失，于是 $(X-\alpha_i)^2$ 整除 $g$。这些因式两两互素，所以次数为 $2n$ 的积整除 $g$。由次数界得 $g=0$，故解唯一。

---
