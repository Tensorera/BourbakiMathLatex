## 题面

**第 8 题**

设基域 $k$ 的特征为零。

除非另有明确说明，李代数均假定为有限维的。

置 $l = \operatorname{rk}(\mathfrak{g}), N = \dim(\mathfrak{g})$。若 $x \in \mathfrak{g}$，按下式定义 $a_i(x)$，其中 $0 \leq i \leq N$：

$$
\det (\mathrm{T} + \operatorname{ad} x) = \sum_ {i = 0} ^ {\mathrm{N}} \mathrm{T} ^ {\mathrm{N} - i} a _ {i} (x).
$$

按上述方式定义的函数 $a_{i}$ 是次数为 i 的齐次多项式，并且在 $\operatorname{Aut}(\mathfrak{g})$ 下不变。若 $x \in h$ 且 $i \leq N - l$，则 $a_{i}(x)$ 是 $\alpha(x)$（$\alpha \in R$）的第 i 个初等对称函数；特别地，$a_{N-l}(x) = \prod_{\alpha \in \mathbb{R}} \alpha(x)$。构造一个例子，使得这些 $a_{i}$ 不生成在 $\operatorname{Aut}(\mathfrak{g})$ 下不变的 g 上的多项式函数代数。

## 解答

齐次性来自行列式展开；李代数自同构把 $\operatorname{ad}x$ 共轭，因而每个系数不变。对 $H\in\mathfrak h$，特征值是全部 $\alpha(H)$ 及 $l$ 个零，给根的初等对称函数和最后的乘积。

取分裂型 $D_{16}$，用标准坐标 $x_i$，令 $p_m=\sum_i x_i^{2m}$。$p_3$ 在 $\operatorname{Aut}(R)$ 的有符号置换下不变，故由习题 1 提升成全自同构不变量。另一方面，根的第 $2m$ 次幂和为
$$
(4l-2^{2m})p_m+
 2\sum_{j=1}^{m-1}\binom{2m}{2j}p_jp_{m-j}.
$$
这由对每对 $i<j$ 展开四个 $(\pm x_i\pm x_j)^{2m}$ 得出；奇次幂和为零。$l=16,m=3$ 时 $p_3$ 的系数为零，故所有次数不超过六的 $a_i|_{\mathfrak h}$ 由 $p_1,p_2$ 生成，其中使用 Newton 恒等式。$p_1,p_2,p_3$ 代数独立，且更高次数的齐次生成元不能产生新的六次项，所以 $p_3$ 不在所给子代数中。

---
