## 题面

a) 设 X 是紧空间，$f: \mathbf{X} \to \mathbf{Y}$ 是 X 到紧空间 Y 上的连续满射。证明映射 $^{a}f: u \to u \circ f$ （由 $\mathcal{C}(\mathbf{Y}; \mathbf{R})$ 到 $\mathcal{C}(\mathbf{X}; \mathbf{R})$ 中）是 $\mathcal{C}(\mathbf{Y}; \mathbf{R})$ 到 $\mathcal{C}(\mathbf{X}; \mathbf{R})$ 的一个含单位元的闭子代数上的（保范的）同构。

b) 反之，设 A 是 $\mathcal{C}(\mathbf{X};\mathbf{R})$ 的含单位元的闭子代数。证明存在连续满射 $f$ （由 $\mathbf{X}$ 到一个紧空间 $\mathbf{Y}$ 上），使得 $^a f$ 是 $\mathcal{C}(\mathbf{Y};\mathbf{R})$ 到 A 上的一个同构。[若 $(u_{\lambda})_{\lambda \in \mathbf{L}}$ 是在 A 中稠密的一个族，考察连续映射 $x\to (u_{\lambda}(x))$ （由 $\mathbf{X}$ 到 $\mathbf{R}^{\mathrm{L}}$ 中），并利用斯通–魏尔斯特拉斯定理。]

c) 由 b) 推出：对每个序列 $(u_{n})$ （由 $\mathcal{C}(\mathbf{X};\mathbf{R})$ 的元素组成），存在一个可度量化的紧空间 Y 与一个连续满射 $f: X \to Y$ ，使得诸 $u_{n}$ 属于 $\mathcal{C}(\mathbf{Y};\mathbf{R})$ 在 $^{a}f$ 下的像。

## 解答

**(a)** 拉回 \(u\mapsto u\circ f\) 保代数运算与常数。因为 \(f\) 满，
\(\|u\circ f\|_{C(X)}=\|u\|_{C(Y)}\)，故为等距单射。\(C(Y;\mathbf R)\) 完备，所以像在 \(C(X;\mathbf R)\) 中闭。

**(b)** 令 \(f:X\to\mathbf R^A\) 为 \(x\mapsto(u(x))_{u\in A}\)，并令 \(Y=f(X)\)；这是紧豪斯多夫空间，且 \(f\) 满至该空间。每个 \(u\in A\) 是某坐标的拉回，因而 \(A\subset f^\ast C(Y;\mathbf R)\)。反过来，坐标的多项式在 \(Y\) 上分离点且包含常数，故由 Stone–Weierstrass 一致稠密。其拉回都属于子代数 \(A\)，依 \(A\) 闭，任一 \(C(Y)\) 函数的拉回也属于 \(A\)。故两者相等。

**(c)** 直接只取序列的可数坐标，令 \(f(x)=(u_n(x))_n\) 并取 \(Y=f(X)\subset\mathbf R^{\mathbf N}\)。乘积可度量化，像紧，每个 \(u_n\) 是对应投影的拉回，即得所求。

---
