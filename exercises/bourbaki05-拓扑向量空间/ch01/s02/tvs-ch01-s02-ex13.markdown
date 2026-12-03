## 题面

\* 我们保留习题 12 的一般假设与记号。

**a)** 设 $\mathbf{L}$ 是 $\mathbf{E}$ 的一个维数为 $n = \dim \mathbf{E}$ 的自由 A-子模。对所有 $x \in \mathbf{E} \setminus \{0\}$，诸 $a \in \mathbf{A}$（满足 $ax \in \mathbf{L}$）组成的集是 $\mathbf{K}$ 的一个形如 $\mathfrak{m}^h$ 的分式理想（$h$ 为正整数或负整数）；置 $\alpha(x) = q^h$ 及 $\alpha(0) = 0$，证明 $\alpha$ 是 $\mathbf{E}$ 上的一个超范数。称它为与自由 A-模 $\mathbf{L}$ 相伴的超范数。

**b)** 反之，若 $\alpha$ 是 E 上的一个超范数，则集 $L_{\alpha}$（由诸 $x \in E$（满足 $\alpha(x) \leqslant 1$）组成）是一个维数为 $n$ 的自由 A-模。若 $[\alpha]$ 是与 $L_{\alpha}$ 相伴的范数，则有 $\alpha \leqslant [\alpha] \leqslant q\alpha$，且 $[\alpha]$ 是与自由 A-模相伴且 $\geqslant \alpha$ 的诸范数的下确界。我们有 $[q\alpha] = q \cdot [\alpha]$，且 $\alpha(x) = \inf(q^{-t}[q^t\alpha](x))$（对所有 $x \in E$），其中 $t$ 取遍区间 [0, 1]。此外，函数 $t \mapsto [q^t\alpha](x)$ 在该区间上是左连续的。

**c)** 沿用同样的记号，证明：对 $0 \leqslant t \leqslant 1$，诸 $[q^{t}\alpha]$ 中至多有 n 个互不相同的超范数。反之，设 L 是与维数为 n 的自由 A-模相伴的超范数所成的集，$(\alpha_{t})_{0 \leqslant t \leqslant 1}$ 是 L 的一个递增的超范数族，且满足 $\alpha_{1} = q\alpha_{0}$。证明：存在 E 的一个基，使所有 $\alpha_{t}$ 都关于它具有标准形式（若 $u \in A$ 是赋值为 1 的一个元素，$L_{t}$ 是诸 $x \in E$（满足 $\alpha_{t}(x) \leqslant 1$）组成的自由 A-模，则考察 k 上的向量空间 $L_{t}/uL_{0}$）。进一步推出：若对所有 $x \in E$，$t \mapsto \alpha_{t}(x)$ 在 $[0, 1]$ 上左连续，则存在唯一的超范数 $\alpha$，使得 $\alpha_{t} = [q^{t}\alpha]$（对所有 $t \in [0, 1]$）。

$d$ ) 线性群 $\mathbf{GL}(\mathrm{E})$ 连续地作用于 $\mathfrak{N}_0(\mathrm{E})$；证明它是真作用。对所有 $\alpha \in \mathfrak{N}_0(\mathrm{E})$，稳定子 $S_{\alpha}$（$\alpha$ 在 $\mathbf{GL}(\mathrm{E})$ 中的）是诸 $[q^t\alpha]$（$0\leqslant t\leqslant 1$）的稳定子的交；由此推出 $S_{\alpha}$ 是 $\mathbf{GL}(\mathrm{E})$ 的一个开紧子群，从而每个 $\alpha \in \mathfrak{N}_0(\mathrm{E})$ 的轨道都是 $\mathfrak{N}_0(\mathrm{E})$ 的一个闭离散子空间。

**e)** 对每个超范数 $\alpha \in \mathfrak{N}_0(\mathrm{E})$，考察向量 $k$-空间 $\mathrm{L}_t / u\mathrm{L}_0$ 的维数所成的递减序列，其中 $\mathrm{L}_t$ 是诸 $x \in \mathrm{E}$（满足 $[q^t\alpha](x) \leqslant 1$）组成的 A-模，而 $t$ 从 0 变到 1；我们称该序列为 $\alpha$ 的不变量序列。为使 $\alpha$ 与 $\beta$ 属于 $\mathfrak{N}_0(\mathrm{E})$ 中同一轨道，必须且只需 $\mathrm{X}_{\alpha} = \mathrm{X}_{\beta}$（习题 12, e)）且 $\alpha$ 与 $\beta$ 的不变量序列相同（利用习题 12, b)）。f) 由 e) 推出：轨道空间 $\mathfrak{N}_0(\mathrm{E}) / \mathbf{GL}(\mathrm{E})$ 同构于轨道空间 $\mathbf{T}^n / \mathfrak{S}_n$，其中对称群在 $\mathbf{T}^n$ 上通过 $(z_1, ..., z_n) \mapsto (z_{\sigma(1)}, ..., z_{\sigma(n)})$ 右作用。*

## 解答

---
