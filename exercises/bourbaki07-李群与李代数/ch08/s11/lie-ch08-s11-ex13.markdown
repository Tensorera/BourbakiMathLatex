## 题面

**第 13 题**

设基域 $k$ 的特征为零。

除非另有明确说明，李代数均假定为有限维的。

假设 $\mathfrak{g}$ 是半单的。

**a)** 令 $(x, h, y)$ 为 g 中的主 $sl_{2}$ 三元组，并令 b 为包含 x 的 Borel 子代数（习题7）。证明 b 含于 Im ad x。

**b)** 假设 k 代数闭。证明对 g 中任意元素 z，存在 $x, t \in g$，其中 x 为主幂零元，使得 $z = [x, t]$（对包含 z 的一个 Borel 子代数应用 a)）。

## 解答

**(a)** $h$ 为主中间元，令 $\mathfrak g_i$ 为其伴随权空间，则 $\bigoplus_{i\ge0}\mathfrak g_i$ 是含 $x$ 的 Borel，故按第 7 题就是 $\mathfrak b$。由第 11 题，伴随 $\mathfrak{sl}_2$-模分解为最高权为正偶数的简单模，各最高权为 $2(k_i-1)\ge2$。在每个这样的简单模中，升算子 $x$ 的像包含除最低权之外的各权空间，特别包括所有非负权空间。所以 $\mathfrak b\subseteq\operatorname{Im}\operatorname{ad}x$。

**(b)** 在代数闭域上，线性子代数 $kz$ 可解，故包含在某个 Borel 内（§10 定理 3）。在该 Borel 内取主幂零元 $x$（各简单根向量非零之和），再扩成主三元组。由（a），$z\in\operatorname{Im}\operatorname{ad}x$，即存在 $t$ 使 $z=[x,t]$。

---
