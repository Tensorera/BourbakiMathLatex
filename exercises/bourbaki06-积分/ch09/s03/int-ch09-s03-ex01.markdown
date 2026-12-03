## 题面

设 $\mathbf{E}$ 为一个集合，$\Phi$ 为 $\mathbf{E}$ 的子集所成的一个集环，$m$ 为定义在 $\Phi$ 上的一个可加集函数。用 $\mathcal{E}(\Phi)$ 表示实 $\Phi$ -阶梯函数在 $\mathbf{E}$ 上所成的向量空间，并用 $J$ 表示 $\mathcal{E}(\Phi)$ 上满足 $J(\varphi_{\mathbf{A}}) = m(\mathbf{A})$（对所有 $A \in \Phi$）的线性形式。

**a)** 对每个 $\mathbf{A} \in \Phi$，置

$$
m _ {+} (\mathrm{A}) = \sup _ {\mathrm{B} \in \Phi , \mathrm{B} \subset \mathrm{A}} m (\mathrm{B}) \quad \text { and } \quad m _ {-} (\mathrm{A}) = \sup _ {\mathrm{B} \in \Phi , \mathrm{B} \subset \mathrm{A}} (- m (\mathrm{B})).
$$

证明 $|m|(\mathbf{A}) = m_{+}(\mathbf{A}) + m_{-}(\mathbf{A})$ 是形如 $\sum_{i=1}^{p}|m(\mathbf{A}_i)|$ 的数所成集合的上确界（对所有有限划分 $(\mathbf{A}_i)_{1\leqslant i\leqslant p}$（把 A 划分成属于 $\Phi$ 的集合））。

**b)** 称 $m$ 是相对有界的，如果形如 $m(\mathbf{B})$（其中 $\mathbf{B} \in \Phi$，$\mathbf{B} \subset \mathbf{A}$）的数所成的集合对任何集合 $\mathbf{A} \in \Phi$ 都是有界的。证明下列条件等价：$\alpha)$ $m$ 相对有界；$\beta)$ 线性形式 $J$ 在 Riesz 空间 $\mathcal{E}(\Phi)$ 上相对有界；$\gamma)$ $m$ 是 $\Phi$ 上两个正可加集函数之差；$\delta)$ $|m|(\mathbf{A})$ 对所有 $\mathbf{A} \in \Phi$ 有限（按 $\alpha) \Rightarrow \beta) \Rightarrow \gamma) \Rightarrow \delta) \Rightarrow \alpha)$ 循环论证）。

**c)** 假设 $m$ 相对有界。证明集函数 $|m|$、$m_{+}$ 与 $m_{-}$ 都是可加的，且 $m = m_{+} - m_{-}$（利用 Ch. II, §2, No. 2 的 Th. 1）。此外，若 $m'$ 与 $m''$ 是 $\Phi$ 上满足 $m = m' - m''$ 的可加正集函数，则 $m' \geqslant m_{+}$ 且 $m'' \geqslant m_{-}$。

$d)$ 称 $m$ 是可数可加的，如果 $m(A) = \sum_{n\geqslant 1}m(A_n)$ 对每个可数

划分 $(\mathbf{A}_n)_{n\geqslant 1}$（把集合 $\mathbf{A}\in \Phi$ 划分成属于 $\Phi$ 的集合）都成立。证明这一条件意味着：$\lim_{n\to \infty}m(\mathbf{A}_n) = 0$ 对每个递减序列 $(\mathbf{A}_n)_{n\geqslant 1}$（由 $\Phi$ 的元素组成、满足 $\bigcap_{n\geqslant 1}\mathbf{A}_n = \emptyset$）成立。若 $m$ 可数可加，证明 $|m|$ 也可数可加。

## 解答

---
