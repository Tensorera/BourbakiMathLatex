## 题面

**第 7 题**

设 $\mathbf{A}$ 是 Noether 环，$\mathbf{M}$ 是有限生成 A-模，$(\mathfrak{p}_i)_{1\leqslant i\leqslant n}$ 是把 $\operatorname {Ass}(\mathbf{M})$ 的元素按任意次序排列所得的序列。证明存在一条合成列 $(\mathbf{M}_i)_{0\leqslant i\leqslant n}$ （$\mathbf{M}$ 的），使得对 $0\leqslant i\leqslant n - 1$ ，$\mathbf{M}_{i + 1}$ 是一个 $p_i$ -准素子模，位于 $\mathbf{M}_i$ 中（用第 3 节命题 4）。

## 解答

取 $0=\bigcap_{j=1}^nQ_j$ 的既约准素分解，并按给定次序排列，使 $Q_j$ 为 $\mathfrak p_j$-准素。令 $M_0=M$，$M_j=\bigcap_{k\le j}Q_k$。则 $M_{j-1}/M_j$ 嵌入 $M/Q_j$。它非零，因为若 $M_{j-1}\subseteq Q_j$，则删去 $Q_j$ 仍不改变总交，违背既约性。非零子模的伴随素理想只能是 $\mathfrak p_j$，所以 $M_j$ 在 $M_{j-1}$ 中为 $\mathfrak p_j$-准素，按从 $1$ 开始的给定编号得到所求。

---
