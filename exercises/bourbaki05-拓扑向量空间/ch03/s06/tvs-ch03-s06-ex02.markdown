## 题面

设 $\mathbf{E}$ 是一个局部凸空间且为 Baire 空间，$\mathbf{F}$ 是一个局部凸可穷竭空间（习题 1），$(\mathbf{C}_n, p_n, \phi_n)$ 是 $\mathbf{F}$ 的一个穷竭。

**a)** 设 $u$ 是从 $\mathbf{E}$ 到 $\mathbf{F}$ 中的一个线性映射，$\mathbf{W}$ 是 $\mathbf{F}$ 中一个凸的、均衡的且吸收的集。证明：存在一个序列 $(c_k)$ ，使得 $c_k \in \mathbf{C}_k$ ，$c_k = p_k(c_{k+1})$ （对一切 $k \geqslant 0$ ），以及一个整数序列 $(m_k)$ （诸整数 $> 0$ ），使得诸集 $u^{-1}(\phi_k(c_k) \cap m_k\mathbf{W})$ （记作 $\mathbf{M}_k$ ）中的每一个都不是 $\mathbf{E}$ 中的贫集。证明：对每个 $\varepsilon > 0$ ，存在一个数列 $(\nu_k)$ （诸数 $> 0$ ），使得若点列 $(x_k)_{k \geqslant 1}$ （$\mathbf{E}$ 的）满足 $x_k \in \nu_k\mathbf{M}_k$ （对一切 $k \geqslant 1$ ），则级数 $\sum_{k=1}^{\infty} u(x_k)$ 在 $\mathbf{F}$ 中收敛且其和属于 $\varepsilon\mathbf{W}$ 。

**b)** 此外假设 E 可度量化，且 u 在 $E \times F$ 中的图像是闭的。证明：对每个 $\varepsilon > 0$ ，有 $\overline{u^{-1}(\mathbf{W})} \subset (1 + \varepsilon) u^{-1}(\mathbf{W})$ 。（注意：若 $(\mathrm{U}_{k})$ 是 E 中 0 的可数基本邻域系，则对每个 k 存在 E 中 0 的一个凸均衡邻域 $V_{k}$ ，使得 $V_{k} \subset U_{k} \cap v_{k} \overline{M}_{k}$ 。对每一点 $a \in \overline{u^{-1}(\mathbf{W})}$ ，求一个序列 $(x_{k})_{k \geqslant 0}$ ，使得 $x_{0} \in u^{-1}(\mathbf{W})$ ，$x_{k} \in v_{k} M_{k}$ （对 $k \geqslant 1$ ），且 $a - \sum_{j=0}^{k} x_{j} \in V_{k}$ （对一切 $k \geqslant 1$ ），然后应用 a)。

**c)** 由 $b$ ) 推出：若 $E$ 是可度量化 Baire 空间，则从 $E$ 到 $F$ 中的每个图像为闭的线性映射都连续。

## 解答

---
