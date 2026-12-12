## 题面

¶ a) 设 J 是波兰空间 $\mathbf{N}^{\mathbf{N}}$（N 赋有离散拓扑），X 是可数型的可度量化空间。试证：对每个可数序数 $\alpha$，存在子集 $\mathbf{G}_{\alpha}$（$\mathbf{J} \times \mathbf{X}$ 的），使得 (i) $\mathbf{G}_{\alpha} \in \mathfrak{G}_{\alpha}$（$\mathbf{J} \times \mathbf{X}$）（习题 4），且 (ii) 对每个子集 $\mathbf{U} \in \mathfrak{G}_{\alpha}(\mathbf{X})$，存在 $z \in \mathbf{J}$ 使 $\mathbf{G}_{\alpha}(z) = \mathbf{U}$。[可用如下的超限归纳进行：空间 J 与 $\mathbf{J}^{\mathbf{N}}$ 同胚，设 $f$ 是 J 到 $\mathbf{J}^{\mathbf{N}}$ 上的同胚，对每个整数 $n$，令 $f_{n} = \mathrm{pr}_{n} \circ f$。若 $(\mathbf{A}_{n})$ 是 X 的包含空集的可数基，取 $\mathbf{G}_{0}$ 使 $\mathbf{G}_{0}(z) = \bigcup_{n} \mathbf{A}_{f_{n}(z)}$（对每个 $z \in \mathbf{J}$）。对每个可数序数 $\alpha$，取 $\mathbf{G}_{\alpha+1}$ 使 $\mathbf{G}_{\alpha+1}(z) = \bigcap_{n} \mathbf{G}_{\alpha}(f_{n}(z))$（若 $\alpha$ 为偶），而 $\mathbf{G}_{\alpha+1}(z) = \bigcup_{n} \mathbf{G}_{\alpha}(f_{n}(z))$（若 $\alpha$ 为奇）。最后，若 $\alpha$ 无前驱且 $(\lambda_{n})$ 是满足 $\alpha = \sup_{n} \lambda_{n}$ 的递增序数序列，取 $\mathbf{G}_{\alpha}$ 使 $\mathbf{G}_{\alpha}(z) = \bigcup_{n} \mathbf{G}_{\lambda_{n}}(f_{n}(z))$。利用 $f_{n}$ 在 J 上连续这一事实。]

b) 特别地取 $\mathbf{X} = \mathbf{J}$。试证集 $\mathrm{pr}_1(\mathbf{G}_\alpha \cap \Delta)$（其中 $\Delta$ 是 $\mathbf{J} \times \mathbf{J}$ 的对角线）属于 $\mathfrak{G}_{\alpha}(\mathbf{J})$ 但不属于 $\mathfrak{F}_{\alpha}(\mathbf{J})$[用反证法，利用 $a$]。

## 解答

**a)** 记 $\pi_n:\mathbf J\to\mathbf J$ 是由 $\mathbf J\simeq\mathbf J^{\mathbb N}$ 给出的坐标映射。秩零时取包含空集的可数开基列 $(A_j)$，令
\[
G_0=\{(z,x):\exists n,\ x\in A_{z(n)}\}.
\]
它开，因为各 $z(n)=j$ 的柱集开，且每个开集都是某组基成员的可数并，故每个开集都出现为截面。基例这里用自然数坐标 $z(n)$，不是 $\mathbf J$ 值坐标 $\pi_n(z)$。

设 $\alpha>0$，选序列 $\beta_n<\alpha$，使任一 $\xi<\alpha$ 都有无穷多 $n$ 满足 $\xi\le\beta_n$。对后继秩可恒取前驱，对极限秩可取递增共尾列。若 $\alpha$ 偶，取
\[
G_\alpha=\bigcup_n\{(z,x):(\pi_n(z),x)\in G_{\beta_n}\};
\]
若 $\alpha$ 奇，改为可数交。由连续逆像保秩（习题 4 e)），确在 $\mathfrak G_\alpha$。任一 $\mathfrak G_\alpha$ 集按定义为相应运算作用于一列低阶集。将它们依次放入互异的足够大秩的坐标中（用同侧单调性），以空集或全空间填补未使用坐标。借助已知普适性可为每个坐标选编码，再利用 $\mathbf J\simeq\mathbf J^{\mathbb N}$ 合成一个 $z$。其截面正是目标集合。这完成超限归纳。

**b)** 令 $D=\{z:(z,z)\in G_\alpha\}$，即题给投影。因对角映射连续，$D\in\mathfrak G_\alpha$。若 $D\in\mathfrak F_\alpha$，则 $D^c\in\mathfrak G_\alpha$。由普适性取 $z$ 使 $G_\alpha(z)=D^c$。于是 $z\in D$ 当且仅当 $(z,z)\in G_\alpha$，当且仅当 $z\in D^c$，矛盾。

---
