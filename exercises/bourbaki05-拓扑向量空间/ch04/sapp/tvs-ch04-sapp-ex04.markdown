## 题面

设 $\mathbf{G}$ 为离散群。我们称 $\mathbf{G}$ 为可赋均值的群，如果存在线性型 $u$ ，它定义在 $\ell_{\mathbf{R}}^{\infty}(\mathbf{G})$ 上（I, p. 4），使 $u(x) \geqslant 0$ 对 $x \geqslant 0$ 成立，$u(1) = 1$ ，且 $u(\gamma(s)x) = u(x)$ 对所有 $s \in \mathbf{G}$ 与所有 $x \in \ell_{\mathbf{R}}^{\infty}(\mathbf{G})$ 成立（其中 $(\gamma(s)x)(t) = x(s^{-1}t)$ 对所有 $t \in \mathbf{G}$ 成立）（在左平移下不变）。

**a)** 若令 $\check{x} = x(t^{-1})$ （对 $x\in \ell_{\mathbf{R}}^{\infty}(\mathbf{G})$ 与 $t\in \mathbf{G}$ ），且线性型 $u$ 在左平移下不变，则线性型 $v:x\mapsto u(\check{x})$ 在右平移下不变，换言之，$v(\delta (s)x) = v(x)$ 对所有 $s\in \mathbf{G}$ 与所有 $x\in \ell_{\mathbf{R}}^{\infty}(\mathbf{G})$ 成立（其中 $(\delta (s)x)(t) = x(ts)$ 对所有 $t\in \mathbf{G}$ 成立）。令 $\mathrm{F}_x(s) = u(\delta (s)x)$ （其中 $s\in \mathbf{G}$ ，$x\in \ell_{\mathbf{R}}^{\infty}(\mathbf{G})$ ），则 $\mathrm{F}_{\gamma (t)x}(s) = \mathrm{F}_x(s)$ 与 $\mathrm{F}_{\delta (t)x}(s) = \mathrm{F}_x(st)$ 对所有 $t\in \mathbf{G}$ 成立；由此推出，线性型 $w$ 在 $\ell_{\mathbf{R}}^{\infty}(\mathbf{G})$ 上由 $w(x) = v(\mathrm{F}_x)$ 定义，它在左平移与右平移下都不变，且 $w(x)\geqslant 0$ 对 $x\geqslant 0$ 成立，并有 $w(1) = 1$ 。

\* **b)** 设 K 为非空紧空间，$\Gamma$ 为 K 到自身的全体同胚组成的群的一个子群。证明若 $\Gamma$ 上可以定义均值，则存在 K 上的质量为 1 的测度 $\mu \geqslant 0$ ，它在 $\Gamma$ 下不变。（若 $a \in K$ ，考虑这样的线性映射：它把每个连续实函数 $f$ （$\mathbf{K}$ 上的）对应到函数 $\sigma \mapsto f(\sigma(a))$ （属于 $\ell_{\mathbf{R}}^{\infty}(\Gamma)$ ）。

**c)** 设 $\mathbf{E}$ 为 $\mathbf{R}$ 上的 Hausdorff 拓扑向量空间，$\mathbf{K}$ 为 $\mathbf{E}$ 的非空紧凸子集。设 $\Gamma$ 为 $\mathbf{K}$ 到自身的连续仿射变换组成的群。证明若 $\Gamma$ 上可以定义均值，则存在一点 $b \in \mathbf{K}$ 使 $\sigma(b) = b$ 对所有 $\sigma \in \Gamma$ 成立。（利用 $b$ ) 并考虑 $\mu$ 的重心。）

**d)** 证明离散群 G 上可以定义均值，当且仅当在 G 连续作用的每个非空紧空间 K 上都存在在 G 下不变的非零测度 $\mu$ 。（若 $E = \overline{\mathcal{K}(G)}$ ，考虑 $E' = \ell_{\mathbf{R}}^{1}(G)$ 中的单位球 B，赋以 $\sigma(E', E)$ ，并把每个元素 $x \in \ell_{\mathbf{R}}^{\infty}(\mathbf{G}) = E''$ 对应到它在 B 上的限制。）若 G 可数，则只需上述性质对每个紧可度量化 K 成立即可。 *

## 解答

---
