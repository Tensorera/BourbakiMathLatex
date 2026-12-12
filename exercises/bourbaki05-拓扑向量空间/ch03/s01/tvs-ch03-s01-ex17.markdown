## 题面

设 $\mathbf{A}$ 是 $\geqslant 1$ 的、从 $\mathbf{N}$ 到 $\mathbf{N}$ 中的递增映射全体所成的集；对每个 $\alpha \in \mathbf{A}$ ，用 $\mathbf{B}_{\alpha}$ 表示由所有点 $z = (z_n) \in \mathbf{R}^{\mathbf{N}}$ （它们满足 $|z_n| \leqslant \alpha(n)$ ，对一切 $n \in \mathbf{N}$ ）组成的集。

**a)** 证明：诸集 $\mathbf{B}_{\alpha}$ 构成空间 $\mathbf{R}^{\mathbf{N}}$ 的全体有界子集所成的有界结构的一个基。b) 对每个 $\alpha \in \mathbf{A}$ ，集 $\mathbf{RB}_{\alpha}$ 是 $\mathbf{R}^{\mathbf{N}}$ 的向量子空间，它异于 $\mathbf{R}^{\mathbf{N}}$ 且在 $\mathbf{R}^{\mathbf{N}}$ 中稠密；因此存在一个线性型 $f_{\alpha} \neq 0$ （不连续的，在 $\mathbf{R}^{\mathbf{N}}$ 上），使得 $f_{\alpha}(z) = 0$ 对一切 $z \in \mathbf{B}_{\alpha}$ 成立。

**b)** 设 $\mathbf{E}$ 是由所有映射 $g: \alpha \mapsto (g_n(\alpha)) \in \mathbf{R}^{\mathbf{N}}$ （从 $\mathbf{A}$ 到 $\mathbf{R}^{\mathbf{N}}$ 中，且对一切 $n \in \mathbf{N}$ 使和 $p_n(g) = \sum_{\alpha} |g_n(\alpha)|$ 为有限）全体所成的向量空间。证明诸 $p_n$ 是半范数

它们在 E 上定义出一个 Fréchet 空间的拓扑。

$d$ ) 设 $\mathbf{H}$ 是由所有 $h\in \mathbf{E}$ （满足 $h(\alpha)\in \mathbf{RB}_2$ ，对一切 $\alpha \in \mathbf{A}$）组成的集；证明 $\mathbf{H}$ 是 $\mathbf{E}$ 的一个处处稠密的向量子空间（注意：若 $h\in \mathbf{E}$ 满足 $h(\alpha) = 0$ （除 $\alpha \in \mathbf{A}$ 的有限多个值外），则它属于 $\mathbf{H}$ ）。

**e)** 设 $\mathrm{E}_0 \subset \mathrm{E}$ 是 $\mathrm{E}$ 中由所有 $g \in \mathrm{E}$ （满足 $\sum_{\alpha} |f_{\alpha}(g(\alpha))| < +\infty$ ）组成的向量子空间；

此时映射 $u: g \mapsto (f_{\alpha}(g(\alpha)))_{\alpha \in \mathbf{A}}$ 是从 $\mathrm{E}_0$ 到 Banach 空间 $\mathrm{F} = \ell^1(\mathrm{A})$ 中的一个线性映射（I, 第 4 页）。证明 $u(\mathrm{E}_0)$ 在 $\mathrm{F}$ 中处处稠密（注意对每个有限子集 $\mathrm{J}$ （$\mathrm{A}$ 的），存在 $g \in \mathrm{E}_0$ ，使得 $g(\alpha) = 0$ （对一切 $\alpha \in \mathrm{A} - \mathrm{J}$），且诸 $f_{\alpha}(g(\alpha))$ （对 $\alpha \in \mathrm{J}$）取 $\mathbf{R}$ 中任意值）。证明 $u^{-1}(0)$ 在 $\mathrm{E}_0$ 中处处稠密（利用 $d$ ）。最后证明：对每个有界子集 $C$ （$E$ 的），存在 $\alpha_0 \in A$ ，使得 $f_{\alpha_0}(g(\alpha_0)) = 0$ 对一切 $g \in C \cap E_0$ 成立，并由此推出 $u(C \cap E_0)$ 在 $F$ 中的闭包不是 $F$ 中 0 的邻域。

**f)** 设 G 是 u 在 $E_{0} \times F$ 中的图像，它是 Fréchet 空间 $E \times F$ 的一个向量子空间。证明 G 在 $E \times F$ 中处处稠密（注意对每个 $x \in E_{0}$ ，$x + u^{-1}(0)$ 在 E 中稠密）。然而证明：对 G 的每个有界子集 M，闭包 $\overline{M}$ （M 在 $E \times F$ 中的）不包含有界集 $\{0\} \times U$ （$E \times F$ 中的），其中 U 是 F 中的单位球（若 $N = \text{pr}_{1}(M)$ ，注意由 e)，$\overline{u(N)}$ 不可能包含 U）。

## 解答

**a)** 乘积拓扑的有界性逐坐标判定，故每个 $B_\alpha$ 有界。若 $B$ 有界，给第 $n$ 个坐标取有限上界 $M_n$，逐次选取递增的整数 $\alpha(n)\ge\max(1,M_0,\ldots,M_n)$，便有 $B\subset B_\alpha$。

**题面 a) 末的 b)。** $\mathbf R B_\alpha$ 是由具有某个共同常数 $c$ 满足 $|z_n|\le c\,\alpha(n)$ 的序列构成的向量子空间。它含所有有限支撑序列，故稠密。它不含 $z_n=(n+1)\alpha(n)$，故为真子空间。商向量空间上取非零线性型并拉回，得到 $f_\alpha$。它不连续，因为消灭了真稠密子空间。

**题面第二个 b)（原版 c)）。** 每个 $p_n$ 是 $\ell^1(A)$ 范数作用于第 $n$ 个分量的半范数。映射 $g\mapsto((g_n(\alpha))_{\alpha\in A})_{n\in\mathbf N}$ 把 $E$ 线性识别为 $\prod_{n\in\mathbf N}\ell^1(A)$，且这些半范数给出积拓扑。可数个 Banach 空间的积是 Fréchet 空间。

**d)** 按原版，$H$ 的条件应为 $h(\alpha)\in\mathbf R B_\alpha$。它显然是向量子空间，并且包含所有只取有限多个 $\alpha$ 非零、且在每个这样的 $\alpha$ 又为有限支撑序列的 $h$。这些 $h$ 稠密，因为给定有限多个 $p_n$，先将各相应 $\ell^1(A)$ 分量有限截断，再将未涉及的 $n$ 分量置零，即可任意逼近。提示中的「有限多个 $\alpha$ 非零」单独并不保证成员，例如某个唯一非零值可选在 $\mathbf R B_\alpha$ 外。上述双重有限截断满足所需的正确条件。

**e)** 线性由各 $f_\alpha$ 的线性性与绝对可和性给出。任意有限支撑 $b\in\ell^1(A)$ 都在 $u(E_0)$ 中。对其支撑内的每个 $\alpha$，由 $f_\alpha\ne0$ 选 $g(\alpha)$ 使 $f_\alpha(g(\alpha))=b_\alpha$，其余置零。由于采取有限多个 $\alpha$，这样的 $g$ 属于 $E_0$。有限支撑向量稠密，得到 $u(E_0)$ 稠密。由 d)，$H\subset u^{-1}(0)$ 且 $H$ 在 $E$ 中稠密，因此核在 $E_0$ 中稠密。

若 $C$ 在 $E$ 有界，记 $M_n=\sup_{g\in C}p_n(g)<\infty$。由 a) 选 $\alpha_0(n)\ge M_n$ 对所有 $n$ 成立。对任意 $g\in C$，$|g_n(\alpha_0)|\le p_n(g)\le\alpha_0(n)$，因此 $g(\alpha_0)\in B_{\alpha_0}$，使该坐标的 $f_{\alpha_0}$ 为零。所以 $u(C\cap E_0)$ 的闭包落在 $F$ 中真闭坐标超平面内，不能包含零邻域。

**f)** 任意非空基本开积 $V\times W\subset E\times F$，先由 $u(E_0)$ 稠密取 $g_0$ 使 $u(g_0)\in W$。由 $u^{-1}(0)$ 在 $E$ 稠密，平移 $g_0+u^{-1}(0)$ 与 $V$ 相交，得到图像点。因此 $G$ 稠密。若 $M\subset G$ 有界，其第一投影 $N$ 是 $E$ 中有界集且包含于 $E_0$，第二投影是 $u(N)$。由 e)，它的闭包落在某个真闭坐标超平面内，不能包含整个单位球 $U$。所以 $\overline M$ 不可能包含 $\{0\}\times U$。这也表明不能仅靠可度量性把上一习题加强成任意完备化有界集的结论。

---
