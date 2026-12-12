## 题面

设 $\mathbf{E}$ 是一个拓扑向量空间且是 Baire 空间，$\mathbf{F}$ 是一个拓扑向量空间。

**a)** 证明：若一个子集 $\mathrm{H}$ （$\mathcal{L}(\mathrm{E};\mathrm{F})$ 的）对简单收敛拓扑有界，则 $\mathrm{H}$ 等度连续（对 0 的每个闭邻域 $\mathrm{V}$ （$\mathrm{F}$ 中），考虑诸集 $\mathbf{M}_n = \bigcap_{u\in \mathrm{H}}u^{-1}(n\mathrm{V})$ ）。

**b)** 证明：若 $\mathcal{L}(\mathrm{E},\mathrm{F})$ 的子集 H 不等度连续，则所有 $x\in E$ （使 $\mathrm{H}(x)$ 在 F 中不有界）组成的集是一个第一纲集的余集。由此推出：若 $(\mathrm{H}_{n})$ 是 $\mathcal{L}(\mathrm{E};\mathrm{F})$ 的不等度连续子集的序列，则存在 $x\in E$ ，使得诸集 $\mathrm{H}_{n}(x)$ 中没有一个在 F 中有界（« 奇点凝聚原理 »）。

## 解答

**a)** 给定 $F$ 中零邻域 $W$，取闭均衡零邻域 $V$ 使 $V-V\subset W$。令 $M_n=\bigcap_{u\in H}u^{-1}(nV)$，它闭。简单有界性表示每个 $H(x)$ 有界，故 $E=\bigcup_{n\ge1}M_n$。由 Baire 性某个 $M_n$ 有内点，于是 $M_n-M_n$ 包含零邻域。对这个差集有 $u(M_n-M_n)\subset n(V-V)$ 对所有 $u$ 成立，缩小 $n$ 倍得到所需的共同零邻域。

**b)** 若 $H$ 非等度连续，选 $W$ 使不存在 $U\ni0$ 满足 $H(U)\subset W$，并如上选 $V$。同一论证说明所有 $M_n$ 均闭且无内点。若 $H(x)$ 有界，则 $x$ 必落在某个 $M_n$，故这类 $x$ 形成第一纲集。其补集就是所求。对可数个 $H_n$，所有相应例外集之并仍是第一纲，不能覆盖非空 Baire 空间 $E$，故得到同时使各组无界的 $x$。

---
