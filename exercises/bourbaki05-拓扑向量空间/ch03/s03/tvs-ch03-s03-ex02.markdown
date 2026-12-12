## 题面

设 $\mathbf{E}$ 与 $\mathbf{F}$ 是两个 Hausdorff 局部凸空间，$\mathfrak{S}$ 是 $\mathbf{E}$ 的有界子集的一个族。

**a)** 证明：若 F 不只是 0，则 $\mathcal{L}_{\mathfrak{S}}(\mathrm{E};\mathrm{F})$ 为 Hausdorff 的一个必要（且充分）条件是 S 中诸集的并在 E 中是完全的（利用 Hahn-Banach 定理）。

**b)** 假设 $\mathfrak{S}$ 是 E 的一个覆盖。证明：存在从 F 到 $\mathcal{L}_{\mathfrak{S}}(\mathrm{E};\mathrm{F})$ 的一个闭子空间上的同构。由此推出：若 $\mathcal{L}_{\mathfrak{S}}(\mathrm{E};\mathrm{F})$ 拟完备，则 F 必拟完备。

**c)** 假设 $\mathfrak{S}$ 是与 E 相适配有界结构（III, 第 3 页, 定义 4）。要使 $\mathcal{L}_{\mathfrak{S}}(\mathrm{E};\mathrm{F})$ 可度量化，必须且只需 F 可度量化，且有界结构 $\mathfrak{S}$ 具有可数基（III, 第 1 页）。要使 $\mathfrak{S}$ -拓扑在 $\mathcal{L}(\mathrm{E};\mathrm{F})$ 上可由单个范数定义，必须且只需 F 的拓扑可由单个范数定义，且存在一个集 $\mathbf{M} \in \mathfrak{S}$ ，它吸收 $\mathfrak{S}$ 中的每个集。

## 解答

**a)** 该映射空间的零点闭包，正是消灭 $\bigcup\mathfrak S$ 的连续线性映射。若此并的线性张成稠密，只能有零映射，故空间 Hausdorff。若不稠密，由 Hahn–Banach 取非零连续线性型 $\ell$ 消灭该张成，并取 $y\ne0$ 于 $F$。映射 $x\mapsto\ell(x)y$ 非零但在所有控制集上为零，故不是 Hausdorff。

**b)** 假设 $E\ne0$。取 $a\ne0$ 及 $\ell\in E'$ 使 $\ell(a)=1$。映射 $J(y)(x)=\ell(x)y$ 连续，因为每个控制集上 $\ell$ 有界。求值 $u\mapsto u(a)$ 连续，因为 $\mathfrak S$ 覆盖 $E$，且它是 $J$ 的左逆。$u\mapsto J(u(a))$ 是连续投影，其像为闭子空间，因为映射空间由 a) 为 Hausdorff。因此 $F$ 同构于这个闭子空间，拟完备性随之得到。若 $E=0$ 而 $F\ne0$，原句当然有例外。

**c)** 在 $E,F$ 非零且 $\mathfrak S$ 为覆盖有界结构的通常情形，令 $p_{B,q}(u)=\sup_{x\in B}q(u(x))$，其中 $q$ 取 $F$ 的连续半范数。若 $F$ 可度量且 $\mathfrak S$ 有可数基，则这些半范数可从各自的可数族取，故有可数基。Hausdorff 性由覆盖得到。

反过来，若映射空间可度量，b) 给出 $F$ 可度量。把一个可数零邻域基的各项缩成由有限个 $p_{B,q}$ 控制的基本邻域。由适配性可把同一项中的 $B$ 融合为一个 $\mathfrak S$ 中闭凸均衡集 $M_n$。对任意 $B\in\mathfrak S$，固定 $y\in F$ 和 $q$ 使 $q(y)>0$。因为 $p_{B,q}$ 连续，有某项控制它。以 $u(x)=\ell(x)y$（$\ell\in E'$）测试并按齐次性缩放，所得为
$$
\sup_B|\ell|\le C\sup_{M_n}|\ell|\quad\text{对所有 }\ell\in E'.
$$
由 Hahn–Banach 或双极定理，$B\subset C M_n$。正整数倍 $kM_n$ 仍属于 $\mathfrak S$，故构成可数有界基。

若映射空间由单个范数定义，取包含在其单位球内的一个基本零邻域。其对应的有限控制集可合为一个闭凸均衡集 $M\in\mathfrak S$。对每个 $B$ 再用上述秩一测试，得到 $B\subset C_BM$，而 $F$ 由 b) 同构于赋范空间的闭子空间，故可赋以单个定义原拓扑的范数。反过来，若有这样的 $M$ 和 $F$ 的范数，则 $u\mapsto\sup_M\|u(x)\|$ 是定义该拓扑的范数。因为 $M$ 吸收覆盖有界结构的所有集，它的张成包含 $E$。

按字面若「适配」不含覆盖或全性的假设，c) 的充分性还需要 $\bigcup\mathfrak S$ 线性全体稠密，否则拓扑未必 Hausdorff。例如 $E=F=\mathbf R$、$\mathfrak S$ 仅含 $\{0\}$ 及其子集时，右边的条件都成立，但映射空间的拓扑平凡。若 $E,F$ 中任一为零，映射空间恒为零空间，此时关系中的必要条件也应相应剔除。

---
