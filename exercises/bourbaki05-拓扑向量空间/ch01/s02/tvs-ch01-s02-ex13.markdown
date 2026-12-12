## 题面

\* 我们保留习题 12 的一般假设与记号。

**a)** 设 $\mathbf{L}$ 是 $\mathbf{E}$ 的一个维数为 $n = \dim \mathbf{E}$ 的自由 A-子模。对所有 $x \in \mathbf{E} \setminus \{0\}$，诸 $a \in \mathbf{A}$（满足 $ax \in \mathbf{L}$）组成的集是 $\mathbf{K}$ 的一个形如 $\mathfrak{m}^h$ 的分式理想（$h$ 为正整数或负整数）；置 $\alpha(x) = q^h$ 及 $\alpha(0) = 0$，证明 $\alpha$ 是 $\mathbf{E}$ 上的一个超范数。称它为与自由 A-模 $\mathbf{L}$ 相伴的超范数。

**b)** 反之，若 $\alpha$ 是 E 上的一个超范数，则集 $L_{\alpha}$（由诸 $x \in E$（满足 $\alpha(x) \leqslant 1$）组成）是一个维数为 $n$ 的自由 A-模。若 $[\alpha]$ 是与 $L_{\alpha}$ 相伴的范数，则有 $\alpha \leqslant [\alpha] \leqslant q\alpha$，且 $[\alpha]$ 是与自由 A-模相伴且 $\geqslant \alpha$ 的诸范数的下确界。我们有 $[q\alpha] = q \cdot [\alpha]$，且 $\alpha(x) = \inf(q^{-t}[q^t\alpha](x))$（对所有 $x \in E$），其中 $t$ 取遍区间 [0, 1]。此外，函数 $t \mapsto [q^t\alpha](x)$ 在该区间上是左连续的。

**c)** 沿用同样的记号，证明：对 $0 \leqslant t \leqslant 1$，诸 $[q^{t}\alpha]$ 中至多有 n 个互不相同的超范数。反之，设 L 是与维数为 n 的自由 A-模相伴的超范数所成的集，$(\alpha_{t})_{0 \leqslant t \leqslant 1}$ 是 L 的一个递增的超范数族，且满足 $\alpha_{1} = q\alpha_{0}$。证明：存在 E 的一个基，使所有 $\alpha_{t}$ 都关于它具有标准形式（若 $u \in A$ 是赋值为 1 的一个元素，$L_{t}$ 是诸 $x \in E$（满足 $\alpha_{t}(x) \leqslant 1$）组成的自由 A-模，则考察 k 上的向量空间 $L_{t}/uL_{0}$）。进一步推出：若对所有 $x \in E$，$t \mapsto \alpha_{t}(x)$ 在 $[0, 1]$ 上左连续，则存在唯一的超范数 $\alpha$，使得 $\alpha_{t} = [q^{t}\alpha]$（对所有 $t \in [0, 1]$）。

$d$ ) 线性群 $\mathbf{GL}(\mathrm{E})$ 连续地作用于 $\mathfrak{N}_0(\mathrm{E})$；证明它是真作用。对所有 $\alpha \in \mathfrak{N}_0(\mathrm{E})$，稳定子 $S_{\alpha}$（$\alpha$ 在 $\mathbf{GL}(\mathrm{E})$ 中的）是诸 $[q^t\alpha]$（$0\leqslant t\leqslant 1$）的稳定子的交；由此推出 $S_{\alpha}$ 是 $\mathbf{GL}(\mathrm{E})$ 的一个开紧子群，从而每个 $\alpha \in \mathfrak{N}_0(\mathrm{E})$ 的轨道都是 $\mathfrak{N}_0(\mathrm{E})$ 的一个闭离散子空间。

**e)** 对每个超范数 $\alpha \in \mathfrak{N}_0(\mathrm{E})$，考察向量 $k$-空间 $\mathrm{L}_t / u\mathrm{L}_0$ 的维数所成的递减序列，其中 $\mathrm{L}_t$ 是诸 $x \in \mathrm{E}$（满足 $[q^t\alpha](x) \leqslant 1$）组成的 A-模，而 $t$ 从 0 变到 1；我们称该序列为 $\alpha$ 的不变量序列。为使 $\alpha$ 与 $\beta$ 属于 $\mathfrak{N}_0(\mathrm{E})$ 中同一轨道，必须且只需 $\mathrm{X}_{\alpha} = \mathrm{X}_{\beta}$（习题 12, e)）且 $\alpha$ 与 $\beta$ 的不变量序列相同（利用习题 12, b)）。f) 由 e) 推出：轨道空间 $\mathfrak{N}_0(\mathrm{E}) / \mathbf{GL}(\mathrm{E})$ 同构于轨道空间 $\mathbf{T}^n / \mathfrak{S}_n$，其中对称群在 $\mathbf{T}^n$ 上通过 $(z_1, ..., z_n) \mapsto (z_{\sigma(1)}, ..., z_{\sigma(n)})$ 右作用。*

## 解答

与上一题一致，采用 $|\varpi|=q^{-1}$ 的归一化。

**a)** 分式理想的定义应让乘子 $a$ 取遍 $K$，$h$ 可为任意整数，包括零；若要求 $a\in A$，当 $x=\varpi e_1$ 时理想已截断为 $A$，得到的量不齐次。取 $L$ 的 $A$ 基 $(e_i)$；它是 $E$ 的 $K$ 基。写 $x=\sum_i\xi_i e_i$，则 $a x\in L$ 当且仅当 $|a|\max_i|\xi_i|\le1$，此集合确为 $\mathfrak m^h$，其中 $q^h=\max_i|\xi_i|$。所给超范数就是此最大范数。

**b)** 在 $\alpha$ 的标准基上，按各权重选整数 $j_i$，使得 $\varpi^{j_i}e_i$ 的各坐标单位球组合恰是 $L_\alpha$，故它是自由满秩格。a) 表明对 $x\ne0$，
$$
[\alpha](x)=q^{\lceil\log_q\alpha(x)\rceil}.
$$
解释是 $x$ 所需的最小整数幂缩放恰把它送进单位球。该式给 $\alpha\le[\alpha]\le q\alpha$。格范数取值只能是 $q$ 的整数幂，故任何支配 $\alpha$ 的格范数也支配其逐点向上取整，证明最小性。向上取整和整数平移可交换。任取 $x$，可选 $t\in[0,1]$ 使 $t+\log_q\alpha(x)$ 是整数，于是得到下确界公式。向上取整函数左连续，最后的结论成立。

**c)** 以 a) 的格范数作端点，$L_t$ 是递减链且 $\varpi L_0\subset L_t\subset L_0$，这些格对应于 $L_0/\varpi L_0$ 中的一条子空间旗标。$n$ 维旗标最多有 $n$ 次严格下降，所以按题设闭区间计，至多是 $n+1$ 个不同范数，原题 $n$ 少了一项，例如 $n=1$ 的两端就已不同。取旗标的适配基，再提升到 $L_0$，得到它的 $A$ 基（约化矩阵可逆等价于在 $A$ 上可逆）。由此每个 $L_t$ 在同一组基向量上是 $A$ 或 $\varpi A$，所有范数同时标准。若族逐点左连续，则在每个这样的基方向，格范数从 $1$ 在某个 $s_i\in[0,1)$ 的右侧跳成 $q$，在 $s_i$ 处本身仍取 $1$。取对应的标准权重 $q^{-s_i}$，由 b) 可恢复这个族；唯一性由 b) 的下确界公式。

**d)** 作用定义为 $(g\alpha)(x)=\alpha(g^{-1}x)$。在紧集上，靠近给定 $g$ 的逆矩阵将固定紧集送进一个固定有界且紧的集合，故紧收敛和均匀连续性证明作用连续。若 $\alpha$ 与 $g\alpha$ 分别在任给两个紧范数族中，则它们在一个固定紧基本环带上一致远离零且一致有上界，故它们与标准范数之间有共同的双向界。由此 $g$ 与 $g^{-1}$ 的矩阵系数有共同界；这样的 $g$ 集合相对紧，而且闭包仍可逆（可以同时取逆矩阵的极限）。所以 $(g,\alpha)\mapsto(\alpha,g\alpha)$ 逆像保持紧性，即为真作用。变换和 b) 的取整相容，b) 又可从全族反求 $\alpha$，故稳定子给定交式。c) 表明是有限交。格的稳定子在格基下为 $\mathrm{GL}_n(A)$，是开紧的，所以该交开紧。真作用使轨道闭：轨道中有收敛网时，可在其像紧邻域内取出相应群元素的收敛子网。并且自然的 $G/S_\alpha\to G\alpha$ 是真连续双射，因而为同胚（同一紧性论证亦可用收敛序列）；$S_\alpha$ 开给出轨道离散。这里紧收敛的范数空间有局部紧性，见习题 10。

**e)、f)** 取 $L_0=L_\alpha$ 的标准格基，把 $\alpha$ 的权重写为 $q^{-s_i}$，其中 $s_i\in[0,1)$。于是 $\dim_k(L_t/\varpi L_0)$ 等于 $\#\{i:t\le s_i\}$。这个维数序列记录所有跳点及其重数；它连同 $X_\alpha$ 描述权重对数模 $\log q$ 的多重集。若同轨道显然保持这些量。反之，多重集相等时，重排基并以标量 $\varpi$ 的幂缩放，使各权重完全匹配，所得基之间的线性同构把一个范数变成另一个。最后，固定基的权重对数从 $\mathbf R^n$ 连续给出范数，进而给出到轨道空间的映射。它按整数平移（以 $\log q$ 为单位）及排列下降到连续双射 $\mathbf T^n/\mathfrak S_n\to \mathfrak N_0(E)/\mathrm{GL}(E)$。定义域紧，真作用所给的轨道等价关系闭，且商映射开，故值域 Hausdorff。连续双射因此是同胚。

---
