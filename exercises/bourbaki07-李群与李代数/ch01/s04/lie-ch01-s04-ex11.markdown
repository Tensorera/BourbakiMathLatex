## 题面

**第 11 题** ¶

第 4 节的约定除非另有说明均有效。

令 L 为交换环，A 为 L 上的左阿廷代数，γ 为从 A × A 到 L 的映射。在 A 上定义内部复合律$(a, b) \mapsto a * b = ab + \gamma(a, b)ba$。对于 A 的每个子集 E，令$\tilde{E}$表示由 E 生成的 A 的子环（无单位元）。证明若 E 由幂零元组成且关于运算 * 稳定，则$\tilde{E}$是幂零的（即存在 n>0，使得$\tilde{E}^{n} = \{0\}$）。按以下步骤进行：

**1.** 首先设 A 是单环，因此同构于$\mathcal{L}_{\mathrm{D}}(\mathrm{T})$，其中 T 是域 D 上维数为$m$的左向量空间。对$m$作归纳。令$\Phi$为由满足以下条件的子集组成的集合：$\mathrm{F} \subset \mathrm{E}$关于$*$稳定，且$\tilde{\mathrm{F}}$是幂零的。证明$\tilde{\Phi}$具有极大元 M（注意，$\tilde{\mathrm{F}}^m = \{0\}$对所有$\mathrm{F} \in \Phi$都成立）。假设$\tilde{\mathbf{M}} \neq \tilde{\mathbf{E}}$。证明存在$a \in \mathrm{E}$，使得$a \notin \tilde{\mathbf{M}}$，且$t * a \in \tilde{\mathbf{M}}$对所有$t \in \mathbf{M}$都成立（注意，不存在无限序列$(a_n)$，使得$a_n \in \mathrm{E}$、$a_n \notin \mathbf{M}$、$a_n = t_{n-1} * a_{n-1}$，且$t_{n-1} \in \mathbf{M}$）。令 S 为 T 的子空间，它是各个$u(\mathrm{T})$的直和，其中$u \in \tilde{\mathbf{M}}$；证明$S \neq \{0\}$且$S \neq T$，并且$a(S) \subset S$。令 N 为所有$v \in E$中满足$v(S) \subset S$者的集合。利用归纳假设，并把 N 的元素视为在 S 及 T/S 上的作用，证明$N \in \Phi$，从而矛盾。

**2.** 一般情形下，利用 A 的 Jacobson 根基是幂零的这一事实。由此结果得到 Engel 定理的一个新证明。

## 解答

**1.** 先设 $A=\operatorname{End}_D(T)$，记 $m=\dim_D T$，空维情形直接成立。若 $B\subset A$ 是幂零子环，则 $\sum_{b\in B}bT$ 以下的迭代像空间形成下降链，一旦相邻相等，后续永远相等。由于终止于零，每个非零步骤都严格下降，因此 $B^m=0$。所以任一链中的稳定集合 $F$ 的并仍稳定，且其生成环仍满足 $m$ 次幂为零：一个乘积只涉及有限个集合中的有限个生成元，可放到链中共同的一项里。由 Zorn 引理取极大 $M\in\Phi$。

可先注意 $M=E\cap L\widetilde M$：右侧在 $*$ 下稳定，其生成环包含于同样幂零的 $L$-子代数 $L\widetilde M$，所以极大性迫使相等。若 $M\ne E$，从 $a_0\in E\setminus M$ 开始，在每一步可令 $a_{r+1}=t_r*a_r$ 或 $a_r*t_r$，其中 $t_r\in M$。展开 $a_r$ 时，每项是 $a_0$ 左右乘共 $r$ 个来自 $M$ 的因子，并乘中央标量。$r\ge2m-1$ 时至少一侧有 $m$ 个因子，项即为零。若 $0\in E$，极大性保证 $0\in M$；若 $0\notin E$，迭代在变为零前就必须停止。故选取仍在 $E\setminus M$ 的最长迭代的末项 $a$，则 $a\notin\widetilde M$，且两种乘法方向的结果 $t*a,a*t$（$t\in M$）都在 $M$。

若 $E$ 有非零元 $u$，从 $u$ 生成的最小稳定集合在只含正次幂的幂零子环 $uL[u]$ 内，故 $M$ 不可能只含零，否则可加入这个稳定集合。因此 $S=\sum_{t\in M}tT\ne0$。若 $S=T$，由迭代像空间相等会违反幂零性，故 $S\ne T$。因为 $a*t=at+\gamma(a,t)ta\in M$，两项 $a*t$ 和 $ta$ 的像在 $S$ 内，得 $at(T)\subseteq S$，所以 $aS\subseteq S$。

取 $N=\{v\in E:vS\subseteq S\}$，它稳定于 $*$，且真包含 $M$。在 $S$ 及 $T/S$ 上，$N$ 的像仍满足同一型的假设：对每对像可任选原像，以原来的 $\gamma$ 决定该对的系数。由维数归纳，生成环在两个空间上的像都幂零。于是某固定长度的乘积把 $T$ 送进 $S$，再加某固定长度的因子即将其送入零。因此 $\widetilde N$ 幂零，矛盾。若 $E$ 没有非零元，结论直接成立。这完成单环情形。

**2.** 设 $J$ 为 Jacobson 根。左 Artin 环的 $J$ 幂零，且 $A/J$ 是有限个单 Artin 环的积。投影到各因子可用第 1 步（像中的系数同样可逐对选原像），所以 $\widetilde E$ 在 $A/J$ 中的像幂零。若 $(\widetilde E)^r\subseteq J,\ J^s=0$，则 $(\widetilde E)^{rs}=0$。

对由幂零算子组成的矩阵李代数，取 $\gamma=-1$ 和 $E$ 为该代数，即得所有充分长的算子乘积为零。逐次像空间给出严格降低的旗，补全为完整旗后即得 Engel 的严格上三角化。对抽象李代数应用于伴随像，又得到每个内伴随算子幂零时李代数幂零。

---
