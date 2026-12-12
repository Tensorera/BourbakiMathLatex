## 题面

**第 2 题**

第 4 节的约定除非另有说明均有效。

令$\mathfrak{g}$为维数为 1 的代数$\mathfrak{h}$与交换理想$\mathfrak{g}'$的半直积。令$x \in \mathfrak{h}, x \neq 0$，且$u$为$\operatorname{ad}_{\mathfrak{g}} x$在$\mathfrak{g}'$上的限制。

**(a)** g 为幂零的充要条件是 u 为幂零。

**(b)** 要使$\mathfrak{g}$的 Killing 形式为零，充要条件是$\operatorname{Tr}(u^2) = 0$。

**(c)** 由 (a) 和 (b) 推出，存在 Killing 形式为零的非幂零李代数。

**(d)** 由 (a) 推出，在满足$\mathcal{C}^{p-1}\mathfrak{g} \neq \{0\}$且$\mathcal{C}^p\mathfrak{g} = \{0\}$的幂零李代数中，可能有$\mathcal{C}_i\mathfrak{g} \neq \mathcal{C}^{p-i}\mathfrak{g}$。

## 解答

写 $\mathfrak g=Kx\ltimes W$，其中 $W=\mathfrak g'$ 交换。

**(a)** 对 $r\ge2$，有 $\mathcal C^r\mathfrak g=u^{r-1}W$，由 $[W,W]=0,\ [x,w]=u(w)$ 归纳即得。故幂零性恰为 $u$ 的幂零性。

**(b)** 相对 $Kx\oplus W$，$\operatorname{ad}(ax+w)$ 的块矩阵为
$$
\begin{pmatrix}0&0\\-u(w)& a u\end{pmatrix}.
$$
故 Killing 形式在 $(ax+w,bx+w')$ 上取值 $ab\operatorname{Tr}(u^2)$。

**(c)** 取 $W=K^3$，取 $u$ 为循环置换三基向量的矩阵。它可逆，但 $u^2$ 的对角全零，于是得到所求例子。

**(d)** 取 $W=Ky+Kz+Kw,\ u(y)=z,\ u(z)=u(w)=0$。此时 $p=3$，而 $\mathcal C^2\mathfrak g=Kz$ 与 $\mathcal C_1\mathfrak g=Kz+Kw$ 不同。

---
