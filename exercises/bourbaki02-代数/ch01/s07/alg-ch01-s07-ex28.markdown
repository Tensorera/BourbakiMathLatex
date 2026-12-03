## 题面

我们保留前一练习的记号。

(a) 设 $\mathbf{N}$ 为 $\mathbf{A}$ 的一个子群。假设对所有 $i \in \mathbf{I}$ ，群 $\mathbf{N}$ 在 $\mathbf{G}_i$ 中正规。证明 $\mathbf{N}$ 在 $\mathbf{G} = \times_{\mathbf{A}} \mathbf{G}_i$ 中正规，且 $\times_{\mathbf{A/N}} \mathbf{G}_i / \mathbf{N}$ 到 $\mathbf{G}/\mathbf{N}$ 中的典范同态是一个同构。

(b) 对于所有 $i \in \mathbf{I}$ ，设 $\mathbf{H}_i$ 为 $\mathbf{G}_i$ 的一个子群，并设 $\mathbf{B}$ 为 $\mathbf{A}$ 的一个子群。假设 $\mathbf{H}_i \cap \mathbf{A} = \mathbf{B}$ 对所有 $i$ 成立。证明 $\star_B \mathbf{H}_i$ 到 $\mathbf{G}$ 中的典范同态是单射；其像是 $\mathbf{G}$ 的由诸 $\mathbf{H}_i$ 生成的子群。

## 解答

**(a)** 各 $G_i$ 都正规化 $N$，而它们生成 $G$，故 $N\trianglelefteq G$。设 $P$ 是 $G_i/N$ 沿 $A/N$ 的融合积。各 $G_i/N\to G/N$ 在 $A/N$ 上一致，故得到 $P\to G/N$。反向，各 $G_i\to G_i/N\to P$ 在 $A$ 上一致，给出 $G\to P$，它杀掉 $N$，从而降为 $G/N\to P$。两复合在相应的因子群像上是恒等，故互为逆。

**(b)** 各 $H_i\to G$ 在 $B$ 上一致，给出所述同态。其源的任一非单位元若在 $B$ 内，像在 $A$ 中仍非单位元；否则可用融合积正常形写成 $b h_1\cdots h_m$，其中 $m>0$，$h_j\in H_{i_j}\setminus B$，相邻指标不同。由 $H_i\cap A=B$，每个 $h_j$ 都在 $G_{i_j}\setminus A$ 中。这样的字在 $G$ 的正常形下长度仍为 $m$，故其像非单位元。这给出单射性，像正是各 $H_i$ 的像生成的子群。

---
