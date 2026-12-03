## 题面

除非另有说明，以下的希尔伯特空间均假定为复空间。

设 E 为复希尔伯特空间。设 u 与 v 为 E 上的部分自伴算子，使 $u + v$ 自伴。

**a)** 对 $t \in \mathbf{R}^*$ ，令 $v(t) = t^{-1}(e^{itu}e^{itv} - e^{it(u + v)}) \in \mathcal{L}(\mathrm{E})$ ，并用 $w(t)$ 表示 $v(t)$ 到希尔伯特空间 $\mathrm{E}_{u + v}$ 的限制。用 B 表示连续线性映射 $w(t)$ 组成的集。集 B 在巴拿赫空间 $\mathcal{L}(\mathrm{E}_{u + v},\mathrm{E})$ 中有界。（利用巴拿赫–斯坦豪斯定理。）

**b)** 我们有 $w(t) \to 0$ （当 $t \to 0$ ，在 $R^{*}$ 中），收敛是在赋有紧收敛拓扑的空间 $\mathcal{L}(\mathrm{E}_{u+v},\mathrm{E})$ 中取的。

**c)** 设 $x\in \mathrm{E}_{u + v}$ 。我们有

$$
\lim _ {n \to + \infty} (e ^ {i t u / n} e ^ {i t v / n}) ^ {n} x = e ^ {i t (u + v)} x.
$$

对 $n\in \mathbf{N}$ ，记

$$
\begin{array}{l} (e ^ {i t u / n} e ^ {i t v / n}) ^ {n} - e ^ {i t (u + v)} = \\ \sum_ {i = 0} ^ {n - 1} (e ^ {i t u / n} e ^ {i t v / n}) ^ {k} \Big (e ^ {i t u / n} e ^ {i t v / n} - e ^ {i t (u + v) / n} \Big) (e ^ {i t (u + v) / n}) ^ {n - 1 - i} \end{array}
$$

并把上一问题的结果应用于映射 $t \mapsto e^{it(u+v)}x$ （从 $[-1,1]$ 到 $E_{u+v}$ ）的紧像。

## 解答

写 $A=u+v$。$\operatorname{dom}A=\operatorname{dom}u\cap\operatorname{dom}v$，并以图范数赋予 $E_A$ 拓扑。

**(a)** 谱演算给出，对于每个自伴 $H$ 和 $x\in\operatorname{dom}H$，$\|(e^{itH}-1)x\|\le |t|\,\|Hx\|$。因此对固定 $x\in E_A$，
$$
\|w(t)x\|\le \|ux\|+\|vx\|+\|Ax\|,
$$
这是与 $t$ 无关的界。每个固定 $t\ne0$ 的 $w(t)$ 本身有界，因为是有界算子的限制。$E_A$ 完备，所以一致有界原理给出所求算子范数一致界。

**(b)** 对 $x\in E_A$，在零点对三组求导：写
$$
(e^{itu}e^{itv}-1)x=e^{itu}(e^{itv}-1)x+(e^{itu}-1)x,
$$
则除以 $t$ 后收敛到 $ivx+iux=iAx$，也就是 $(e^{itA}-1)x/t$ 的极限。故 $w(t)x\to0$。一致算子范数界与任意紧集的有限网逼近说明收敛在紧集上一致。

**(c)** 固定 $t\ne0$，写 $h=t/n$、$B=e^{ihu}e^{ihv}$、$C=e^{ihA}$。非交换的望远镜恒等式为 $B^n-C^n=\sum_{j=0}^{n-1}B^j(B-C)C^{n-1-j}$。$B$ 酉，且 $B-C=h w(h)$ 在 $E_A$ 上成立。集合 $\{e^{isA}x:|s|\le |t|\}$ 在图范数下紧，因为 $e^{isA}Ax=Ae^{isA}x$ 且两组向量都连续。于是 (b) 给出
$$
\|(B^n-C^n)x\|\le |t|\sup_{|s|\le|t|}\|w(t/n)e^{isA}x\|\longrightarrow0.
$$
$t=0$ 时恒等。由于 $E_A$ 在 $E$ 中稠密且各算子范数为一，结论也延拓至全空间。

---
