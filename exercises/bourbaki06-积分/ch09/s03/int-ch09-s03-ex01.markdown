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

**a)** 对任一有限划分，将各个 $m(A_i)\ge0$ 的项并成 $B$，将其余项并成 $C$。则 $\sum_i|m(A_i)|=m(B)-m(C)\le m_+(A)+m_-(A)$。反向，对任一 $B\subset A$ 属于 $\Phi$，有 $-m(A\setminus B)=m(B)-m(A)$，故 $m_-(A)=m_+(A)-m(A)$。而两块划分 $B,A\setminus B$ 的绝对和至少为 $m(B)-m(A\setminus B)=2m(B)-m(A)$。取上确界，即得两边相等，包括上确界无穷的情况。

**b)** 若 $\alpha$，由 a)，$|m|(A)$ 有限。任一被正阶梯函数 $h$ 控制的 $g$，即 $|g|\le h$，均支于 $h$ 的支集 $A\in\Phi$（此处支集指非零点集），且 $|J(g)|\le\|h\|_\infty |m|(A)$，只须把 $g$ 按有限值写为不交块的和。故 $\beta$。若 $\beta$，令 $J^+(h)=\sup_{0\le g\le h}J(g)$ 对 $h\ge0$ 定义。任意 $0\le k\le h_1+h_2$ 都可分为 $\min(k,h_1)$ 与余项，分别受 $h_1,h_2$ 控制；反向可将任意两个这样的次函数相加。故 $J^+$ 在正锥上可加且齐次，线性延拓后 $J^+$ 及 $J^+-J$ 都正。将其限制到特征函数得 $\gamma$。若 $\gamma$，$m=m'-m''$，则对 $B\subset A$ 有 $m(B)\le m'(A)$、$-m(B)\le m''(A)$，故 $\delta$。最后 $\delta$ 直接给出 $|m(B)|\le |m|(A)$，即 $\alpha$。

**c)** 对 不交的 $A,C\in\Phi$，所有属于 $\Phi$ 的 $B\subset A\cup C$ 可分成独立选取的 $B\cap A$ 与 $B\cap C$。由加法及取上确界，得 $m_+(A\cup C)=m_+(A)+m_+(C)$；对 $-m$ 同理。于是 $|m|$ 可加，且 a) 中的补集关系给出 $m=m_+-m_-$。若 $m=m'-m''$ 如题，则 $m(B)\le m'(A)$、$-m(B)\le m''(A)$ 对每个 $B\subset A$ 成立。取上确界得所需两个不等式。

**d)** 若 $A_n\downarrow\varnothing$，令 $D_n=A_n\setminus A_{n+1}$。可数可加性给出 $m(A_n)=\sum_{j\ge n}m(D_j)$，为收敛级数的尾，故趋零。反之，对任一可数不交划分 $A=\bigcup_jA_j\in\Phi$，余集 $A\setminus\bigcup_{j\le n}A_j$ 递减至空，故上述连续性加有限可加性也推出可数可加性。

若 $m$ 可数可加，有限可加的变差给出 $|m|(A)\ge\sum_j|m|(A_j)$（先对有限子族）。反向，对 $A$ 的任一有限划分 $(B_i)$，将每个 $B_i$ 再按 $A_j$ 分割，由
$$
\sum_i|m(B_i)|\le\sum_i\sum_j|m(B_i\cap A_j)|
\le\sum_j|m|(A_j)
$$
并取有限划分的上确界即得反向，故 $|m|$ 可数可加。

---
