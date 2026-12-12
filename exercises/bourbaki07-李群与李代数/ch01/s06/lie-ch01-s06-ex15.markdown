## 题面

**第 15 题** ¶

第 6 节的约定除非另有说明均有效。

(a) 设 X、Y 为 $\mathfrak{gl}(n, \mathrm{K})$ 的两个矩阵。证明若 $[X, Y] = X$，则 X 幂零。（对每个多项式 $f \in K[T]$，注意

$$
[ f (X), Y ] = X f ^ {\prime} (X).)
$$

**(b)** 设 $\mathfrak{g}$ 为李代数，$h$、$x$ 为 $\mathfrak{g}$ 的两个元素，满足 $[h, x] = x$，且存在 $z \in \mathfrak{g}$ 使 $[x, z] = h$。证明存在 $y \in \mathfrak{g}$，使 $[x, y] = h$ 且 $[h, y] = -y$。（首先注意 $[z, h] + z$ 属于 $\mathfrak{n}$，即 $x$ 在 $\mathfrak{g}$ 中的中心化子。然后证明 $\mathfrak{n}$ 在 ad $h$ 下稳定，且 $\mathfrak{n}$ 上的 I - ad $h$ 的限制是双射；为此，注意到 ad $x$ 幂零（利用 $(a)$），并证明：若 $\mathfrak{g}_{\mathfrak{l}}$ 是 $\mathfrak{g}$ 在 $(\mathrm{ad}x)^{\mathfrak{l}}$ 下的像，则 I - ad $h$ 在取商后给出 $(\mathfrak{n} \cap \mathfrak{g}_{\mathfrak{l}-1}) / (\mathfrak{n} \cap \mathfrak{g}_{\mathfrak{l}})$ 的一个双射；为此利用关系式 $[\mathrm{ad}z, (\mathrm{ad}x)^{\mathfrak{k}}] = -k(\mathrm{ad}x)^{\mathfrak{k}-1}(\mathrm{ad}h + \frac{k-1}{2}I).)$）

**(c)** 设 $\mathfrak{g}$ 为 $\mathfrak{gl}(n, \mathbf{K})$ 的子代数；假设对每个幂零矩阵 $X \in \mathfrak{g}$，都存在另外两个矩阵 $H, Y$（均在 $\mathfrak{g}$ 中），使得 $[H, X] = X$、$[H, Y] = -Y$、$[X, Y] = H$。设 $\mathfrak{h}$ 为 $\mathfrak{g}$ 的子代数，使得存在

h 在 g 中的一个补子空间 m，且满足 $[h, m] \subset m$。证明 h 对其所有幂零矩阵具有与 g 相同的性质（利用 (b)）。

## 解答

**(a)** 交换子 Leibniz 法则给出 $[X^m,Y]=mX^m$，故 $[f(X),Y]=Xf'(X)$。取 $f(T)=T^m$ 并取迹，得到 $\operatorname{Tr}(X^m)=0$ 对每个 $m\ge1$ 成立。特征零下由 Newton 恒等式得 $X$ 的特征多项式为 $T^n$，推出幂零。

**(b)** 记 $X=\operatorname{ad}x,\ H=\operatorname{ad}h,\ Z=\operatorname{ad}z$。有 $[H,X]=X,\ [Z,X]=-H$，故由（a）得 $X$ 幂零。题面提示的符号应改为 $[h,z]+z\in\ker X$ 和 $I+H$ 在此核上可逆：直接应用 Jacobi 恒等式得 $[x,[h,z]]=-h$，因而第一式成立。

令 $N_r=\ker X\cap\operatorname{im}X^r$。由 $[H,X]=X$，它们均在 $H$ 下稳定。归纳展开得
$$
[Z,X^k]=-kX^{k-1}\bigl(H+(k-1)I/2\bigr).
$$
若 $v=X^rw\in N_r$，则 $X^{r+1}w=0$。把 $k=r+1$ 代入上式并作用于 $w$，得 $X^r(H+rI/2)w\in\operatorname{im}X^{r+1}$。再用 $H X^r=X^r(H+rI)$，得 $Hv\equiv(r/2)v\pmod{N_{r+1}}$。于是 $I+H$ 在每个相邻商上为可逆标量 $1+r/2$，而旗有限，故它在 $N_0=\ker X$ 上可逆。取 $w_0\in N_0$ 满足 $(I+H)w_0=(I+H)z$，令 $y=z-w_0$。则 $[x,y]=h,\ [h,y]=-y$。

**(c)** 给定 $X\in\mathfrak h$ 幂零，按假设先在 $\mathfrak g$ 取 $H,Y$。设 $H_0,Y_0$ 为沿 $\mathfrak m$ 投影到 $\mathfrak h$ 的分量。因为 $\mathfrak m$ 对 $\mathfrak h$ 稳定，投影与 $\operatorname{ad}X$ 交换，故 $[H_0,X]=X,\ [X,Y_0]=H_0$。在 $\mathfrak h$ 中对这两式应用（b），得到所需的第二个矩阵。

---
