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

---
