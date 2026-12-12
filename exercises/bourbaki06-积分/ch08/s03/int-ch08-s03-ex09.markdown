## 题面

**a)** 设 G 为局部紧群，B 为 $\mathcal{M}(\mathbf{G})$ 的一个有界子集，C 为 $\mathcal{C}'(\mathbf{G})$ 的一个等度连续子集；证明：若 $\mathcal{C}'(\mathbf{G})$ 赋有弱拓扑 $\sigma(\mathcal{C}'(\mathbf{G}), \mathcal{C}(\mathbf{G}))$ ，且 $\mathcal{M}(\mathbf{G})$ 赋有淡拓扑 $\sigma(\mathcal{M}(\mathbf{G}), \mathcal{K}(\mathbf{G}))$ ，则映射 $(\mu, \nu) \mapsto \mu * \nu$ （B × C 到 $\mathcal{M}(\mathbf{G})$ 中的）是连续的。（注意所有测度 $\nu \in \mathbf{C}$ 的支集都在一个公共紧集内，并利用 Ch. III, §4, No. 3 中 Prop. 6 后的注。）

**b)** 若在 $\mathcal{M}^1 (\mathbf{R})$ 中令 $\mu_n = \varepsilon_n$ ，$\nu_{n} = \varepsilon_{-n}$ ，则序列 $(\mu_n)$ 与 $(\nu_{n})$ 对于弱拓扑 $\sigma (\mathcal{M}^1 (\mathbf{R}),\overline{\mathcal{K}(\mathbf{R})})$ 淡地趋于 0，但序列 $(\mu_n*\nu_n)$ 对于淡拓扑不趋于 0。

## 解答

**a)** 对 $\nu\in C$，支集都在同一紧集 $L$，且总变差有统一上界 $D$。固定 $f\in\mathcal K(G)$，令 $K=\operatorname{supp}f\,L^{-1}$。取 $\phi,\psi\in\mathcal K_+(G)$ 分别在 $K,L$ 上为 $1$，且取值至多为 $1$。对积分可把核 $f(st)$ 换为 $\phi(s)\psi(t)f(st)$。在 $\operatorname{supp}\phi\times\operatorname{supp}\psi$ 上，用 Stone–Weierstrass 把 $f(st)$ 一致近似为有限个分离变量乘积之和；各因子的连续函数可取为紧支承函数的限制。再乘以截断函数，得到整个核的一致近似，误差对 $B\times C$ 一致小，因为 $|\mu|(\operatorname{supp}\phi)$ 由淡有界性一致受限，且 $|\nu|(G)\le D$。每个分离变量项的积分为 $\mu(u)\nu(v)$，在所赋拓扑下连续。取一致极限即得结论。

**b)** 对每个无穷远处趋零的测试函数 $f$，有 $f(n),f(-n)\to0$。但 $\mu_n*\nu_n=\varepsilon_0$ 对所有 $n$ 成立，故不淡趋于零。

---
