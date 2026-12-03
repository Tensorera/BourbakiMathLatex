## 题面

**第 24 题**

结构建筑是指配备了一个子建筑集合 U 的建筑 I，且该集合满足以下条件：

(SB 1) 子建筑 $A \in \mathfrak{U}$ 是公寓。

(SB 2) I 的任意两个室都包含于 U 的至少一个元素中。(SB 3) 每当 $A_{1}, A_{2} \in U$ 且 $A_{1} \cap A_{2}$ 包含一个室时，就存在从 $A_{1}$ 到 $A_{2}$ 的同构，固定 $A_{1} \cap A_{2}$ 的各点。

设 $(\mathbf{I},\mathfrak{U})$ 为一个结构建筑。$\mathfrak{U}$ 的元素称为 $(\mathbf{I},\mathfrak{U})$ 的公寓，或简称为 $\mathbf{I}$ 的公寓。

**a)** 证明 I 的任意两个公寓同构。令 C 为 I 的一个室，A 为包含 C 的 I 的一个公寓。证明存在唯一的 I 的自同态 $\rho$（称为以 C 为中心从 I 到 A 的收缩），使得 $\rho(a)=a$ 对所有 $a\in A$ 成立，并且对任意包含 C 的公寓 $A'$，$\rho$ 在 $A'$ 上的限制是从 $A'$ 到 A 的同构（注意，由 (SB 2) 和习题 15 b)，对任意包含 C 的公寓 $A'$，存在唯一的同构 $\rho_{A'}$ 的 $A'$（固定 C 的所有点））。证明 $\rho^{2}=\rho$，且 $\rho^{-1}(C)=C$。

**b)** 设 A 为 I 的一个公寓，$C_{0}$ 为一个室，F 为包含于 A 中的一个面。令 $(C_{0}, C_{1}, \ldots, C_{n})$ 为满足 $F \subset C_{n}$ 的最短廊。证明 $C_{i} \subset A$ 对 $1 \leqslant i \leqslant n$ 成立（用反证法：若 $C_{i} \subset A$ 而 $C_{i+1} \notin A$，则考虑以异于 $C_{i}$ 且包含 $C_{i} \cap C_{i+1}$ 的 A 的室为中心从 I 到 A 的收缩）。

**c)** 设 A 为 I 的一个公寓，C 为 A 的一个室，F 为 C 的一个面板，C' 为 I 的一个室，$\Gamma = (C_0, \ldots, C_n = C')$ 为满足 $F \subset C_0$ 的最短廊。证明以 C 为中心从 I 到 A 的收缩 $\rho$ 将 $\Gamma$ 变为一个廊

$$
\left(\mathrm{C} _ {0} ^ {\prime}, \dots , \mathrm{C} _ {n} ^ {\prime} = \rho (\mathrm{C} ^ {\prime})\right)
$$

该廊满足 $F \subset C_{0}^{\prime}$ 且长度最短（考虑公寓 $A^{\prime}$，它包含 $C^{\prime}$ 和 F，并应用 b) 以及 $\rho$ 在 $A^{\prime}$ 上的限制是同构这一事实）。

**d)** 设 A 为一个公寓，$C_{1}$ 和 $C_{2}$ 为包含于 A 中的两个不同相邻室，$C'$ 为包含 $C_{1} \cap C_{2}$ 且异于 $C_{1}$ 和 $C_{2}$ 的一个室，$A_{i}'$ 为包含 $C_{i}$ 和 $C'$ 的一个公寓（i = 1, 2）。令 $\varphi_{i}$（分别为 $\psi_{i}$）为从 I 到 A（分别到 $A_{i}'$）且中心为 $C_{i}$（分别为 $C'$）的收缩，并令 $\rho_{i}$ 为 $\varphi_{i} \circ \psi_{i}$ 在 A 上的限制。令 C 为 A 的一个室；证明：若

$$
d (\mathrm{C}, \mathrm{C} _ {1}) \leqslant d (\mathrm{C}, \mathrm{C} _ {2}),
$$

则 $\rho_{1}(a) = a$ 对所有 $a \in \mathbb{C}$ 成立，并且 $d(\mathbb{C}, \mathbb{C}_{1}) < d(\mathbb{C}, \mathbb{C}_{2})$（考虑最短廊 $\Gamma$，其端点为 $\mathbb{C}$ 和 $\mathbb{C}_{1}$，并应用 $c$）以证明 $\rho_{1}(\Gamma)$ 是最短的；然后使用习题 15 b)）。证明：若 $d(\mathbb{C}, \mathbb{C}_{2}) < d(\mathbb{C}, \mathbb{C}_{1})$，则 $\rho_{1}(\mathbb{C}) \neq \mathbb{C}$ 且 $\rho_{1}^{2}(\mathbb{C}) = \rho_{1}(\mathbb{C})$（考虑最短廊 $\Gamma$，其端点为 $\mathbb{C}$ 和 $\mathbb{C}_{2}$，并使用 $c$）以证明 $\rho_{1}(\Gamma)$ 是一个长度最短的廊，其一个端点等于 $\rho_{1}(\mathbb{C})$，另一个端点包含 $\mathbb{C}_{1} \cap \mathbb{C}_{2}$；推出 $d(\mathbb{C}_{1}, \rho_{1}(\mathbb{C}_{1})) \leqslant d(\mathbb{C}_{2}, \rho_{1}(\mathbb{C}_{1}))$。

证明 $\rho_{i}$ 是 A 的一个折叠（习题 19）（证明 $A = \rho_{1}(A) \cup \rho_{2}(A)$，并定义 A 的对合自同构 $\sigma$：置 $\sigma(a) = \rho_{2}(a)$ 当 $a \in \rho_{1}(A)$ 时，置 $\sigma(a) = \rho_{1}(a)$ 当 $a \in \rho_{2}(A)$ 时；证明：若 C 是包含于 $\rho_{1}(A)$ 的一个室，则 $\rho_{1}^{-1}(C) = \{C, \rho_{2}(C)\}$）。

**e)** 设 I 为一个宽敞的结构建筑，也就是说，每个面板至少包含于三个室中。证明存在一个在同构意义下唯一的 Coxeter 系统 (W,S)，使得 I 的公寓同构于与 (W,S) 相关的公寓 $A_{0}$（使用 d) 和习题 19）。令 A 为 I 的一个公寓，$\varphi$ 为从 $A_{0}$ 到 A 的同构。证明 I 存在唯一的、取值于 S 的编号，使得 $\varphi(a)$ 与 a 的类型相同，对所有 $a \in A_{0}$（取 A 的一个室 C，并使用 b) 证明：若 $A'$ 和 $A''$ 是包含 C 的 I 的两个公寓，则 $A'$ 和 $A''$ 上将 C 上确定的编号延拓所得的编号在 $A' \cap A''$ 上一致）。

我们称如此得到的 Coxeter 系统 (W,S) 和编号适配于 I。

证明 a) 中引入的收缩是允许的自同态。证明包含于 I 的一个公寓 A 中的 I 的子集在 I 中凸，当且仅当它在 A 中凸（习题 20）。

$f$）沿用 $e$）的记号，并令 $\mathfrak{A}$ 为从 $\mathbf{A}_0$ 到 I 的各个公寓的允许同构的集合。证明：若 $\varphi, \psi \in \mathfrak{A}$，且 C 是一个室、F 是 I 的一个面，并且二者包含于 $\varphi(\mathbf{A}_0) \cap \psi(\mathbf{A}_0)$，则存在 $w \in W$，使得 $\psi^{-1}(C) = w\varphi^{-1}(C)$ 且 $\psi^{-1}(F) = w\varphi^{-1}(F)$（考虑同构 $\lambda$，它从 $\varphi(\mathbf{A}_0)$ 到 $\psi(\mathbf{A}_0)$，固定 $\varphi(\mathbf{A}_0) \cap \psi(\mathbf{A}_0)$ 的各点，并将习题 21 $b$）应用于自同构 $\psi^{-1} \circ \lambda \circ \varphi^{-1}$ 的 $\mathbf{A}_0$。

## 解答

---
