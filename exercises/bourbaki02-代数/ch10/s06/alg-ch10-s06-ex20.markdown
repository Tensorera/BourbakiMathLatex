## 题面

设 G 为有限群，M 为 $\mathbf{Z}^{(G)}$ -模。

a) 我们假设 $\mathbf{Z}$ -模 M 是自由的。证明： $\mathbf{Z}^{(G)}$ -模 M 是投射的当且仅当对每个 Sylow 子群 H $\subset$ G， $\mathbf{Z}^{(H)}$ -模 M 都是上同调平凡的。

（为证明该条件是充分的，考虑一个分解 $0 \to R \to L \to M \to 0$ （$\mathbf{Z}^{(G)}$ -模 M 的），其中 L 是自由的；证明 $\mathbf{Z}^{(H)}$ -模 $Q = \operatorname{Hom}_{\mathbf{Z}}(M, N)$ 是上同调平凡的，方法是观察到 $Q/pQ$ 是上同调平凡的并利用习题 19。由习题 17 e) 推出 $H^1(G, Q) = 0$ ，并由此得出 M 是投射的。）

b) 证明以下条件是等价的：

$\alpha)$ $\mathbf{Z}^{(G)}$ -模 M 是上同调平凡的。

β) $\mathbf{Z}^{(G)}$ -模 M 具有有限投射分解。

γ) $\mathbf{Z}^{(G)}$ -模 M 具有长度为 1 的投射分解。

（为证明 $\alpha$ ）蕴含 $\gamma$ )，考虑正合序列 $0 \to R \to L \to M \to 0$ ，其中 $L$ 是自由 $\mathbf{Z}^{(G)}$ -模，并将 $a)$ 应用于 $R$ 。）

c) 我们假设 Z-模 M 是可除的。证明： $\mathbf{Z}^{(G)}$ -模 M 是上同调平凡的当且仅当它是内射的（考虑一个正合序列 $0 \rightarrow M \rightarrow I \rightarrow Q \rightarrow 0$ ，其中 I 是内射 $\mathbf{Z}^{(G)}$ -模，并利用 b) 证明 $\mathbf{Z}^{(G)}$ -模 $\operatorname{Hom}_{\mathbf{Z}}(\mathbf{Q}, \mathbf{M})$ 是上同调平凡的）。

d) 一个 $\mathbf{Z}^{(G)}$ -模是上同调平凡的，当且仅当它具有长度为 1 的内射分解。

## 解答

**(a)** 投射 $\mathbb Z[G]$-模限制到各 $H$ 仍投射，所以由第 18 题上同调平凡。反之，取自由满射 $L\to M$，核为 $R$。列在 $\mathbb Z$ 上分裂，因为 $M$ 自由。选择阿贝尔群截面 $s$，其偏离等变性的函数
$$
c(g)(m)=g s(g^{-1}m)-s(m)
$$
是 $Q=\operatorname{Hom}_{\mathbb Z}(M,R)$（对角作用）值交叉同态。若 $H^1(G,Q)=0$，用 $R$ 值映射修正 $s$ 即得到等变截面。

对 $p$-Sylow 子群 $H$，假设和第 19 题给出 $M/pM$ 是 $k[H]$-自由模（$k=\mathbb F_p$）。$M,R$ 都在 $\mathbb Z$ 上自由，前者的基允许逐个提升任意模 $p$ 的映射，所以
$$
Q/pQ\simeq\operatorname{Hom}_k(M/pM,R/pR).
$$
若 $M/pM=k[H]\otimes_k U$，右侧是函数 $H\to\operatorname{Hom}_k(U,R/pR)$ 的对角作用模，因第 12 题中的函数换元而余诱导。并且 $p$ 在 $Q$ 上单射，故第 19 题再给出 $Q$ 在 $H$ 上上同调平凡。第 17 题的 Sylow 检测给出 $H^1(G,Q)=0$，因此 $M$ 投射。

**(b)** 有限投射分解限制到任意子群后仍是有限投射分解，各项的 Tate 群均零，逐段用长列便得到 $\beta\Rightarrow\alpha$。若 $\alpha$，取 (a) 的自由满射；核 $R$ 是自由阿贝尔群（自由阿贝尔群的子群仍自由），并由长列在每个子群上上同调平凡。由 (a) 得 $R$ 投射，故 $\gamma$。$\gamma$ 显然给出 $\beta$。

**(c)** 内射 $\mathbb Z[G]$-模相对 $\mathbb Z$ 内射，且 $G$ 有限时相对内射等价于相对投射，故上同调平凡。反过来，若 $M$ 可除且上同调平凡，将它嵌入内射模 $I$，记商为 $U$。由长列 $U$ 上同调平凡，由 (b) 有长度一投射分解。应用 $\operatorname{Hom}_{\mathbb Z}(-,M)$ 得短正合列，因为可除阿贝尔群内射。对自由 $\mathbb Z[G]$-模，取这个 Hom 所得的对角作用模是余诱导模（以函数换元同 (a)），所以对投射直因子仍相对内射。长列给出 $\operatorname{Hom}_{\mathbb Z}(U,M)$ 上同调平凡。因 $M$ 阿贝尔群内射，$0\to M\to I\to U\to0$ 在 $\mathbb Z$ 上分裂；与 (a) 相同的交叉同态计算和 $H^1(G,\operatorname{Hom}_{\mathbb Z}(U,M))=0$ 给出 $G$-线性分裂。故 $M$ 为内射模 $I$ 的直因子，亦内射。

**(d)** 取 $M\to I$ 如上。$I$ 限制到 $\mathbb Z$ 仍内射，因为诱导函子正合；故 $I$ 及其商 $I/M$ 可除。若 $M$ 上同调平凡，商亦然，(c) 说明商内射，得到长度一的内射余分解。反之这样的余分解的两项都上同调平凡，长列得 $M$ 上同调平凡。

---
