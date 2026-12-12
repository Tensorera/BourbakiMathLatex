## 题面

\* 设 $G$ 为拓扑群，$\pi$ 为 $G$ 在复希尔伯特空间 $E$ 上的连续酉表示。连续线性映射 $c: G \to E$ 若满足关系式

$$
c (s t) = \pi (s). c (t) + c (s)
$$

（对每个 $s$ 与 $t$ （属于 $\mathbf{G}$ ）），则称为连续 1-上闭链。用 $\mathbf{Z}^{1}(\mathbf{G};\mathbf{E})$ 表示连续 1-上闭链组成的复向量空间。对每个 $a\in\mathbf{E}$ ，映射 $\delta(a):s\mapsto\pi(s)$ . $a-a$ 是连续 1-上闭链，称为 $a$ 的上边缘。用 $\mathbf{B}^{1}(\mathbf{G};\mathbf{E})$ 表示线性映射 $\delta:\mathbf{E}\to\mathbf{Z}^{1}(\mathbf{G};\mathbf{E})$ 的像；令 $\mathbf{H}^{1}(\mathbf{G};\mathbf{E})=\mathbf{Z}^{1}(\mathbf{G};\mathbf{E})/\mathbf{B}^{1}(\mathbf{G};\mathbf{E})$ （«$\mathbf{G}$ 的取值于 $\mathbf{E}'$ 的第一连续上同调群）。

**a)** 证明 $\mathbf{B}^1 (\mathbf{G};\mathbf{E})$ 由连续且有界的 1-上闭链组成。（对每个连续 1-上闭链 $c$ 与每个 $s\in \mathbf{G}$ ，定义一个仿射变换 $\lambda_{s}$ （$\mathbf{E}$ 上的），由 $\lambda_{s}.x = \pi (s).x + c(s)$ ；于是 $\lambda_{st} = \lambda_s.\lambda_t$ 对所有 $s,t$ （$\mathbf{G}$ 中的）成立。设 $\mathbf{K}$ 为 $c(\mathbf{G})$ 的闭凸包；则 $\lambda_s(\mathbf{K}) = \mathbf{K}$ 对所有 $s\in \mathbf{G}$ 成立，且 $\lambda_{s}$ 诱导 $\mathbf{K}$ 到自身的一个等距。若 $c$ 有界，证明 Ryll-Nardzewski 定理适用于 $\lambda_{s}$ ，且若 $\lambda_{s}.a = a$ 对所有 $s\in \mathbf{G}$ 成立，则 $c = -\delta (a).)$

**b)** 若 G 是紧的，证明 $\mathrm{H}^1 (\mathrm{G};\mathrm{E}) = \{0\}$ 。 *

## 解答

连续上闭链只要求 $c$ 是从拓扑群到向量空间的连续映射，题面的“线性”对一般群没有定义。

**a)** 上边缘由表示性质确实满足上闭链方程，且 $\|\delta(a)(s)\|\le2\|a\|$。反过来，令 $\lambda_s x=\pi(s)x+c(s)$，上闭链恒等式给出仿射等距群作用，并使 $c(G)$ 及其闭凸包 $K$ 不变，因为 $\lambda_s c(t)=c(st)$。若 $c$ 有界，$K$ 有界闭凸，在 Hilbert 空间中弱紧。每个 $\lambda_s$ 弱连续，且在范数下等距，因而满足 Ryll–Nardzewski 的等距固定点结论。也可直接在 $K$ 中最小化 $\rho(x)=\sup_{y\in K}\|x-y\|$。中点恒等式给
$$
\rho\big((x+x')/2\big)^2\le[\rho(x)^2+\rho(x')^2]/2-\|x-x'\|^2/4,
$$
使极小化列 Cauchy，并给唯一最小点。$\rho$ 对群不变，故该点 $a$ 固定。于是 $c(s)=a-\pi(s)a=-\delta(a)(s)$。

**b)** 紧群的连续映射 $c$ 有界，由 a) 它是上边缘，故上同调为零。

---
