## 题面

设 X 为分离拓扑空间。连续函数 $f: X \times X \to R$ 称为条件负定型的，如果它满足下列条件

**(i)** 对每个 $x \in X$ ，有 $f(x, x) = 0$ ；

**(ii)** 对所有 $x$ 与 $y$ （属于 $X$ ），我们有 $f(x,y) = f(y,x)$ ；

**(iii)** 对每个整数 $n \in N$ 、X 中元素的每个族 $(x_{i})_{0 \leqslant i \leqslant n}$ 以及实数的每个族 $(t_{i})_{0 \leqslant i \leqslant n}$ （满足

$$
\sum_ {i = 1} ^ {n} t _ {i} = 0,
$$

），我们有

$$
\sum_ {i = 0} ^ {n} \sum_ {j = 0} ^ {n} t _ {i} t _ {j} f (x _ {i}, x _ {j}) \leqslant 0.
$$

我们用 Noy $_{-}$ (X) 表示 X × X 上条件负定型函数构成的集合。

**a)** 设 E 为实希尔伯特空间，$\varphi\colon\mathrm{X}\to\mathrm{E}$ 为连续映射。函数 $f(x,y)=\|\varphi(x)-\varphi(y)\|^{2}$ 是条件负定型的。

**b)** 设 $f\in\mathrm{Noy}_{-}(\mathrm{X})$ 且 $x_{0}\in\mathrm{X}$ 。存在一个实希尔伯特空间 E 与一个连续映射 $\varphi\colon\mathrm{X}\to\mathrm{E}$ ，使得

**a)** 对每个 $(x,y)\in \mathrm{X}\times \mathrm{X}$ ，有 $f(x,y) = \| \varphi (x) - \varphi (y)\| ^2$ ；

**b)** 族 $(\varphi(x)-\varphi(x_{0}))_{x\in\mathrm{X}}$ 在 E 中是完全的。

我们称 $(\mathrm{E},\varphi)$ 为 f 的一个循环希尔伯特表示。

**c)** 设 $f \in \mathrm{Noy}_{-}(\mathrm{X})$ 且 $x_0 \in \mathrm{X}$ 。设 $(\mathrm{E}, \varphi)$ 与 $(\mathrm{E}', \varphi')$ 为 $f$ 的循环希尔伯特表示。存在唯一的仿射等距 $u: \mathrm{E} \to \mathrm{E}'$ ，使得 $\varphi' = u \circ \varphi$ 。

**d)** 集合 $\mathrm{Noy}_{-}(\mathrm{X})$ 是 $\mathcal{C}(\mathrm{X}\times \mathrm{X};\mathbf{R})$ 中的一个凸锥。对每个普遍正核 $g\in \mathrm{Noy}_{+}(\mathrm{X})$ （$g$ 取实值），映射 $f(x,y) = g(x,x) - g(x,y)$ 属于 $\mathrm{Noy}_{-}(\mathrm{X})$ 。

**e)** 设 $\mathfrak{F}$ 为 $\mathrm{Noy}_{-}(\mathrm{X})$ 上逐点收敛于 $f\colon \mathrm{X}\times \mathrm{X}\to \mathbf{R}$ 的滤子。若 $f$ 连续，则 $f\in \mathrm{Noy}_{-}(\mathrm{X})$ 。

**f)** 设 $f: X \times X \to R$ 为满足上述条件 (i) 与 (ii) 的连续函数。设 $x_{0} \in X$。设 $g: X \times X \to R$ 满足 $g(x, y) = f(x, x_{0}) + f(y, x_{0}) - f(x, y)$ 。则 $f \in \text{Noy}_{-}(X)$ 当且仅当 $g \in \text{Noy}_{+}(X)$ 。

**g)** 假设 X 非空。设 $f: \mathrm{X} \times \mathrm{X} \to \mathbf{R}$ 为满足上述条件 (i) 与 (ii) 的连续函数。则 $f \in \mathrm{Noy}_{-}(\mathrm{X})$ 当且仅当 $\exp(-tf) \in \mathrm{Noy}_{+}(\mathrm{X})$ 对所有 $t \in \mathbf{R}_{+}$ 成立（“舍恩贝格定理”）。（为证 $\exp(-f)$ 在 $f \in \mathrm{Noy}_{-}(\mathrm{X})$ 时是正定型的，固定 $x_0 \in \mathrm{X}$ ；证明

$$
g (x, y) = \exp (f (x, x _ {0}) + f (y, x _ {0}) - f (x, y))
$$

以及

$$
h (x, y) = \exp (- f (x, x _ {0})) \exp (- f (y, x _ {0}))
$$

都属于 Noy $_{+}$ (X)。）

若 G 是拓扑群，我们称函数 $\varphi \in \mathcal{C}(\mathrm{G})$ 是负定型的，如果函数 $f$ 是 $\mathrm{G} \times \mathrm{G}$ 上由 $f(g,h) = \varphi(h^{-1}g)$ 定义的条件负定核。

## 解答

条件 (iii) 的零和必须包括 $t_0$，即 $\sum_{i=0}^n t_i=0$。若照题面只对 $i\ge1$ 求和，则取 $t_1=1,t_2=-1$ 并让 $t_0$ 取任意实数，所给不等式迫使 $f(x_0,x_1)=f(x_0,x_2)$，再用零对角线得 $f=0$，(a) 等便不可能成立。以下采用标准的零和条件。

**(a)** 将 $\|\varphi(x_i)-\varphi(x_j)\|^2$ 展开，两个单独平方范数项由于 $\sum_i t_i=0$ 消去，剩余为 $-2\|\sum_i t_i\varphi(x_i)\|^2\le0$。

**(f)** 可先证明这一问。固定 $x_0$ 后，对任意 $x_1,\ldots,x_n$ 与任意实数 $t_1,\ldots,t_n$，令 $t_0=-\sum_{j=1}^n t_j$。直接展开即得
$$
\sum_{i,j=1}^n t_i t_j g(x_i,x_j)
=-\sum_{i,j=0}^n t_i t_j f(x_i,x_j).
$$
故条件负定推出 $g$ 正定；反向在零和系数下，$g$ 中只依赖一个变量的项消去，得到所需不等式。$g$ 实对称，实系数与复系数的正性等价，可拆成实、虚部。

**(b)** 在由符号 $e_x$ 生成的实自由向量空间上以 $\langle e_x,e_y\rangle=g(x,y)/2$ 定义半内积。由 (f) 正半定，取商并完备化，令 $\varphi(x)$ 是 $e_x$ 的像。$\varphi(x_0)=0$，且展开平方距离给 $\|\varphi(x)-\varphi(y)\|^2=f(x,y)$。因此由 $f$ 的连续性，$\varphi$ 连续；其平移族的张成稠密由构造可见。

**(c)** 两实现的族 $\varphi(x)-\varphi(x_0)$ 及 $\varphi'(x)-\varphi'(x_0)$ 的 Gram 矩阵相同，因为均可从距离用极化公式求出。故按这两个族定义的线性对应良定义且等距，延拓到整个空间，再做适当平移得到仿射等距。两个族都是完全的，故它是满的，且唯一。

**(d)** 取非负线性组合显然保持条件。若 $g$ 是实正核，可把它写为 Hilbert Gram 核 $g(x,y)=\langle v_x,v_y\rangle$（同样取商完备化）。正确的一般公式是
$$
f(x,y)=\tfrac12\bigl(g(x,x)+g(y,y)\bigr)-g(x,y)
=\tfrac12\|v_x-v_y\|^2.
$$
它由 (a) 条件负定。题面没有对称化；只有 $g$ 的对角线为常数时才给同一式。例如在两点集上 $g$ 的矩阵为 $\operatorname{diag}(1,2)$，题列式在两个不同方向分别取 $1$ 与 $2$，不对称。

**(e)** 零对角线、对称性以及每个有限二次型不等式都可取逐点极限。连续性又由假设保留，因此极限属于同一锥。

**(g)** 若 $f$ 条件负定，由 (f) 得 $g_0(x,y)=f(x,x_0)+f(y,x_0)-f(x,y)$ 为正核。正核的逐点乘积仍正（有限 Gram 矩阵的 Schur 乘积定理，也可用张量 Gram 向量证明）。故 $\exp(tg_0)$ 由幂级数的非负系数正和及逐点极限为正核。把它乘以秩一正核 $e^{-tf(x,x_0)}e^{-tf(y,x_0)}$，得 $\exp(-tf)$ 为正。反之，对任意零和系数，
$$
0\le\sum_{i,j}t_it_j e^{-tf(x_i,x_j)}
=-t\sum_{i,j}t_it_j f(x_i,x_j)+O(t^2),
$$
其中常数项为零。除以 $t>0$ 令 $t\downarrow0$ 即得条件负定性。

---
