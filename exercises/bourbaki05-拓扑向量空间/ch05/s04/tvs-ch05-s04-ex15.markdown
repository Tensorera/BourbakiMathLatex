## 题面

设 $\mathbf{E}$ 是一个复希尔伯特空间；令 $\mathcal{B} = \mathcal{L}(\mathbf{E})$ 表示 $\mathbf{E}$ 的连续自同态组成的代数，赋以通常的范数 $\| T\| = \sup_{\| x\| \leqslant 1}\| T.x\|$。对 E 的每对点 $x, y$，令 $\omega_{x,y}$ 表示连续线性型 $T \mapsto \langle x|T.y \rangle$（$\mathcal{B}$ 上的），并令 $\mathcal{B}_{\circ}$ 为强对偶 $\mathcal{B}'$（Banach 空间 $\mathcal{B}$ 的）中由诸 $\omega_{x,y}$ 生成的闭子空间。a) 证明：把每个 $T \in \mathcal{B}$ 对应到线性型 $\omega \mapsto \langle \omega, T \rangle$（$\mathcal{B}_{\circ}$ 上的）的线性映射，是从 $\mathcal{B}$ 到 $\mathcal{B}_{\circ}$ 的强对偶上的一个等距；换句话说，$\mathcal{B}_{\circ}$ 是 $\mathcal{B}$ 的一个预对偶（IV, p. 56, exerc. 23）。

拓扑 $\sigma (\mathcal{B},\mathcal{B}_{\circ})$（$\mathcal{B}$ 上的）称为超弱拓扑。

**b)** 对每个元素 $T$（$\mathcal{L}^1(\mathrm{E})$ 中的），我们定义一个线性型 $\phi_T$（$\mathcal{B}$ 上的），所用公式为 $\phi_T(S) = \operatorname{Tr}(ST)$（对每个算子 $S \in \mathcal{B}$）。证明 $\phi_T$ 连续，且映射 $T \mapsto \phi_T$ 是从 Banach 空间 $\mathcal{L}^1(\mathrm{E})$（exerc. 14, e)）到 Banach 空间 $\mathcal{B}_{\circ}$ 上的一个等距（先考虑 $T$ 为有限秩的情形）。

**c)** 令 $\mathcal{B}_{\circ \circ}$ 为 $\mathcal{B}_{\circ}$ 中由诸 $\omega_{x,y}$ 生成的向量子空间（于是 $\mathcal{B}_{\circ} = \overline{\mathcal{B}}_{\circ \circ}$）。证明 $\mathcal{B}_{\circ \circ}$ 是桶型的（注意 $\mathcal{B}$ 的一个子集若对 $\sigma (\mathcal{B},\mathcal{B}_{\circ \circ})$ 有界，则对范数拓扑有界）。

**d)** 令 $F_{n}$ 为 $\mathcal{B}_{\circ \circ}$ 的一个子空间，它是 E 的秩 $\leqslant n$ 的自同态组成的集在 b) 中定义的等距下的像。证明 $F_{n}$ 在 $\mathcal{B}_{\circ \circ}$ 中无处稠密，并由此推出 $\mathcal{B}_{\circ \circ}$ 不是 Baire 空间。

## 解答

采用内积对第二变量线性的记号；若采用相反约定，在矩阵元中交换变量的位置即可。

**a)** 对 $T$，其诱导的对偶范数不超过 $\|T\|$。用单位向量的矩阵元取上确界给反向。若 $\Lambda\in\mathcal B_\circ'$，则 $(x,y)\mapsto\Lambda(\omega_{x,y})$ 是有界半双线性型，界为 $\|\Lambda\|\|x\|\|y\|$，故由 Riesz 产生一个 $T$ 实现它。线性张成稠密使 $T$ 实现整个 $\Lambda$，所以是满等距。

**b)** 写迹类算子极分解 $T=UR$。对 $R$ 的特征基，
$|\operatorname{Tr}(ST)|\le\|S\|\sum s_i$；取 $S=U^*$ 即有等号。因此 $\|\phi_T\|=\|T\|_1$。有限秩时 $\phi_T$ 为向量泛函的有限和，且每个向量泛函由秩一算子得到。截断奇异值后在迹范数收敛，因此一般像在 $\mathcal B_\circ$ 中。等距的像由迹类完备而闭，同时包含上述稠密张成，故满射。

**c)** 记 $\mathcal B_{\circ\circ}$ 为有限秩算子的像并保留其范数。其对偶也是 $\mathcal B$，因为范数连续型唯一延到完备化，再用 a)。若 $\mathcal A\subset\mathcal B$ 对所有矩阵元逐点有界，对固定 $y$ 先用一致有界原理得 $\sup_{T\in\mathcal A}\|Ty\|<\infty$，再用一次得 $\sup_{T\in\mathcal A}\|T\|<\infty$。故每个弱有界对偶集等度连续，由桶型判据得所求。

**d)** 有限秩对应下，$F_n$ 指的是秩至多 $n$ 的集合，一般并非线性子空间。它在算子范数下闭（若秩至少 $n+1$，选 $n+1$ 个像线性无关的测试向量，此性质在小扰动保持），从而在迹范数下也闭。若 $E$ 无限维，可给任一有限秩算子加任意小的迹范数扰动，在其核与值域正交补的方向上提高秩至 $n+1$，所以 $F_n$ 无内点。全空间是这些闭无处稠密集的可数并，故非 Baire。题面此处须排除有限维 $E$；有限维时全空间完备，且 $n\ge\dim E$ 时 $F_n$ 就是全空间。

---
