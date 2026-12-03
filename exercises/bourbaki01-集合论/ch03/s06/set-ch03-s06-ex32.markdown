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

---
