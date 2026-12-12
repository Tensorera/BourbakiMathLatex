## 题面

设 X 是一个拓扑空间，C 是 X 的拓扑，$(f_{t})$ 是 X 上伪度量的一个饱和族（第 2 号），U 是由族 $(f_{t})$ 定义的一致结构。

a) 由 $\mathcal{U}$ 诱导的拓扑粗于 $\mathfrak{C}$ ，当且仅当诸 $f_{t}$ 在 $\mathbf{X} \times \mathbf{X}$ 上连续（关于拓扑 $\mathfrak{C}$ 与其自身的乘积）。

b) 由 $\mathcal{U}$ 诱导的拓扑细于 $\mathcal{C}$ ，当且仅当对每个 $x_0 \in \mathbf{X}$ 与每个邻域 $\mathbf{V}$ ——它包围 $x_0$ （按拓扑 $\mathcal{C}$ ）——，存在一个指标 $\iota$ 与一个实数 $a > 0$ ，使得 $f_{\iota}(x_0, x) \geqslant a$ 对所有 $x \in \mathbb{C}\mathbf{V}$ 成立 。

## 解答

**a)** 每个 $f_t$ 关于自身伪度量拓扑的乘积连续，因为
\[
|f_t(x,y)-f_t(x',y')|\le f_t(x,x')+f_t(y,y').
\]
若一致拓扑粗于 $\mathfrak C$，因此每个 $f_t$ 关于 $\mathfrak C\times\mathfrak C$ 连续。反之，若这些函数连续，则对固定 $x_0$，每个 $f_t$-开球以 $\mathfrak C$ 为开。它们的有限交给出一致拓扑的邻域基，故此拓扑粗于 $\mathfrak C$。

**b)** 饱和性保证对任一有限球交，可用族中单个伪度量的正半径球细化，故单球已构成邻域基。要求每个 $\mathfrak C$-邻域 $V$ 中含有这种球 $\{x:f_{\iota}(x_0,x)<a\}$，恰是要求所有 $\mathfrak C$-邻域也为一致拓扑中的邻域。这与题给不等式等价。

---
