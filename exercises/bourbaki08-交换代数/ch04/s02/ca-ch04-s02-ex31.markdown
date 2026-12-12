## 题面

**第 31 题** ¶

(a) 设 A 是 Noether 环，m 是 A 的极大理想，p 是含于 m 的素理想；证明：若 A 对于 m-进拓扑的 Hausdorff 完备化 $\hat{A}$ 是整环，则 p 的符号幂 $p^{(n)}$ 组成的滤子基对于 A 上的 m-进拓扑趋于 0。（化归到 $\mathbf{A}$ 是局部环的情形；设 $q$ 是 $\hat{\mathbf{A}}$ 的素理想，它在 $\mathbf{A}$ 上的迹为 $p$ ，且对所有 $n > 0$ ，设 $c_{n} \notin p$ 使得 $c_{n} p^{(n)} \subset p^{n}$ ；证明 $c_{n} p^{(n)} \hat{\mathbf{A}} \subset q^{(n)}$ 。用习题 29 (e) 及第 III 章，§ 2，第 7 节，命题 8。）

**(b)** 设 A 是 Noether 环，n 是 A 的理想，p 是 $\operatorname{Ass}(A/n)$ 中的极小素理想，$m_{0}$ 与 m 是 A 的两个含 p 的极大理想；设 $A(n)$ 、$A(m_{0})$ 、$A(m)$ 分别表示 A 对于 n-进、$m_{0}$ -进、m-进拓扑的 Hausdorff 完备化。设 z 是 $A(n)$ 的元素，它在 $A(m_{0})$ 中的典范像为零。证明若 $A(m)$ 是整环，则 z 在 $A(m)$ 中的典范像也为零。（取 z 为 A 的元素的序列 $(x_{n})$ 的极限，使得 $x_{n}-x_{m}\in n^{m}$ 对 $n\geqslant m$ 成立，且 $x_{n}\in m_{0}^{n}$ ；推出 $x_{m}$ 属于 $n^{m}$ 对于 $m_{0}$ -进拓扑的闭包；用习题 8 断定 $x_{m}\in p^{(m)}$ 对所有 m 成立，并借助 (a) 完成。）

**(c)** 设 A 是 Zariski 环，r 是 A 的定义理想；设 $\operatorname{Spec}(A)$ 是连通的，且对 A 的每个极大理想 m，A 对于 m-进拓扑的 Hausdorff 完备化 $A(m)$ 是整环。证明 A 对于 r-进拓扑的完备化 $\hat{A}$ 是整环。（证明对 A 的每个极大理想 m，典范同态 $\hat{A} \to A(m)$ 是单射。为此，可设 r 是有限多个素理想的交，这些素理想在 $\operatorname{Ass}(A/r)$ 中极小，设 $r = p_{1} \cap p_{2} \cap \cdots \cap p_{s}$ ；证明关于 $\operatorname{Spec}(A)$ 的假设蕴涵对每个 i 存在极大理想 $m_{i}$ 含 $(p_{1} \cap \cdots \cap p_{i-1}) + p_{i}$ 。用 (b) 证明：若 $z \in \hat{A}$ 在 $A(m)$ 中的典范像为零，且例如 $p_{1} \subset m$ ，则 z 在每个 $A(m_{i})$ 中的典范像为零，再断定 z 在 $A(m')$ 中的典范像为零对 A 的每个极大理想 $m'$ 成立。）

## 解答

**(a)** 先换成 $A_\mathfrak m$，不改变 $\mathfrak m$-进商及完备化。符号幂与这一局部化交换，因为在 $\mathfrak pA_\mathfrak m$ 再局部化就是 $A_\mathfrak p$；而 $\mathfrak m^j$ 本已相对 $A\setminus\mathfrak m$ 饱和，故也可将所求包含收缩回去。于是设 $A$ 局部。完备化 $A\to\hat A$ 忠实平坦，取 $\hat A$ 中收缩为 $\mathfrak p$ 的素理想 $\mathfrak q$。若 $x\in\mathfrak p^{(n)}$，有 $s\notin\mathfrak p$ 使 $s x\in\mathfrak p^n$，故 $s\notin\mathfrak q$ 且 $sx$ 的像在 $\mathfrak q^n$，所以 $x$ 的像在 $\mathfrak q^{(n)}$。由于 $\hat A$ 整，可在 $\hat A_\mathfrak q$ 用 Krull 交定理，得 $\bigcap_n\mathfrak q^{(n)}=0$。这些理想在完备 Noether 局部环中均闭；其交为零，所以由第三章 §3 第 26 题的闭下降列论证，对任一 $j$，某个 $\mathfrak q^{(n)}\subseteq\hat{\mathfrak m}^{\,j}$。收缩后给 $\mathfrak p^{(n)}\subseteq\mathfrak m^j$，所求趋零。

**(b)** 取 $x_k\in A$ 表示 $z$ 模 $\mathfrak n^k$。因其在 $A(\mathfrak m_0)$ 中像为零，且 $\mathfrak n^k\subseteq\mathfrak m_0^k$，可得 $x_k\in\mathfrak m_0^k$。又 $x_j-x_k\in\mathfrak n^k$ 对 $j\ge k$ 成立，所以 $x_k$ 位于 $\mathfrak n^k$ 的 $\mathfrak m_0$-进闭包。$\mathfrak p$ 也是 $\mathfrak n^k$ 上的极小素，其对应的准素分量为 $\mathfrak n^k$ 在 $\mathfrak p$ 处的饱和，包含于 $\mathfrak p^{(k)}$。因 $\mathfrak p+\mathfrak m_0\ne A$，第 8 题说明该分量在闭包公式中保留，于是 $x_k\in\mathfrak p^{(k)}$。由 (a) 这些元素在 $\mathfrak m$-进拓扑趋零，故 $z$ 在 $A(\mathfrak m)$ 的像为零。

**(c)** 仅 $\operatorname{Spec}(A)$ 连通不足。取 $A=S^{-1}\mathbb Z$，$S$ 为与 $6$ 互素的整数，令 $\mathfrak r=6A$。$A$ 是 Noether 半局部整环，谱连通，$\mathfrak r$ 是 Jacobson 根，故是题定 Zariski 环。两个极大理想处的完备化分别为 $\mathbb Z_2,\mathbb Z_3$，都是整环，但 6-进完备化由中国剩余定理为 $\mathbb Z_2\times\mathbb Z_3$，并不整。

题中传播论证在 $V(\mathfrak r)$ 连通时成立。把 $\mathfrak r$ 换成其根（Noether 性使两拓扑相同），设极小素为 $\mathfrak p_i$。有限族闭集 $V(\mathfrak p_i)$ 的相交图连通，否则它们会把 $V(\mathfrak r)$ 分成两个不交的闭开部分。若 $z$ 在某 $A(\mathfrak m)$ 像为零，取 $\mathfrak p_i\subseteq\mathfrak m$；由 (b)，对所有含 $\mathfrak p_i$ 的极大理想，其像均为零。相交图的一条边给同时包含两个极小素的极大理想，故重复 (b) 可沿图传播到所有含任何 $\mathfrak p_i$ 的极大理想，也就是所有极大理想。

若 $z$ 在所有极大理想的完备化中像为零，取表示它模 $\mathfrak r^j$ 的 $x_j\in A$。与 (b) 同样，$x_j$ 在每个 $\mathfrak m$ 的 $\mathfrak m$-进拓扑中属于 $\mathfrak r^j$ 的闭包。局部化到 $A_\mathfrak m$ 再用 Krull 交定理，得 $x_j\in\mathfrak r^j A_\mathfrak m$ 对所有 $\mathfrak m$ 成立，因此 $x_j\in\mathfrak r^j$。任意 $j$ 如此，故 $z=0$，于是各映射 $\hat A\to A(\mathfrak m)$ 单射，得到整环结论。

---
