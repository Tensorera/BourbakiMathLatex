## 题面

设 K 是特征为 p > 0 的域，E 是 K 的一个扩张；E 是一个高度 $\leqslant 1$ 的、$\mathrm{K}(\mathrm{E}^{p})$ 的 p-根式扩张。E 在 $\mathrm{K}(\mathrm{E}^{p})$ 上的 p-基的基数（参见 V，第 103 页，定理 2）称为 E 在 K 上的不完全度。若 $\mathrm{K}(\mathrm{E}^{p}) = \mathrm{E}$ ，则称 E 在 K 上相对完全；若 E 是完全域，则它在其每个子域上都相对完全。K 的（绝对）不完全度是 K 在其素子域 $F_{p}$ 上的不完全度，亦即 K 的一个（绝对）p-基的基数。

a) 若 B 是 E 的一个 $p$ -基（在 $\mathbf{K}(\mathbf{E}^p)$ 上），证明对每个整数 $k > 0$ ，我们有 $\mathbf{E} = \mathbf{K}(\mathbf{E}^{p^k})(\mathbf{B})$ 。

b) 假设 $\mathbf{E} \subset \mathbf{K}^{p^{-n}}$ 对某个整数 $n > 0$ 成立。证明：要使次数 $[\mathbf{E}:\mathbf{K}]$ 有限，必须而且只需不完全度 $m_0$ —— $\mathbf{E}$ 在 $\mathbf{K}$ 上的 —— 为有限；此时 $m_0$ 是集合 $\mathbf{S}$ （满足 $\mathbf{E} = \mathbf{K}(\mathbf{S})$ ）的最小基数。证明：若 $m_k$ 是 $\mathbf{K}(\mathrm{E}^{p^k})$ 在 $\mathbf{K}$ 上的不完全度，则 $m_{k + 1} \leqslant m_k$ 对所有 $k$ 成立，且若 $f = \sum_{k} m_k$ ，则 $[\mathbf{E}:\mathbf{K}] = p^f$ 。

## 解答

**a)** 由 $E=K(E^p)(B)$ 取 $p^k$ 次幂，有
$$
E^{p^k}=K^{p^k}(E^{p^{k+1}})(B^{p^k}).
$$
因为 $K^{p^k}\subset K$ 且 $B^{p^k}\subset K(B)$，从 $E=K(E^{p^k})(B)$ 即可推出 $E=K(E^{p^{k+1}})(B)$。初始情形是 $p$-基的生成性质。

**b)** 置 $E_k=K(E^{p^k})$。当 $k\ge n$ 时 $E_k=K$，故 a) 给出 $E=K(B)$。若 $B$ 有限，这些元素都是代数元，所以 $[E:K]$ 有限。反过来，若 $[E:K]$ 有限，则 $[E:E_1]=p^{m_0}$ 有限，故 $m_0$ 有限。任一 $K$-生成集合也在 $E_1$ 上生成 $E$，而每个元素在 $E_1$ 上至多贡献一个 $p$ 因子，故至少需要 $m_0$ 个。$B$ 给出了这个数目的生成元。

同样，取 $E_k/E_{k+1}$ 的 $p$-基 $B_k$，从 $E_k=E_{k+1}(B_k)$ 取 $p$ 次幂后伴随 $K$，得 $E_{k+1}=E_{k+2}(B_k^p)$。故 $m_{k+1}\le m_k$。将各层的次数 $[E_k:E_{k+1}]=p^{m_k}$ 连乘即得 $[E:K]=p^{\sum_k m_k}$。

---
