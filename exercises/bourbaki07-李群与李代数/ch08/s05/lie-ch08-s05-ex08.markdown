## 题面

**第 8 题** ¶

设基域 $k$ 的特征为零。

除非另有明确说明，李代数均假定为有限维的。

令 $\bar{k}$ 为 k 的代数闭包，且 $\bar{g} = \bar{k} \otimes_{k} g$。Galois 群 $\operatorname{Gal}(\bar{k}/k)$ 自然地作用于 $\bar{g}$、$\bar{g}$ 的典则嘉当子代数（第3节，注2），以及其根系 $\bar{R}$ 和典则基 $\bar{B}$。因而得到一个连续同态（即~具有开核）

$$
\pi : \operatorname{Gal} (\bar {k} / k) \to \operatorname{Aut} (\bar {\mathrm{R}}, \bar {\mathrm{B}}).
$$

证明 $\mathfrak{g}$ 是可分裂的，当且仅当满足下列两个条件：

**(i)** 同态 $\pi$ 是平凡的。

**(ii)** g 有一个 Borel 子代数 b。

(证明，$\mathfrak{h}$ 包含于 $\mathfrak{b}$ 中的情形是分裂的，当且仅当 $\pi$ 是平凡的。)

## 解答

根作用可由一对 $(\bar{\mathfrak h},\bar{\mathfrak b})$ 计算。这样的对彼此内共轭，而把一对带到另一对的内自同构在相应的根基上给出同一个标记。选取定义这一对及其根空间的有限 Galois 扩张，其 Galois 核在根基上作用平凡，故 $\pi$ 连续。

若 $\mathfrak b$ 已在 $k$ 上定义，取其中的 $k$-嘉当子代数 $\mathfrak h$。此时 $\pi$ 就是对 $\mathfrak h_{\bar k}$ 上根的半线性 Galois 作用，且它保持正根。$\pi$ 平凡等价于每个单根都由 $k$ 上的线性形式给出，继而等价于每个根都在 $k$ 上定义。于是伴随表示的权空间分解在 $k$ 上成立，即 $\mathfrak h$ 分裂。反过来分裂嘉当子代数与任意正根系给出定义于 $k$ 上的一对，并且各根已在 $k$ 上定义。

---
