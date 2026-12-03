## 题面

设 A 是一个交换环，并设 E 是一个 A-模。设 $\mathcal{E}$ 表示（无算子的）阿贝尔群 E 的自同态环 $\operatorname{End}_{\mathbf{z}}(\mathbf{E})$ ；对每个子环 $\mathbf{B} \subset \mathcal{E}$ ，设 $\mathbf{B}'$ 表示 B 在 $\mathcal{E}$ 中的中心化子（即 $\mathcal{E}$ 中由与 B 的每个元素都可交换的元素组成的子环）。

a) 设 $A_{0}$ 为 E 的由位似变换 $x \mapsto \lambda x (\lambda \in A)$ 组成的子环；若 a 是 E 的零化理想，则已知 $A_{0}$ 同构于 A/a，且它在 E 中的中心化子 $A_{0}^{\prime}$ 是 E 作为 A-模的自同态环 $\operatorname{End}_{\mathbf{A}}(\mathbf{E})$ 。证明中心化子 $A_{0}^{\prime\prime}$ （$A_{0}^{\prime}$ 的中心化子）是交换的，且其中心化子 $A_{0}^{\prime\prime\prime}$ 等于 $A_{0}^{\prime}$ （注意 $A_{0} \subset A_{0}^{\prime}$ ）。

b) 如果子模 F 是 E 的一个直因子，证明 $u(F) \subset F$ 对所有 $u \in A_{0}''$ （考虑由 E 分解为 F 与另一个子模的直和所得到的从 E 到 F 的投影）。

c) 假设 E 是循环子模的一个族 $(F_{i})$ 的直和。若 $u \in A_{0}''$ ，证明对每个指标 i，存在元素 $\alpha_{i} \in A$ ，使得 $u(x) = \alpha_{i}x$ 对所有 $x \in F_{i}$ 成立（利用 b））。

d) 假设 E 是循环子模的一个序列 $(\mathrm{E}_{n})$ （有限或无限）的直和，使得：若 $b_{n}$ 表示 $E_{n}$ 的零化理想，则序列 $(\mathfrak{b}_{n})$ 是递增的。证明 $A_{0}^{\prime\prime}=A_{0}$ （利用 c)，以及对每个指标 i\textgreater1 存在一个自同态 $v_{i}\in A_{0}^{\prime}$ 把 $E_{i-1}$ 映入 $E_{i}$ 这一事实。）

将此应用于 A 为主理想整环且 E 为有限生成 A-模的情形。

## 解答

a) $A_0$ 交换，故 $A_0\subseteq A_0'$，从而 $A_0''\subseteq A_0'$；这说明 $A_0''$ 交换。又 $A_0\subseteq A_0''$ 蕴含 $A_0^{\prime\prime\prime}\subseteq A_0'$，反包含由中心化定义直接成立。

b) $u$ 与向 $F$ 的 $A$-线性投影 $p$ 交换。若 $x\in F$，则 $u(x)=up(x)=pu(x)\in F$。

c) 取 $F_i$ 的生成元 $x_i$，由 b) 得 $u(x_i)=\alpha_ix_i$。又 $u\in A_0'$，它是 $A$-线性的，故其在 $F_i$ 上等于乘 $\alpha_i$。

d) 因 $\mathfrak b_{i-1}\subseteq\mathfrak b_i$，从 $E_{i-1}$ 到 $E_i$ 将生成元映到生成元给出满射，在其他坐标置零得自同态。交换性给出 $\alpha_i-\alpha_{i-1}\in\mathfrak b_i$，递推得 $\alpha_i\equiv\alpha_1\bmod\mathfrak b_i$。所以 $u$ 等于全局乘 $\alpha_1$。主理想整环上的有限生成模可将循环因子按零化理想包含递增排列（自由因子的零化理想为零），故适用。

---
