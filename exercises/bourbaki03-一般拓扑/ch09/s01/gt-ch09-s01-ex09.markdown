## 题面

a) 设 X 是一个拓扑空间，$\mathcal{G}$ 是它的拓扑，$(f_{\iota})_{\iota \in \mathbb{I}}$ 是 X 到 K = [0, 1] 中的一族映射，它们在拓扑 $\mathcal{G}$ 中连续。设 $\mathcal{G}_0$ 是 X 上使所有 $f_{\iota}$ 都连续的最粗拓扑。证明 $\mathcal{G}_0 = \mathcal{G}$ ，只要诸集 $\overline{f}_{\iota}^{1}([0, a[)$ （其中 $\iota \in I$ 且 $a \in ]0, 1[,$ ）组成的族是 $\mathcal{G}$ 的一个子基（第 I 章，§ 2，第 3 号）。此时空间 X 是可一致化的，并且若它是豪斯多夫的，它就同胚于方体 K $^{\mathbf{I}}$ 的一个子空间。

b) 假设族 $(f_{t})$ 是 X 到 K 中的所有连续映射（关于 C）构成的族。证明：若 Y 是任一紧空间，则每个关于 C 连续的 X 到 Y 中的映射关于 $C_{0}$ 也连续（把 Y 嵌入一个方体）。拓扑 C 是可一致化的，当且仅当 $C_{0} = C$ 。

## 解答

**a)** 由所有 $f_\iota$ 关于 $\mathcal G$ 连续，$\mathcal G_0\subset\mathcal G$。题给子基的每个原像也属于 $\mathcal G_0$，故相等。对角映射 $F=(f_\iota)$ 将方体拓扑拉回为 $\mathcal G$，将方体一致结构拉回即可一致化。若 $X$ Hausdorff，不同点必在某个坐标上区分，否则具有同样的开邻域。故 $F$ 为拓扑嵌入。

**b)** 任意紧 Hausdorff 空间 $Y$ 由其连续 $[0,1]$ 值函数嵌入方体。若 $g:X\to Y$ 关于 $\mathcal G$ 连续，则嵌入后每一坐标都是定义 $\mathcal G_0$ 族的一员，于是 $g$ 关于 $\mathcal G_0$ 连续。若 $\mathcal G$ 可一致化，则对每个点 $x$ 的邻域 $O$，选支配某个基本围域的生成伪度量 $d$（可为有限个的最大值），及 $\epsilon>0$，使 $d(x,y)<\epsilon$ 蕴含 $y\in O$。连续函数 $\min(1,d(x,\cdot)/\epsilon)$ 给出其 $[0,1/2[$ 原像这一 $\mathcal G_0$ 邻域，故 $\mathcal G_0=\mathcal G$。逆命题由方体一致结构的拉回得到。

---
