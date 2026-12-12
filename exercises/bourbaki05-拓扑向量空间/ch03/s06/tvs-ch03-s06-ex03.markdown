## 题面

证明：Fréchet 空间 $\mathbf{E}$ 是可穷竭的（若 $(\mathbf{U}_k)$ 是构成 $\mathbf{E}$ 中 0 的闭的凸均衡邻域的基本邻域系的一个递减序列，考虑诸集 $(m + 1)\mathrm{U}_k$ （其中 $m$ 与 $k$ 取遍 $\mathbf{N}$ ）的有限交）。

## 解答

取 $E$ 的递减闭凸均衡零邻域基 $U_j$。令 $C_n=\mathbf N^{n+1}$，$p_n$ 删除最后一个分量，并对 $c=(m_0,\ldots,m_n)$ 定义
$$
\phi_n(c)=\bigcap_{j=0}^n(m_j+1)U_j.
$$
各层可数，且 $p_n$ 满射。每个 $U_j$ 吸收，故 $\phi_0$ 覆盖 $E$，而对固定的前 $n+1$ 项，把下一项 $m_{n+1}$ 取遍，子集之并恰为当前交集。由此得 E1)、E2)。

沿任意分支得到一个固定序列 $(m_j)$。选 $\rho_k>0$ 使
$$
\rho_k\max_{0\le j\le k}(m_j+1)\le2^{-k}.
$$
则对 $k\ge j$、$x_k\in\phi_k(c_k)$ 与 $0\le\lambda_k\le\rho_k$，有 $\lambda_k x_k\in2^{-k}U_j$。当起始指标 $m$ 充分大时，任何有限尾部 $\sum_{k=m}^{N}\lambda_k x_k$ 都在 $\left(\sum_{k=m}^\infty2^{-k}\right)U_j$ 中。任取 $j$，这使部分和为 Cauchy 序列，由 Fréchet 空间完备性收敛。故 E3) 成立。

---
