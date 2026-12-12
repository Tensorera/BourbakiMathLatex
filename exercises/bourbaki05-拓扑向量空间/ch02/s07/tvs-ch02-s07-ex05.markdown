## 题面

在实数的有界序列所成的 Banach 空间 $l^{\infty}(\mathbf{N})$ （其中的序列写作 $x = (\xi_n)$ ）中，设 $\mathbf{A}$ 是由不等式 $-1 / n \leqslant \xi_n \leqslant 1$ （对 $n \geqslant 1$ ）与 $-1 \leqslant \xi_0 \leqslant 1$ 所定义的闭凸集。证明：$\mathbf{A}$ 有非空内部，原点是 $\mathbf{A}$ 的一个边界点，且 0 在 $\mathbf{A}$ 中的刻面不是闭的。如果我们给 $\mathbf{A}$ 装备由乘积空间 $\mathbf{R}^{\mathbf{N}}$ 的拓扑诱导的拓扑，证明 $\mathbf{A}$ 是紧的，但 0 在 $\mathbf{A}$ 中的刻面在 $\mathbf{A}$ 中不闭。

## 解答

常值序列 $(1/2,1/2,\ldots)$ 的半径 $1/4$ 的开球包含在 $A$ 中。原点在 $A$，但任意给定小半径 $r>0$，可取某个 $n$ 使 $1/n<r/2$，再只把第 $n$ 坐标改为 $-r/2$，得到球内而不在 $A$ 的点。因此 $0$ 是边界点。

由反向点判据，$x\in F_0$ 恰好是 $x\in A$ 且存在 $\varepsilon>0$ 使 $-\varepsilon x\in A$。这等价于 $\sup_{n\ge1} n(\xi_n)_+<\infty$。必要性由下界 $-\varepsilon\xi_n\ge-1/n$ 得到，充分性则取 $\varepsilon\le1$，再令它足够小以同时满足这些下界。序列 $\xi_0=0$、$\xi_n=1/\sqrt n$（$n\ge1$）属于 $A$ 而不在 $F_0$。它的各有限截断属于 $F_0$，并一致收敛到它，所以 $F_0$ 在范数拓扑下不闭，在乘积拓扑下也不闭。后者拓扑下 $A=[-1,1]\times\prod_{n\ge1}[-1/n,1]$，由乘积紧性为紧集。

---
