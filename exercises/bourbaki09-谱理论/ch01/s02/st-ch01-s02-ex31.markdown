## 题面

**a)** 设 A 为赋范代数，x、y 为 A 中满足 xy - yx = y 的两个元素。证明：当 $y^{n} = 0$ 时 $n > 2\|x\|$。（利用公式 $xy^{n} - y^{n}x = ny^{n}$。）

**b)** 设 L 为 C 上的有限维 Lie 代数。证明：若 L 不是幂零的，则它含有两个非零元素 x、y，使得 $[x, y] = y$。（利用存在 $x \in L$ 使 $\operatorname{ad}(x)$ 不是幂零的这一事实。）

**c)** 设 L 为实或复的有限维 Lie 代数，且 L 的包络代数具有一个与其代数结构相容的范数。证明 L 是幂零的。（利用 a) 与 b)。）

**d)** 设 V 为实或复的有限维向量空间，$\mathfrak{L}$ 为 $\mathfrak{gl}(\mathrm{V})$ 的一个由幂零自同态组成的 Lie 子代数，$x_{1},\ldots ,x_{n}$ 为 $\mathfrak{L}$ 中的元素。设 $\alpha >0$。证明：V 上存在一个 Hilbert 空间结构，使得对 $\| x_i\| \leqslant \alpha$ 有 $1\leqslant i\leqslant n$。

**e)** 设 $\mathfrak{L}$ 为实或复的有限维幂零 Lie 代数，U 为其包络代数。证明：U 上存在一个与其代数结构相容的范数。（利用 LIE，I，§3，习题 5 与 §7，习题 3 的方法，证明存在一族表示 $(\pi_{\lambda})$，它们是 $\mathfrak{L}$ 在有限维空间 $V_{\lambda}$ 中的表示，具有下列性质：

对所有 $u \in U$，存在 $\lambda$ 使 $\pi_{\lambda}(u) \neq 0$；并且对每个 $\pi_{\lambda}(\mathfrak{L})$，$\lambda$ 都由幂零自同态组成。给每个 $V_{\lambda}$ 赋以由 d) 提供的 Hilbert 结构，便在 Hilbert 空间 V（诸 $V_{\lambda}$ 的 Hilbert 和）中得到 L 的一个由连续自同态给出的表示 $\pi$，从而得到一个单射态射 $\varphi$，它把 U 映入 $\mathcal{L}(V)$。令 $\|u\|_{U} = \|\varphi(u)\|$（对所有 $u \in U$）。

**f)** 设 A 为复幺赋范代数，x、y 为 A 的元素。若 $A \neq \{0\}$，则 xy - yx ≠ 1。（第一个证明：我们有 $\mathrm{Sp}_{\mathrm{A}}^{\prime}(xy) = \mathrm{Sp}_{\mathrm{A}}^{\prime}(yx)$；若 xy = yx + 1，则 $\mathrm{Sp}_{\mathrm{A}}(xy)$ 可由 $\mathrm{Sp}_{\mathrm{A}}(yx)$ 经平移 $z \mapsto z + 1$ 得到；由此推出 $\mathrm{Sp}_{\mathrm{A}}(xy)$ 无界，而这是荒谬的。第二个证明：若 $[x, y] = 1$，则有 $[xy, y] = y$，从而由 a) 知对充分大的 n 有 $y^{n} = 0$；再由 $[x, y^{p}] = py^{p-1}$ 推出 y = 0。）

## 解答

a) 导子法则给 $xy^n-y^nx=ny^n$。若 $y^n\ne0$，取范数并除以 $\|y^n\|$ 得 $n\le2\|x\|$，故大于此界时必为零。

b) Engel 定理使某个 $\operatorname{ad}x$ 非幂零。复有限维时它有非零特征值 $\lambda$，选特征向量 $y$ 并以 $x/\lambda$ 替换 $x$ 即得。

c) 若复 Lie 代数非幂零，用 b) 在包络代数内得到 a)，与 PBW 定理给出 $y$ 的任何正次幂非零矛盾。实情形复化：包络代数的复化等于复化 Lie 代数的包络，而原相容实范数可用复射影张量范数扩张为相容复范数。复化幂零等价于原 Lie 代数幂零。

d) 由 Engel 定理选使 $\mathfrak L$ 严格上三角化的一组基 $e_1,\ldots,e_d$，即每个 $x_i e_j$ 在 $e_1,\ldots,e_{j-1}$ 的张成内。取 $f_j=t^j e_j$ 作为标准正交基。矩阵第 $(k,j)$ 条目乘 $t^{j-k}$；令 $t\downarrow0$，这有限组矩阵的算子范数一同趋零。

e) 选适配下中心列 $\mathfrak L^k$ 的基，给每个基元赋其在下中心列中出现的最大指标为权。PBW 单项式的权为各因子权之和。权至少 $m$ 的单项式张成双边理想 $J_m$，因为排序时交换出现的括号权至少为两原权之和（由 $[\mathfrak L^i,\mathfrak L^j]\subset\mathfrak L^{i+j}$）。各 $U/J_m$ 有限维，$\bigcap_mJ_m=0$，且 Lie 基元左乘会提高权、故在商上幂零。由 d) 选择各商的 Hilbert 范数，使每个 Lie 基元在各商上的左乘范数都至多 1。以其 Hilbert 直和得到统一有界的 Lie 表示和 $U$ 的表示；因左乘作用于单位类，交核为零。拉回算子范数即是所需相容范数。

f) 若 $[x,y]=1$，则 $[xy,y]=y$。由 a) 可知 $y$ 幂零。再由 $[x,y^p]=p y^{p-1}$ 对最小的正整数 $p$ 使 $y^p=0$ 应用，矛盾。这证明任一非零含幺情形的结论。

---
