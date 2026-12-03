## 题面

设 $n \in \mathbf{N}$ ，$U$ 是 $\mathbf{R}^n$ 的开子集。本习题的目标是证明 $\mathcal{D}'(U)$ 是有界型空间。

若 K 是 U 的紧子集，我们给 $\mathcal{C}_{\mathrm{K}}^{\infty}(\mathrm{U})'$ 赋予有界收敛拓扑。我们用 $\pi_{\mathrm{K}}\colon\mathcal{D}'(\mathrm{U})\to\mathcal{C}_{\mathrm{K}}^{\infty}(\mathrm{U})'$ 表示把广义函数映为其到 $\mathcal{C}_{\mathrm{K}}^{\infty}(\mathrm{U})$ 的限制的线性映射；它是连续的。

设 $S \subset \mathcal{D}'(U)$ 是凸的、均衡的且吸收有界集的子集。

**a)** 存在 U 的紧子集 K 使得 $\mathrm{Ker}(\pi_{\mathrm{K}}) \subset \mathrm{S}$ 。（否则，考虑 U 的紧子集的递增序列 $(\mathrm{K}_{m})_{m \in \mathbf{N}}$ ，其诸内部覆盖 U，并选取 $f_{m}$ 于 $\mathrm{Ker}(\pi_{\mathrm{K}_{m}}) - \mathrm{S}$ 中；那么诸元素 $mf_{m}$ （$m \in N$ ）所成之集是一个不被 S 吸收的有界子集。）

**b)** 由广义函数 $f \in \mathcal{D}'(\mathrm{U})$ （满足 $f + \operatorname{Ker}(\pi_{\mathrm{K}}) \subset \mathrm{S}$ ）组成的集 T 是凸的、均衡的且吸收有界集的集。

**c)** 集 $\pi_{\mathrm{K}}(\mathrm{T})$ 是 $\mathcal{C}_{\mathrm{K}}^{\infty}(\mathrm{U})'$ 的凸的、均衡的且吸收有界集的子集。（设 A 是 $\mathcal{C}_{\mathrm{K}}^{\infty}(\mathrm{U})'$ 的有界子集；证明存在 $\mathcal{D}(\mathrm{U})$ 中 0 的邻域 W 使得 $\mathrm{A} \subset (\mathrm{W} \cap \mathcal{C}_{\mathrm{K}}^{\infty}(\mathrm{U}))^{\circ}$ ，并由此推出 A 含于 $\pi_{\mathrm{K}}(\mathrm{W}^{\circ})$ ，从而被 $\pi_{\mathrm{K}}(\mathrm{T})$ 吸收。）

$d)$ 由此推出 S 是 0 的邻域，并断言空间 $\mathcal{D}'(U)$ 是有界型的。（注意 $\pi_{\mathrm{K}}(\mathrm{T})$ 是 0 的邻域，并注意 S 包含 $\pi_{\mathrm{K}}^{-1}(\pi_{\mathrm{K}}(\mathrm{T}))$ 。）

## 解答

记 $E_K=C_K^\infty(U)$，其强对偶是题中的 $E_K'$。测试函数空间的有界集都包含在某个 $E_K$ 中，且在该空间内有界。

**(a)** 若结论不成立，取紧集穷竭 $K_m$，并取 $f_m\in\ker\pi_{K_m}\setminus S$（$m\ge1$）。对测试函数的任何有界集 $B$，当 $m$ 足够大时有 $B\subset E_{K_m}$，故 $mf_m$ 在 $B$ 上为零。有限个剩余泛函在 $B$ 上各自有界。因此 $\{mf_m\}$ 在强对偶中有界。但若 $S$ 以某个比例 $a>0$ 吸收它，则 $m\ge a$ 时 $f_m\in S$（用均衡性），矛盾。

**(b)** 置 $N=\ker\pi_K$。$T=\{f:f+N\subset S\}$ 的凸性及均衡性由 $N$ 为子空间及 $S$ 的对应性质得出，其中零元素属于 $T$。又若 $f\in S$ 且 $h\in N$，则 $(f+h)/2\in S$，所以 $(1/2)S\subset T$。因此 $T$ 吸收每个有界集。

**(c)** $E_K$ 是 Fréchet 空间，其强对偶中的有界集 $A$ 逐点有界，由一致有界原理等度连续。故某个 $E_K$ 的零邻域 $W_K$ 的极集包含 $A$。$E_K$ 的拓扑是从 $\mathcal D(U)$ 诱导的，可取绝对凸零邻域 $W$ 使 $W\cap E_K\subset W_K$。Hahn–Banach 定理把每个 $A$ 中的泛函延拓为受 $W$ 的 Minkowski 泛函控制的分布，即 $A\subset\pi_K(W^\circ)$。$W^\circ$ 等度连续，因而在强对偶中有界。由 (b)，$\pi_K(T)$ 吸收 $A$；凸性及均衡性保留于线性像。

**(d)** $E_K$ 为 Fréchet–Schwartz 空间：以到 $m$ 阶导数的一致范数构造 Banach 完备化，相邻级的自然包含映射紧，依据是固定紧支撑上的 Arzelà–Ascoli 定理。其强对偶是对应 Banach 对偶的局部凸归纳极限，因而为有界型空间（Fréchet–Schwartz 空间的强对偶定理）。所以 $\pi_K(T)$ 是零邻域。$\pi_K$ 连续且 $T$ 对 $N$ 饱和，故 $S\supset T=\pi_K^{-1}(\pi_K(T))$ 含零邻域。按定义 $\mathcal D'(U)$ 为有界型。

---
