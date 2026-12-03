## 题面

我们沿用上一习题的假设与记号，并假设 H 是连通半单实李群。

设 G 为 H 的紧子群。假设存在 H 的连通可解闭子群 N，使得 H = GN。（对每个半单实李群，当 G 是 H 的极大紧子群时这一条件满足；例如当 G = SL(n, R) 时，参见 INT, VII, p. 91, § 3, n° 3, 命题 7。）

设 $\pi \in \widehat{\mathbf{G}}$ ，$e_{\pi} = \dim (\pi)\overline{\chi}_{\pi}$ 。设 $\varrho$ 为上一习题最后一问给出的 H 的不可约表示；我们用 E 表示 $\varrho$ 的空间。

**a)** $\varrho$ 到 G 的限制存在循环向量。（利用李定理，LIE, III, p. 241, 推论，找出非零的 $x \in E$ ，使 C $x$ 在 N 的作用下不变。）$\pi$ 在 $\varrho$ 到 G 的限制中的重数至多等于 $\dim(\pi)$ 。

**b)** 设 $r$ 为习题 22 中定义的整数 $r(\dim (\pi)^2)$ ；恒等式

$$
\sum_ {\sigma \in \mathfrak {S} _ {r}} \varepsilon (\sigma) a _ {\sigma (1)} \dots a _ {\sigma (r)} = 0
$$

对每个元素族 $a_{i}=e_{\pi}*g_{i}*e_{\pi}$ （属于 H 上紧支集测度的代数 $\mathcal{M}_{c}(\mathrm{H})$ ，其中 $g_{i}\in\mathcal{K}(\mathrm{H})$ （对 $1\leqslant i\leqslant r$ ））成立。

**c)** 设 $\varpi$ 为 H 在希尔伯特空间 F 中的不可约酉表示。设 $F_{\pi}$ 为 $\pi$-同型分量（在 $\varpi$ 到 G 的限制中），$p$ 为 F 的以 $F_{\pi}$ 为像的正交投影算子。对每个族 $(u_i)_{1 \leqslant i \leqslant r}$ （属于 $\mathcal{L}(F_{\pi})$ ），我们有

$$
\sum_ {\sigma \in \mathfrak {S} _ {r}} \varepsilon (\sigma) u _ {\sigma (1)} \dots u _ {\sigma (r)} = 0
$$

（利用 V, p. 486 的习题 1）。

**d)** $\pi$ 在 $\varpi$ 到 G 的限制中的重数至多等于 $\dim(\pi)$ 。（利用 V, p. 510 的习题 22 的结果。）

## 解答

**(a)** 把 $N$ 的可解李代数的表示复化后用 Lie 定理，得到 $N$ 不变直线，因为 $N$ 连通。取其非零向量 $x$。由 $H=GN$，$H x$ 的线性张成等于 $Gx$ 的线性张成，后者因此是整个不可约的 $E$。在 $G$ 的一个同型块 $V_\pi\otimes M_\pi$ 中，一个向量可用 $\dim V_\pi$ 个 $V_\pi$ 基向量展开，所以它生成的子模在第二因子只可能涵盖至多 $\dim V_\pi$ 维。因 $x$ 循环，必有 $\dim M_\pi\le\dim V_\pi$。

**(b)** 此处 $r(\cdot)$ 由第 21 题定义。不可约有限维 $H$ 表示中的 $\rho(e_\pi)$ 是投到 $\pi$ 同型块的投影，可用 Schur 正交关系见出。由 (a)，该块维数不超过 $\dim(\pi)^2$。因此每个 $\rho(a_i)=\rho(e_\pi)\rho(g_i)\rho(e_\pi)$ 在该块上作用，在另一块为零；按第 21 题，次数 $r$ 的交错乘积和在这些矩阵上为零（较小矩阵可补零行列）。卷积的交错和本身是紧支撑连续密度，因为 $g_i$ 为这种密度且与紧支撑测度卷积仍是。因此第 22 题 (c) 的分离性迫使它为零。

**(c)** 因 $\varpi$ 不可约，$\varpi(\mathcal K(H))$ 在 $\mathcal L(F)$ 中强稠密：该积分代数的强闭包含 $\varpi(H)$，可用靠近各点的归一化连续密度近似点质量，再用双交换子定理。压缩到 $F_\pi$ 后，$\{p\varpi(g)p|_{F_\pi}:g\in\mathcal K(H)\}$ 在 $\mathcal L(F_\pi)$ 中强稠密。由 (b)，这些压缩满足恒等式。交错式对每个变量分别强连续（其余变量固定），逐个变量取强极限，即得整个 $\mathcal L(F_\pi)$ 上的恒等式。

**(d)** 若 $\dim F_\pi\ge \dim(\pi)^2+1$，可在其中一个相应有限维闭子空间上取矩阵，并在其正交补上补零。由第 21 题 (b)，$r(\dim(\pi)^2)<r(\dim(\pi)^2+1)$，故可取这些矩阵使次数 $r$ 的交错和非零，矛盾。因此 $\dim F_\pi\le\dim(\pi)^2$，除以不可约型的维数，得重数至多 $\dim(\pi)$。

---
