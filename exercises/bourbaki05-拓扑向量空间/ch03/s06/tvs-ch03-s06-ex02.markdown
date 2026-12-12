## 题面

设 $\mathbf{E}$ 是一个局部凸空间且为 Baire 空间，$\mathbf{F}$ 是一个局部凸可穷竭空间（习题 1），$(\mathbf{C}_n, p_n, \phi_n)$ 是 $\mathbf{F}$ 的一个穷竭。

**a)** 设 $u$ 是从 $\mathbf{E}$ 到 $\mathbf{F}$ 中的一个线性映射，$\mathbf{W}$ 是 $\mathbf{F}$ 中一个凸的、均衡的且吸收的集。证明：存在一个序列 $(c_k)$ ，使得 $c_k \in \mathbf{C}_k$ ，$c_k = p_k(c_{k+1})$ （对一切 $k \geqslant 0$ ），以及一个整数序列 $(m_k)$ （诸整数 $> 0$ ），使得诸集 $u^{-1}(\phi_k(c_k) \cap m_k\mathbf{W})$ （记作 $\mathbf{M}_k$ ）中的每一个都不是 $\mathbf{E}$ 中的贫集。证明：对每个 $\varepsilon > 0$ ，存在一个数列 $(\nu_k)$ （诸数 $> 0$ ），使得若点列 $(x_k)_{k \geqslant 1}$ （$\mathbf{E}$ 的）满足 $x_k \in \nu_k\mathbf{M}_k$ （对一切 $k \geqslant 1$ ），则级数 $\sum_{k=1}^{\infty} u(x_k)$ 在 $\mathbf{F}$ 中收敛且其和属于 $\varepsilon\mathbf{W}$ 。

**b)** 此外假设 E 可度量化，且 u 在 $E \times F$ 中的图像是闭的。证明：对每个 $\varepsilon > 0$ ，有 $\overline{u^{-1}(\mathbf{W})} \subset (1 + \varepsilon) u^{-1}(\mathbf{W})$ 。（注意：若 $(\mathrm{U}_{k})$ 是 E 中 0 的可数基本邻域系，则对每个 k 存在 E 中 0 的一个凸均衡邻域 $V_{k}$ ，使得 $V_{k} \subset U_{k} \cap v_{k} \overline{M}_{k}$ 。对每一点 $a \in \overline{u^{-1}(\mathbf{W})}$ ，求一个序列 $(x_{k})_{k \geqslant 0}$ ，使得 $x_{0} \in u^{-1}(\mathbf{W})$ ，$x_{k} \in v_{k} M_{k}$ （对 $k \geqslant 1$ ），且 $a - \sum_{j=0}^{k} x_{j} \in V_{k}$ （对一切 $k \geqslant 1$ ），然后应用 a)。

**c)** 由 $b$ ) 推出：若 $E$ 是可度量化 Baire 空间，则从 $E$ 到 $F$ 中的每个图像为闭的线性映射都连续。

## 解答

**a)** 由于每层指标集可数，由 E1) 且 $W$ 吸收，
$$
E=\bigcup_{c\in C_0,\ m\ge1}u^{-1}(\phi_0(c)\cap mW).
$$
Baire 性给出一个非贫集 $M_0$。若已选非贫 $M_k$，用 E2) 将它分为可数个子块 $u^{-1}(\phi_{k+1}(c')\cap m_kW)$ 的并。至少一个子块非贫，选择它作为 $M_{k+1}$，并可取 $m_{k+1}=m_k$。如此得到一条分支及所有所需的非贫集。

若 $W$ 闭，取 E3) 保证收敛的数 $\rho_k$，再选 $0<\nu_k\le\rho_k$，使 $\sum_{k\ge1}\nu_km_k\le\varepsilon$。当 $x_k\in\nu_kM_k$ 时，写 $x_k=\nu_kz_k$。$u(z_k)\in\phi_k(c_k)$，故 E3) 保证 $\sum_k u(x_k)$ 收敛。并且 $u(z_k)\in m_kW$，所以任一部分和都在 $\varepsilon W$ 内，闭性给出极限也在其中。

原题没有规定 $W$ 闭，此时最后一个结论不成立。取 $E=F=\ell^2$、$u$ 恒等，取不连续的实代数线性型 $\ell$，令 $W=\{|\ell|\le1\}$。令各层 $C_k$ 都为正整数，筛映射为恒等，且 $\phi_k(m)=mB$（$B$ 为闭单位球）。这满足 E1)、E2)、E3)，沿分支取可和的系数界即可。任一分支固定一个 $m$，各 $M_k$ 都含 $mB\cap\ker\ell$。给任意正数 $\nu_k$，取 $\|a\|<m\nu_1/2$ 且 $|\ell(a)|>\varepsilon$，这可由 $\ell$ 不连续做到。$\ker\ell$ 稠密，故可依次选 $x_k\in\nu_kmB\cap\ker\ell$，使第 $k$ 步的剩余 $a-\sum_{j=1}^k x_j$ 的范数小于 $\min(m\nu_{k+1}/2,2^{-k})$。这样 $\sum_kx_k=a\notin\varepsilon W$。所以任意 $W$ 时 a) 只能保证和在 $\varepsilon\overline W$ 中。

**b)** 在 $W$ 闭的必要修正下，记 $A=u^{-1}(W)$。由 a) 取 $\nu_k$ 和 $M_k$。$M_k$ 凸均衡且非贫，故其闭包有非空内部并为零邻域。取递减可数零邻域基 $U_k$，并取开零邻域
$$
V_k\subset U_k\cap\nu_k\overline{M_k}.
$$
给定 $a\in\overline A$，先取 $x_0\in A$ 使 $a-x_0\in V_1$。若已令剩余 $r_{k-1}=a-\sum_{j=0}^{k-1}x_j\in V_k$，则 $r_{k-1}\in\nu_k\overline{M_k}$。故可取 $x_k\in\nu_kM_k$ 使 $r_k\in V_{k+1}$。从而 $\sum_{j=0}^k x_j\to a$。由 a)，$\sum_{k\ge1}u(x_k)$ 收敛到某个 $y\in\varepsilon W$。闭图像性质给出 $u(a)=u(x_0)+y\in W+\varepsilon W=(1+\varepsilon)W$。于是 $\overline A\subset(1+\varepsilon)A$。若 $W$ 不闭，a) 所给反例中 $A=W$ 稠密，但 $(1+\varepsilon)W$ 为真子集，也直接否定 b) 的字面版本。

**c)** 对 $F$ 中每个闭凸均衡零邻域 $W$，可应用修正后的 b)。$A$ 凸均衡且吸收 $E$，故 $E=\bigcup_{n\ge1}n\overline A$。由 Baire 性，$\overline A$ 有内点，因凸均衡它是零邻域。取例如 $\varepsilon=1$，b) 给出 $\frac12\overline A\subset A$，所以 $A$ 是零邻域。此类 $W$ 组成 $F$ 的零邻域基，故 $u$ 连续。这一结论不受前两问缺少闭性影响。

---
