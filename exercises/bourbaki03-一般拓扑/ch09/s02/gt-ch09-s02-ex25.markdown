## 题面

¶ 设 X 是一个可度量化空间，βX 是它的斯通–切赫紧化（§ 1，习题 7），d 是与 X 的拓扑相容的一个有界度量。对每个 x ∈ X，令 f\_x(y) 表示把 y → d(x, y) 连续地扩张到 βX 上所得的实值函数。

a) 证明 $f_{x}(z) + f_{y}(z) \geqslant d(x, y)$ 对所有 $x$ 、$y$ ∈ $\mathbf{X}$ 及 $z$ ∈ $\beta \mathbf{X}$ 成立。对每个 $y \in \beta \mathbf{X}$ （异于 $x \in \beta \mathbf{X}$ ），证明 $f_{x}(y) > 0$ 。b) 证明若 $\mathbf{X}$ 关于度量 $d$ 是完备的，则 $\mathbf{X}$ 是 $\beta \mathbf{X}$ 中一个开集序列的交。[考虑集合 $G_{n}$ ，它由所有满足下列条件的 $y \in \beta \mathbf{X}$ 组成：$f_{x}(y) < 1 / n$ 对至少一个点 $x \in \mathbf{X}$ 成立，并利用 a) 证明 $\mathbf{X} = \bigcap_{n=1}^{\infty} G_{n}$ 。]

b) 反之，证明若 X 是一个开集序列 $G_{n}$ （含于 $\beta X$ ）的交，则 X 上存在一个度量 $d'$ ，它与 X 的拓扑相容，且 X 关于它是完备的。[只需考虑 $X \neq \beta X$ 的情形，注意 $\beta X - X$ 是紧集组成的一个族 $F_{n} = \beta X - G_{n}$ 的并；对每个 n，令 $g_{n}(x) = \inf_{y \in F_{n}} f_{x}(y)$ ，并利用 a) 证明 $g_{n}(x) > 0$ 对所有 $x \in X$ 成立，且 $g_{n}$ 在 X 上连续。证明的结尾按 § 1，习题 16 b) 的方式进行。]

## 解答

---
