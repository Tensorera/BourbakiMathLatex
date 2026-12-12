## 题面

**第 3 题**

设基域 $k$ 的特征为零。

除非另有明确说明，李代数均假定为有限维的。

设 $\mathfrak{b}$ 是 $\mathfrak{g}$ 的一个 Borel 子代数，且 $l = \mathrm{rk}(\mathfrak{g})$。证明代数 $\mathfrak{b}$ 的最少生成元数是 $l$，当 $l \neq 1$ 时，且在 $l = 1$ 时为 2。

## 解答

写 $\mathfrak b=\mathfrak h\ltimes\mathfrak n_+$，有 $[\mathfrak b,\mathfrak b]=\mathfrak n_+$，故任何生成族在 $\mathfrak b/\mathfrak n_+$ 中要至少有 $\ell$ 个元。若 $\ell\ge2$，取 $\mathfrak h$ 基 $h_1,\ldots,h_\ell$，使 $h_1$ 的正根值非零且两两不同。令 $y$ 为各正根空间中一个非零向量之和。用
$$
h_1,\quad h_2+y,\quad h_3,\ldots,h_\ell
$$
生成。对 $\operatorname{ad}h_1$ 作在零消失的插值多项式，就从 $h_2+y$ 逐一取出各根向量；再取差得到 $h_2$，遂生成全部。$\ell=1$ 时 $\mathfrak b$ 为二维非阿贝尔代数，一个元素生成的李代数至多一维，两元基足够。$\ell=0$ 时全代数为零。

---
