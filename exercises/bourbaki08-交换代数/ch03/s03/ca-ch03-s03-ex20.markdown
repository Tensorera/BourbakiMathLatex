## 题面

**第 20 题**

设 A 为交换环，m 为 A 的理想；赋予 A m-进拓扑。设 B 为交换拓扑 A-代数（$\S 2$，习题 28）；假设 B 是 Zariski 环；令 n 为 B 的定义理想。证明若 M 是带 m-进拓扑的有限生成 A-模，则在 B-模 $B \otimes_{A} M$ 上，B 上的拓扑与 M 上的 m-进拓扑的张量积就是 n-进拓扑；于是完备张量积 $(\mathbf{B} \otimes_{\mathbf{A}} \mathbf{M})^{\wedge}$ 同构于 $\hat{B} \otimes_{A} M$。

## 解答

令 $L=B\otimes_A M$。张量拓扑的基子模为 $\mathfrak n^iL+\mathfrak m^j L$，因为两种张量像分别给出这两项。$A\to B$ 连续，所以对每个 $i$ 可取 $j$ 使 $\mathfrak m^j B\subseteq\mathfrak n^i$，则该和就是 $\mathfrak n^i L$。又每个和都包含相应的 $\mathfrak n^iL$，故这正是 $\mathfrak n$-进拓扑。$M$ 有限生成使 $L$ 是有限生成 $B$ 模；对 Noether 环 $B$ 的有限模完备化公式给出 $\hat L\simeq\hat B\otimes_B L\simeq\hat B\otimes_A M$，即所求。

---
