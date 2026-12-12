## 题面

¶ * 设 $(\mathbf{M}_n)$ , $(\mathbf{P}_n)$ 为两个两两不相交的有限集序列（并非全为空集），以有理整数集Z为指标集。设 $\alpha_n = \text{Card}(\mathbf{M}_n)$ , $\beta_n = \text{Card}(\mathbf{P}_n)$ 。假设存在一个整数k > 0，使得对每个 $n \in \mathbf{Z}$ 以及每个整数 $l \geqslant 1$ 我们拥有

$$
\begin{array}{l} \alpha_ {n} + \alpha_ {n + 1} + \dots + \alpha_ {n + l} \leqslant \beta_ {n - k} + \beta_ {n - k + 1} + \dots + \beta_ {n + l + k}, \\ \beta_ {n} + \beta_ {n + 1} + \dots + \beta_ {n + l} \leqslant \alpha_ {n - k} + \alpha_ {n - k + 1} + \dots + \alpha_ {n + l + k}. \end{array}
$$

让 $\mathbf{M}$ 为该族的并集 $(\mathbf{M}_n)$ 并令 $\mathbf{P}$ 为该族的并集 $(\mathbf{P}_n)$ 。证明存在一个双射 $\varphi$ ，从 $\mathbf{M}$ 到 $\mathbf{P}$ 上，使得

$$
\varphi \left(\mathrm{M} _ {n}\right) \subset \bigcup_ {i = n - k - 1} ^ {n + k + 1} \mathrm{P} _ {i} \quad \text { 且 } \quad \varphi^ {- 1} \left(\mathrm{P} _ {n}\right) \subset \bigcup_ {i = n - k - 1} ^ {n + k + 1} \mathrm{M} _ {i}
$$

对于每一个 $n \in \mathbf{Z}$ 。（在每个 $\mathbf{M}_n$ （相应地， $P_n$ ）上考虑一个全序）并取 $\mathbf{M}$ （相应地， $P$ ）为（§1，习题3的意义下的）族 $(\mathbf{M}_n)_{n \in \mathbf{Z}}$ （相应地， $(\mathbf{P}_n)_{n \in \mathbf{Z}}$ ）的序数和。如果 $n_0$ 是一个指标，使得 $\mathbf{M}_{n_0} \neq \emptyset$ ，考虑从 $\mathbf{M}$ 到 $P$ 上的以下同构，它们将最小元素 $n_0 + k$

的 $M_{n_{0}}$ 变为 $\bigcup_{j=n_{0}-k} P_{j}$ 的元素之一，并证明这些同构之一满足所需条件。设 $\delta$ 是这些数中最小的

$$
\begin{array}{l} \beta_ {n - k} + \beta_ {n - k + 1} + \dots + \beta_ {n + l + k} - (\alpha_ {n} + \alpha_ {n + 1} + \dots + \alpha_ {n + l}), \\ \alpha_ {n - k} + \alpha_ {n - k + 1} + \dots + \alpha_ {n + l + k} - (\beta_ {n} + \beta_ {n + 1} + \dots + \beta_ {n + l}) \end{array}
$$

对于所有 $n \in Z$ 以及所有 $l \geqslant 1$ 。如果 $n \in Z$ 并且 $l \geqslant 1$ 使得，例如， $\beta_{n-k} + \beta_{n-k+1} + \cdots + \beta_{n+l+k} = \delta + \alpha_n + \alpha_{n+1} + \cdots + \alpha_{n+l}$ ，我们可以取 $\varphi$ ，使得 $P_{n-k}$ 的最小元素是 $\varphi$ 对 $M_n$ 的最小元素所取的像.

## 解答

令 $R=k+1$，构造二分图，左点为 $M$、右点为 $P$，仅当块指标之差的绝对值至多 $R$ 时相连。先证明任一有限左点集 $U$ 的邻集大小至少 $|U|$。记它所用的有限指标集为 $I$。将 $\bigcup_{i\in I}[i-R,i+R]$ 分成不相交的整数区间连通分量。对一分量，设生成它的指标首末为 $a,b$，则该分量为 $[a-R,b+R]$，其中所数的左点至多为 $\sum_{i=a}^b\alpha_i$。若 $b>a$，题设给出此数不大于 $\sum_{j=a-k}^{b+k}\beta_j$，从而不大于此分量的右点数。若 $a=b$，用题设于 $[a,a+1]$，得
\[
\alpha_a\le \alpha_a+\alpha_{a+1}\le\sum_{j=a-k}^{a+k+1}\beta_j,
\]
这仍不超过该分量的右点数。分量之间右点不重复，求和即给出 Hall 条件。交换 $M,P$ 同理。

每点的邻集有限，因为涉及有限多个有限块。故可从有限 Hall 推出覆盖 $M$ 的匹配：若 $M$ 无限，将其枚举成序列，每个有限初段都有合法的单射匹配。以这些初段的合法匹配为结点，取限制作父结点，得到有限分支且有任意高层的树，故有一条无限分支。有限情形直接用 Hall。对 $P$ 同理，从而得均沿图边的单射 $f:M\to P$、$g:P\to M$。在 Cantor–Bernstein 的构造中，令 $M_0=M\setminus g(P)$，$M_*=\bigcup_{n\ge0}(gf)^n(M_0)$。在 $M_*$ 上取 $f$，在其外取 $g^{-1}$，所得双射始终沿图的一条边，因此恰满足两个位移界。

还可得到提示中的保序同构。先给每个块任取全序，再按块指标排序。若两对匹配交叉，即左指标 $i_1\le i_2$ 的两个点匹配到右指标 $j_1\ge j_2$ 的倒序点，把匹配调换后仍合法：由原有两条边可知 $i_1-R\le j_2\le i_1+R$ 与 $i_2-R\le j_1\le i_2+R$。故在任一有限左点子集上，可将已有双射的像排序，仍保持整张图上的双射及位移界。逐次扩大有限子集，在左右两侧的伙伴选择上取对角子序列（每个点只有有限个可能伙伴）。极限的双方伙伴选择彼此相逆，且任一对左点最终都已排序，所以极限是合法的保序双射。

---
