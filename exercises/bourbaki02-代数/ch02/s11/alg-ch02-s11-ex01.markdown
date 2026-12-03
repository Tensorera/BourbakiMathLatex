## 题面

设 $\Delta$ 是一个交换幺半群，用加法记号书写，其单位元记为 0。设 $\mathbf{Z}^{(\Delta)}$ 是 $\Delta$ 在 $\mathbf{Z}$ 上的代数（III，§2，第 6 号），即一个交换环，它是自由 $\mathbf{Z}$ -模，具有基 $(\mathrm{X}^{\sigma})_{\sigma \in \Delta}$ 和乘法 $(a\mathrm{X}^{\sigma})(b\mathrm{X}^{\tau}) = ab\mathrm{X}^{\sigma +\tau}$ 。对每个 $\mathbf{Z}$ -模，我们记 $\mathrm{E}^{(\Delta)} = \mathrm{E} \otimes_{\mathbf{Z}} \mathbf{Z}^{(\Delta)}$ ，因而 $\mathrm{E}^{(\Delta)}$ 的每个元素都可唯一地写成形式 $\sum_{\sigma \in \Delta} z_{\sigma} \otimes \mathrm{X}^{\sigma}$ ，其中 $z_{\sigma} \in \mathrm{E}$ ，族 $(z_{\sigma})$ 有有限支撑。对每个 $\mathbf{Z}$ -模同态 $f: \mathrm{E} \to \mathrm{E}'$ ，用 $f^{(\Delta)}$ 记 $\mathbf{Z}^{(\Delta)}$ -模同态 $f \otimes 1: \mathrm{E}^{(\Delta)} \to \mathrm{E}'^{(\Delta)}$ 。类似地，若 $\Delta'$ 是另一个单位元记为 0 的加法幺半群，且 $\alpha: \Delta \to \Delta'$ 是一个幺半群同态，则用 $\alpha(\mathrm{E})$ 记同态 $\mathrm{E}^{(\Delta)} \to \mathrm{E}^{(\Delta')}$ ，它满足 $\alpha(\mathrm{E})(z_{\sigma} \otimes \mathrm{X}^{\sigma}) = z_{\sigma} \otimes \mathrm{X}^{\alpha(\sigma)}$ 。把 $(\mathrm{E}^{(\Delta)})^{(\Delta')}$ 与 $\mathrm{E}^{(\Delta \times \Delta')}$ 等同，办法是把 $\sum_{\sigma' \in \Delta'} \left( \sum_{\sigma \in \Delta} z_{\sigma, \sigma'} \otimes \mathrm{X}^{\sigma} \right) \otimes \mathrm{X}^{\sigma'}$ 对应到元素 $\sum_{\sigma, \sigma'} z_{\sigma, \sigma'} \otimes \mathrm{X}^{(\sigma, \sigma')}.$ 最后，用 $\varepsilon(\mathrm{E})$ 记同态 $\mathrm{E}^{(\Delta)} \to \mathrm{E}$ ，它把 $\sum_{\sigma} z_{\sigma} \otimes \mathrm{X}^{\sigma}$ 映到 $\sum_{\sigma} z_{\sigma}$

(a) 设 E 是一个 Z-模， $(\mathrm{E}_{\sigma})_{\sigma\in\Delta}$ 是 E 上的一个 $\Delta$ 型分次，且对所有 $\sigma\in\Delta$ ，设 $p_{\sigma}$ 是投影算子 $E\to E_{\sigma}$ ，它对应于把 E 分解为诸 $E_{\sigma}$ 的直和。对所有 $x\in E$ ，设 $\phi_{\mathbf{E}}(x)=\sum_{\sigma\in\Delta}p_{\sigma}(x)\otimes X^{\sigma}$ 。证明这样定义的同态 $\phi_{E}\colon E\to E^{(\Delta)}$ 具有下列性质：

$$
\varepsilon (\mathbf {E}) \circ \phi_ {\mathbf {E}} = 1 _ {\mathbf {E}}\tag{1}
$$

$$
\delta (\mathbf {E}) \circ \phi_ {\mathbf {E}} = \phi_ {\mathbf {E}} ^ {(\Delta)} \circ \phi_ {\mathbf {E}},\tag{2}
$$

其中 $\delta: \Delta \to \Delta \times \Delta$ 是对角映射。

证明这样就定义了 E 上的 $\Delta$ 型分次所成的集到 E 到 $\mathrm{E}^{(\Delta)}$ 中的满足条件 (1) 和 (2) 的同态所成的集上的一个双射。

(b) 设 E、F 是两个 $\Delta$ 型分次 Z-模。为使同态 $f: E \to F$ 是 0 次分次的，必要且充分条件是 $\phi_{F} \circ f = f^{(\Delta)} \circ \phi_{E}$ 。为使 E 的子模 $E'$ 是分次的，必要且充分条件是 $\phi_{E}(E') \subset E'^{(\Delta)}$ 。

(c) 设 $\mathbf{A}$ 是一个环；给 $\mathbf{A}^{(\Delta)} = \mathbf{A} \otimes_{\mathbf{Z}} \mathbf{Z}^{(\Delta)}$ 赋予一个环结构，使得 $(a \otimes \mathbf{X}^{\sigma})(b \otimes \mathbf{X}^{\tau}) = (ab) \otimes \mathbf{X}^{\sigma + \tau}$ 。设 $(\mathbf{A}_{\sigma})_{\sigma \in \Delta}$ 是加法群 A 的一个分次；对于这个分次与 A 上的环结构以及

$1 \in A_{0}$ 相容，必要且充分条件是 $\phi_{A}: A \to A^{(\Delta)}$ 是一个环同态。陈述并证明关于分次 A-模的一个类似结果。

## 解答

**(a)** 对直和分解，相应投影满足 $\sum_\sigma p_\sigma(x)=x$ 与 $p_\tau p_\sigma=\delta_{\tau\sigma}p_\sigma$。每个 $x$ 只有有限多个非零分量。故取系数之和即得 (1)，而在 $\Delta\times\Delta$ 的索引 $(\tau,\sigma)$ 上比较，两边分别有系数 $\delta_{\tau\sigma}p_\sigma(x)$ 及 $p_\tau p_\sigma(x)$，得 (2)。

反之，设 $\phi$ 满足 (1)、(2)，将 $\phi(x)$ 的 $\sigma$ 次系数记为 $p_\sigma(x)$。这些是加法同态，(1)、(2) 给出上面的两组投影关系。取 $E_\sigma=p_\sigma(E)$。由 (1) 每个元素为有限个这样的分量之和，而对任何有限和为零的关系施加各 $p_\tau$ 即知各分量为零。因此得到直和分解，且从中重建的映射正是 $\phi$。两个构造互逆。

**(b)** 两个映射式的 $\sigma$ 次系数分别是 $p_\sigma^F f$、$fp_\sigma^E$。它们相等当且仅当 $f$ 保持每个次数。子模 $E'$ 分次，当且仅当它包含其每个元素的各齐次分量，亦即所有 $p_\sigma(E')\subseteq E'$。这正等价于题给的像包含。

**(c)** 所给加法、乘法由有限支撑定义，结合律及分配律来自 $A$，单位元为 $1\otimes X^0$。若 $A$ 的分次满足 $A_\sigma A_\tau\subseteq A_{\sigma+\tau}$ 且 $1\in A_0$，则对齐次元素，$\phi_A$ 由定义保持乘法及单位元，再由加法推广到所有元素。反之，对齐次 $a,b$ 用 $\phi_A(ab)=\phi_A(a)\phi_A(b)$，可知 $ab$ 的次数为 $\sigma+\tau$；$\phi_A(1)=1\otimes X^0$ 给出单位元条件。

类似地，设 $M$ 为左 $A$ 模并给其加法群一个分次。赋予 $M^{(\Delta)}$ 左 $A^{(\Delta)}$ 模结构

$$
(a\otimes X^\sigma)(m\otimes X^\tau)=am\otimes X^{\sigma+\tau}.
$$

则 $M$ 是分次 $A$ 模当且仅当 $\phi_M(am)=\phi_A(a)\phi_M(m)$ 对任意 $a,m$ 成立，也就是 $\phi_M$ 对沿 $\phi_A$ 限制后的左 $A$ 作用为线性。证明同样先对齐次元素比较系数，再用有限齐次分解推广。右模情形将作用写在右边即可。

---
