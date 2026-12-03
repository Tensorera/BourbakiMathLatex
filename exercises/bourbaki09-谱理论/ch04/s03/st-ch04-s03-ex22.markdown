## 题面

R 上与指数函数相伴的广义函数不是缓增的。

## 解答

取非零非负的 $\phi\in C_c^\infty(\mathbb R)$。令 $\phi_j(x)=e^{-j}\phi(x-j)$。对每个 $m,r\ge0$，由于支撑位于固定紧集的平移上，有
$$
\sup_x (1+|x|)^m|\phi_j^{(r)}(x)|
\le C_{m,r} e^{-j}(1+j)^m\longrightarrow0 .
$$
所以 $\phi_j\to0$ 于 Schwartz 空间。但作为分布，
$$
\langle e^x,\phi_j\rangle=\int_\mathbb R e^y\phi(y)\,dy>0
$$
与 $j$ 无关。故该分布不能连续延拓到 Schwartz 空间，并非缓增分布。

---
