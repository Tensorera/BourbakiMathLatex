## 题面

设 X 是紧空间，$\mu$ 是 X 上的正测度。称 X 的由可积集组成的有限分割所成的一个集合 $\mathcal{P}$（按关系 $\langle\varpi$ 粗于 $\varpi'\rangle$ 定向）为基本的，如果对 X 的一致结构的每个邻域 V，存在 X 的一个分割 $\varpi = (A_i)$，它属于 $\mathcal{P}$，使得所有 $A_i$ 都是关于 V 的小集。对每个有限分割 $\varpi = (A_k)$（属于 $\mathcal{P}$）以及 X 上的每个有界数值函数 $f$，令

$$
s _ {\varpi} (f) = \sum_ {k} \inf _ {x \in \mathrm{A} _ {k}} f (x) \cdot \mu (\mathrm{A} _ {k}) \quad \text { and } \quad S _ {\varpi} (f) = \sum_ {k} \sup _ {x \in \mathrm{A} _ {k}} f (x) \cdot \mu (\mathrm{A} _ {k})
$$

（关于 $f$ 与分割 $\varpi$ 的“Riemann 和”。）

**a)** 证明 $s_{\varpi}(f) \leqslant \mu_{*}(f) \leqslant \mu^{*}(f) \leqslant S_{\varpi}(f)$ 对每个分割 $\varpi \in \mathcal{P}$ 成立，且 $s_{\varpi}(f)$ 与 $S_{\varpi}(f)$ 各自沿有向有序集 $\mathcal{P}$ 趋于一个极限。

**b)** 若 $\mathcal{P}$ 是 X 的由可积集组成的所有有限分割构成的（基本）集合，证明对每个有界且可积的函数 $f$，$s_{\varpi}(f)$ 与 $S_{\varpi}(f)$ 趋于 $\int f d\mu$（沿 $\mathcal{P}$）。

**c)** 若 $f$ 是在 $X$ 中几乎处处连续的有界函数，则 $s_{\varpi}(f)$ 与 $S_{\varpi}(f)$ 趋于 $\int f d\mu$（沿每个基本集合 $\mathcal{P}$，即 $X$ 的由可积集组成的有限分割的基本集合）（对每个 $\varepsilon > 0$，考察闭集 $A$（$f$ 在其上振幅 $\geqslant \varepsilon$ 的点集），并且对每个分割 $\varpi \in \mathcal{P}$（其各集合均为关于 $V$ 的小集），分别考察 $\varpi$ 中与 $V(A)$ 相交的集合以及与其不相交的集合）。若 $f$ 在 $X$ 上有界且下半连续，证明 $s_{\varpi}(f)$ 趋于 $\int f d\mu$（沿每个基本集合 $\mathcal{P}$，即 $X$ 的由可积集组成的有限分割的基本集合）（把 $f$ 看作连续函数的上包络）。

**d)** 称集合 $A \subset X$（对 $\mu$ ）为可求积的，如果其特征函数几乎处处连续，换言之，如果其边界是 $\mu$ -可忽略的。证明 X 的每一点 $x_{0}$ 都有一个由可求积开邻域组成的基本邻域系（对 $x_{0}$ 的每个邻域 V，设 f 是取值于 [0,1] 的连续函数，在点 $x_{0}$ 处等于 1 而在 CV 上等于 0；考察使 $f(x) > \alpha$ 的 x 组成的集合，其中 $0 < \alpha < 1$）。由此推出，存在 X 的有限分割的一个基本集合 P，使得每个分割 $\varpi \in P$ 都由开集与可忽略集组成。

**e)** 设 $\mathcal{P}$ 是 $X$ 的由可积集组成的有限分割的一个基本集合，使得每个分割 $\varpi \in \mathcal{P}$ 都由开集与可忽略集组成。对每个有界函数 $f$（$X$ 上），设 $g$ 是 $X$ 上 $\leqslant f$ 的最大下半连续函数（GT, IV, §6, 命题 4）；证明对每个分割 $\varpi \in \mathcal{P}$，有 $s_{\varpi}(f) = s_{\varpi}(g)$。由此推出，为使 $s_{\varpi}(f)$ 与 $S_{\varpi}(f)$ 沿 $\mathcal{P}$ 趋于一个公共极限，必须 $f$ 在 $X$ 中几乎处处连续。

**f)** 由 e) 推出一个可忽略函数 f 以及 X 的由可积集组成的有限分割的一个基本集合 P 的例子，使得 $s_{\varpi}(f)$ 与 $S_{\varpi}(f)$ 沿 P 不趋于同一极限（取 X 为 R 中的区间 [0,1]，取 $\mu$ 为 Lebesgue 测度）。

## 解答

---
