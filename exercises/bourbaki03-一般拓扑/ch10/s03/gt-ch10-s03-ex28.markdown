## 题面

设 G 是拓扑群，X 是 G 到 C 中的有界连续映射所成的巴拿赫空间，赋有范数

$$
\left| \left| f \right| \right| = \sup _ {s \in \mathbf {G}} | f (s) |.
$$

对每个 $f \in \mathbf{X}$ 与每个 $s \in \mathbf{G}$ ，设 $U_s f$ 表示函数 $t \to f(s^{-1}t)$ ，它属于 $\mathbf{X}$ ，于是诸 $U_s$ (当 $s$ 跑遍 $\mathbf{G}$ 时)构成一个等距所成的群 $\mathbf{G}'$ ( $\mathbf{X}$ 的等距群)。一个元素 $f \in \mathbf{X}$ 称为 $\mathbf{G}$ 上的（左）概周期函数，如果 $f$ 是 $\mathbf{X}$ 的关于群 $\mathbf{G}'$ 的概周期元素。为此，必要且充分的是：对每个 $\varepsilon > 0$ ，存在有限多个元素 $s_i \in \mathbf{G}$ ，具有下列性质：对每个 $s \in \mathbf{G}$ ，至少有一个指标 $i$ 使得 $|f(s^{-1}t) - f(s_{i}^{-1}t)| \leqslant \varepsilon$ 对所有 $t \in \mathbf{G}$ 成立。

a) 假设 $f$ 是概周期的。设 $\mathbf{Y}$ 是 $\mathbf{X}$ 中的（ $f$ 在 $\mathbf{G}'$ 下的轨道的）闭包，$\Gamma$ 为在 $\mathcal{C}_u(\mathbf{Y};\mathbf{Y})$ 中的闭包 (即诸限制 $V_s$ (诸 $U_s$ 在 $\mathbf{Y} (s\in \mathbf{G})$ 上的限制)所成之集的闭包)。对每个 $\sigma \in \Gamma$ ，设 $f_{\sigma}\in \mathbf{Y}$ 是 $f$ 在 $\sigma$ 下的像。对每个 $s\in \mathbf{G}$ ，我们有

$$
f _ {\sigma} (t) = U _ {s} ^ {- 1} f _ {\sigma} (s ^ {- 1} t).
$$

由此推出存在一个连续函数 $\overline{f}$ ( $\Gamma$ 上的)，使得 $f(s) = \overline{f}(V_s)$ [利用习题 27 c)]。

b) 利用 a) 证明：函数 $f \in X$ 在 G 上是概周期的，当且仅当它形如 $g \circ \varphi$ ，其中 $\varphi$ 是 G 到与 G 相伴的紧群 $G^{c}$ （《集合论》，第 IV 章，§ 3，第 3 号，例 8）中的典范映射，g 是 $G^{c}$ 到 C 中的一个连续映射。

c) 取 G 为加法群 R。证明若 f 在 R 上是概周期的，则对每个 $\varepsilon > 0$ 存在一个实数 T > 0 ，使得 R 的每个长度为 T 的区间包含一个数 s，使得

$$
\left| f (x + s) - f (x) \right| \leqslant \varepsilon \quad \text { for   all } \quad x \in \mathbf {R}
$$

（s 称为 f 的 “ε-周期”。）[利用 b) 与第 V 章，§ 1 的习题 2。]

## 解答

题首的有限覆盖条件恰为 \(G'\)-轨道在上确界范数下全有界：任意正半径的有限球可让球心取自轨道，必要时先缩小半径。由于 \(C_b(G;\mathbf C)\) 是 Banach 空间，轨道全有界等价于其闭包紧，正是几乎周期性。

**(a)** 由第 27(a) 题，\(\Gamma\) 为紧群。映射 \(s\mapsto V_s\) 是群同态，且连续。为验证后者，可用第 27(c) 题：给定不同的 \(h,k\in Y\)，取 \(t\in G\) 使 \(h(t)\ne k(t)\)。由于 \(h(s^{-1}t)\to h(t)\) 当 \(s\to e\)，\(V_s h\) 最终不落在 \(k\) 的一个固定小范数邻域中，正满足第 27(c) 题的判据。定义
\[
 \overline f(\sigma)=(\sigma^{-1} f)(e).
\]
取逆、评价及取一个固定坐标均连续，所以 \(\overline f\) 连续。由于 \(V_s^{-1}f=U_{s^{-1}}f\)，其在 \(e\) 的值就是 \(f(s)\)，故得所求。

**(b)** 若 \(f\) 几乎周期，(a) 的连续同态 \(G\to\Gamma\) 由 Bohr 紧化的泛性质经 \(\varphi:G\to G^c\) 因子化。因此把 \(\overline f\) 与这个紧群间同态复合，便得 \(f=g\circ\varphi\)。

反之，设 \(g\in C(G^c;\mathbf C)\)。参数 \(a\mapsto(t\mapsto g(a^{-1}t))\) 从 \(G^c\) 到一致函数空间连续，因为乘法、取逆和 \(g\) 连续，且 \(t\) 取遍紧集，可由有限覆盖统一控制。故其像紧。沿 \(\varphi\) 拉回函数不增一致范数，且 \(G\) 中的各左平移像属于这紧集的拉回。所以 \(g\circ\varphi\) 的平移轨道相对紧，即几乎周期。

**(c)** 由有限覆盖条件选 \(s_1,\ldots,s_m\)，使对每个 \(s\) 存在 \(i\) 满足 \(\sup_t|f(t-s)-f(t-s_i)|\le\varepsilon\)。代 \(x=t-s\)，知 \(s-s_i\) 为 \(\varepsilon\)-周期。任取 \(T>\max_i s_i-\min_i s_i\)，对长度为 \(T\) 的任一给定区间，可选 \(s\) 使所有 \(s-s_i\) 都在该区间内部，因为它们的跨度小于 \(T\)。其中至少一个为所需周期。

---
