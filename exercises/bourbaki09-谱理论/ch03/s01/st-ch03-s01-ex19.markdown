## 题面

仅在习题 1 至 5 中，K 表示一个完备的非阿基米德、非离散的赋值域，其赋值记为 $x \mapsto |x|$ 。我们还用 $\mathrm{G} \subset \mathbf{R}_{+}^{*}$ 表示 $\mathrm{K}^{*}$ 在映射 $x \mapsto |x|$ 下的像。所考虑的巴拿赫空间都是 $\mathrm{K}$ 上的巴拿赫空间。

设 X 是一个局部紧、可度量化且在无穷远处可数的拓扑空间，$\mu$ 是 X 上的一个正测度。我们用 A 表示 $\mu$ 的原子集。设 $f \in \mathcal{L}^{\infty}(X, \mu)$ 且 $p \in [1, +\infty]$ 。

证明乘以 $f$ 在 $\mathrm{L}^{p}(\mathrm{X},\mu)$ 中定义一个紧自同态，当且仅当下列两个条件被满足：

**(i)** 集合 $\{x\in X-A\mid f(x)\neq0\}$ 是 $\mu$ -可忽略的；

**(ii)** 对每个 $\varepsilon > 0$ ，存在 A 的有限子集 F，使得 $|f(a)| \leqslant \varepsilon$ 对所有 $a \in \mathbf{A} - \mathbf{F}$ 成立。

（考虑乘以 $f$ 的运算在空间 $\mathrm{L}^{p}(\mathrm{X}_{\varepsilon},\mu)$ 上的作用，其中 $\mathrm{X}_{\varepsilon}$ 是由 $x\in\mathrm{X}$ 且满足 $|f(x)|\geqslant\varepsilon$ 的元素组成的集合。）

## 解答

令 $X_\varepsilon=\{x:|f(x)|\ge\varepsilon\}$。其 $L^p$ 空间按零延拓是原空间的闭不变子空间。若 $m_f$ 紧，限制到它仍紧，且以乘 $1/f$ 为有界逆。因此 $L^p(X_\varepsilon,\mu)$ 的恒等紧，只能是有限维。这意味着 $X_\varepsilon$ 除零测集外只含有限个原子：否则可取任意多个不交的正测集，用特征函数给出线性无关组；$p<\infty$ 时先取正的有限测度子集。这里 $\mu$ 为 $\sigma$ 有限 Radon 测度，且可度量局部紧空间中每个原子集中于一个点（在其有限测度部分以正则性取紧子集，再用可数分离开集排除无单点正质量的情形）。因此每个阈值集在非原子部分为零测，且其点原子有限。对 $\varepsilon=1/n$ 取并得 (i)，直接得 (ii)。

反过来，给定 $\varepsilon>0$，由 (i)、(ii) 将 $f$ 截到有限个点原子，使余下函数本质上确界至多 $\varepsilon$。截断乘法算子有有限秩，与 $m_f$ 的范数差至多 $\varepsilon$，故 $m_f$ 紧。

---
