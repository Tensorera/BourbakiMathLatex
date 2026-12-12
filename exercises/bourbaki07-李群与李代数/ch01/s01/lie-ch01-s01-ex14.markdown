## 题面

**第 14 题** ¶

设 $\mathfrak{a}$ 为一个李代数，$\mathfrak{b}$ 为 $\mathfrak{a}$ 的子代数。连接 $\mathfrak{a}$ 与 $\mathfrak{b}$ 的合成列是一个递减序列 $(\mathfrak{a}_i)_{0\leqslant i\leqslant n}$，其中各项是 $\mathfrak{a}$ 的子代数，满足 $\mathfrak{a}_0 = \mathfrak{a}$、$\mathfrak{a}_n = \mathfrak{b}$，且 $\mathfrak{a}_{i+1}$ 是 $\mathfrak{a}_i$ 的理想，其中 $0\leqslant i < n$。称 $\mathfrak{b}$ 为 $\mathfrak{a}$ 的次不变子代数，当且仅当存在连接 $\mathfrak{a}$ 与 $\mathfrak{b}$ 的合成列。

**(a)** 设 $\mathfrak{b}$ 是 $\mathfrak{a}$ 的次不变子代数，$(\mathfrak{a}_i)_{0\leqslant i\leqslant n}$ 是连接 $\mathfrak{a}$ 与 $\mathfrak{b}$ 的合成列。由练习 13 推出 $[\mathcal{C}^{n+p}\mathfrak{b},\mathfrak{a}]\subset\mathcal{C}^{p}\mathfrak{b}$，注意到当 $[\mathfrak{a}_i,\mathfrak{b}]\subset\mathfrak{a}_{i+1}$ 时 $1\leqslant i<n$。

**(b)** 由 (a) 推出，所有 $\mathcal{C}^{\infty}\mathfrak{b}$（$\mathcal{C}^{p}\mathfrak{b}$）的交 $p = 0,1,2,\ldots$ 是 $\mathfrak{a}$ 的理想。

**(c)** 由 (b) 推出，若 $\mathfrak{c}$ 是 $\mathfrak{a}$ 的次不变子代数且满足 $\mathfrak{c} = \mathcal{D}\mathfrak{c}$，则它是 $\mathfrak{a}$ 的理想。

**(d)** 当 K 是一个域且 $\dim_{K}a<+\infty$ 时，证明所有 $D^{\infty}b$ 的交 $D^{p}b\left(p=0,1,2,\ldots\right)$ 是 a 的理想。（证明此交是 a 的次不变子代数，并应用 (c)。）

## 解答

**(a)** 以 $\mathfrak n_i,\mathfrak m_i$ 表示第 13 题的子模。因为 $\mathfrak b\subseteq\mathfrak a_{j+1}\triangleleft\mathfrak a_j$，每括一次 $\mathfrak b$ 就下降一层，故 $\mathfrak n_{n+1}\subseteq\mathfrak b$。对于 $p\ge1$，再括 $p-1$ 次得 $\mathfrak n_{n+p}\subseteq\mathcal C^p\mathfrak b$。本书的下中心列从 $\mathcal C^1\mathfrak b=\mathfrak b$ 开始，所以 $\mathcal C^{n+p}\mathfrak b=\mathfrak m_{n+p}$，且第 13 题给出
$$
[\mathcal C^{n+p}\mathfrak b,\mathfrak a]
    \subseteq \mathfrak n_{n+p+1}\subseteq \mathcal C^{p+1}\mathfrak b
    \subseteq\mathcal C^p\mathfrak b.
$$
如果在首项之前补记 $\mathcal C^0\mathfrak b=\mathfrak b$，则 $p=0,\ n\ge1$ 时由第 13 题直接得到左式包含于 $\mathfrak n_{n+1}\subseteq\mathfrak b$；$p=n=0$ 时 $\mathfrak a=\mathfrak b$，包含式也成立。

**(b)** 对每个 $p\ge0$，$\mathcal C^\infty\mathfrak b\subseteq\mathcal C^{n+p}\mathfrak b$。括上 $\mathfrak a$ 后使用（a），再对 $p$ 取交，得理想性。

**(c)** $\mathfrak c=[\mathfrak c,\mathfrak c]$ 意味着它的下中心列每一项均为 $\mathfrak c$，故应用（b）。

**(d)** 有限维保证递降的导出列在某项 $\mathfrak d$ 稳定，且 $\mathfrak d=[\mathfrak d,\mathfrak d]$。将导出列至该项接在从 $\mathfrak a$ 到 $\mathfrak b$ 的合成列后，所得仍是一条合成列。对 $\mathfrak d$ 应用（c）即得所求。

---
