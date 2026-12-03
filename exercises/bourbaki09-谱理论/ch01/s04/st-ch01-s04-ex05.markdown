## 题面

在以下习题中，所考虑的代数除特别声明外均以 C 为基域。

设 A 为幺 Banach 代数，$a \in A$。设 G 为 A 的可逆元群，$G_1$ 为 G 中含单位元的连通分支。A 的指数谱是使 $\lambda \in \mathbf{C}$ 不属于 $x - \lambda e$ 的 $G_1$ 所成的集合（参见 I，第 79 页的命题 12）。

**a)** a 的指数谱是闭的；它包含 a 的谱。

**b)** a 的指数谱的边界含于 a 的奇异谱（I，第 158 页的习题 16）。

**c)** a 的指数谱是 a 的谱与 $\mathbf{C}=\mathrm{Sp}(a)$ 的某些有界连通分支的并。

**d)** 设 $f\in \mathbf{C}[\mathrm{X}]$ 为多项式。$f$ 在 $a$ 的指数谱上的像包含 $f(a)$ 的指数谱。一般而言，此包含是严格的（利用 Fredholm 理论，参见 III，待出版）。

## 解答

记指数谱为 $\varepsilon_A(a)=\{\lambda:a-\lambda1\notin G_1\}$。

**a)** $G_1$ 是 $A$ 中的开集：可逆群开，且单位元有由小范数球给出的连通邻域，平移即知各分支都开。故 $\varepsilon_A(a)$ 闭，且因 $G_1\subset A^\times$ 而包含普通谱。

**b)** 在普通预解集的每个连通分支上，$\lambda\mapsto a-\lambda1$ 取值于同一可逆群分支，所以指数谱的边界只能落在普通谱的边界。设 $\lambda$ 在后者，取普通预解点 $\lambda_j\to\lambda$。因 $a-\lambda1$ 不可逆，Neumann 估计给出 $\|(a-\lambda_j1)^{-1}\|\ge|\lambda_j-\lambda|^{-1}$。将这些逆元除以其范数，得到模长为 $1$ 的 $b_j$，满足 $(a-\lambda1)b_j\to0$ 且 $b_j(a-\lambda1)\to0$。因此 $\lambda$ 属于题引的奇异谱。

**c)** a)、b) 给出指数谱是普通谱加若干预解分支。对 $|\lambda|>\|a\|$，$a-\lambda1=-\lambda(1-a/\lambda)$，两个因子都可在可逆群内连到 $1$，故无界分支不在指数谱。

**d)** 若 $w\notin f(\varepsilon_A(a))$，把非零多项式 $f(z)-w$ 分解为常数和线性因子的积。每个根 $\lambda$ 满足 $a-\lambda1\in G_1$，非零常数也在 $G_1$，故 $f(a)-w1\in G_1$。若 $f$ 为常数，直接得到包含。

给出严格包含的例子。令 $H_0=\ell^2(\mathbb N)$，$S$ 为单边前移，取 $T=S\oplus(3+S^*)$ 作用于 $H=H_0\oplus H_0$，以及 Calkin 代数 $A=\mathcal L(H)/\mathcal K(H)$ 中的类 $a=[T]$。$T$ 与 $T-3$ 均 Fredholm，指数分别为 $-1,+1$：在每一个中，另一块由 Neumann 级数可逆。由 Atkinson 定理，可逆类的 Fredholm 指数良定义、在分支上常值，故 $0,3\in\varepsilon_A(a)$。取 $f(z)=z(z-3)$，则 $T(T-3)$ 的 Fredholm 指数是零。指数为零时可用有限秩扰动把核等距送到值域的有限维正交补，从而得到一个可逆算子。复 Hilbert 空间的任意有界可逆算子可连到恒等：对正因子沿正锥作线性路径；对酉因子取有界自伴辐角，则用指数路径。因此 $[T(T-3)]\in G_1$，即 $0=f(0)=f(3)\notin\varepsilon_A(f(a))$，但 $0\in f(\varepsilon_A(a))$。

---
