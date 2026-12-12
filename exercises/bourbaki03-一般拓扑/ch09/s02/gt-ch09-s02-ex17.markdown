## 题面

¶ 设 βN 是离散空间 N 的斯通–切赫紧化（§ 1，习题 7）。

a) 证明存在 $\beta N$ 的两个可数紧子空间 A、B，使得 $A \cap B = N$ 且 $A \cup B = \beta N$ 。[令 $\aleph_{\alpha} = 2^{2^{\operatorname{Card}(N)}}$ ；根据 § 1，习题 12 b)，存在一个双射 $\xi \to S_{\xi}$ ，它把序数 $\omega_{\alpha}$ （《集合论》R, 第 III 章，§ 6，习题 10）映到 X 的可数无限子集组成的集合上。用超限归纳法定义两个单射映射 $\xi \to x_{\xi}, \xi \to y_{\xi}$ ，它们把 $\omega_{\alpha}$ 映入 $\beta N - N$ ，使得 $x_{\xi} \in \overline{S}_{\xi}, y_{\xi} \in \overline{S}_{\xi}$ 对每个 $\xi$ 成立，且使得若 P（相应地 Q）是诸 $x_{\xi}$ （相应地诸 $y_{\xi}$ ）组成的集合，则有 $P \cap Q = \varnothing$ ，$P \cup Q = \beta N - N$ ；为此，利用 § 1，习题 12 b) 与 c)。然后证明 A = P ∪ N 与 B = Q ∪ N 满足问题的条件。]

b) 证明乘积空间 $A \times B$ 不是可数紧的（注意 $A \times B$ 与 $\beta N \times \beta N$ 的对角线的交是 $A \times B$ 的一个无限离散闭子空间）。

## 解答

**a)** 令 $\kappa=2^{2^{\aleph_0}}=|\beta\mathbb N|$。其可数无限子集的数目是 $\kappa$：上界由 $\kappa^{\aleph_0}=\kappa$，下界可固定可数无限子集并逐个加入外点。用初始序数 $\kappa$ 枚举它们为 $S_\xi$。每个 $\overline{S_\xi}$ 是无限闭集，由 §1 习题 12 c) 有基数 $\kappa$。递归从其中选两个互异的点 $p_\xi,q_\xi$，避开 $\mathbb N$、$S_\xi$ 以及此前已选的点；被禁止的集合始终少于 $\kappa$，故可行。令 $Q=\{q_\xi:\xi<\kappa\}$，令 $P=(\beta\mathbb N\setminus\mathbb N)\setminus Q$，于是 $P$ 包含所有 $p_\xi$，并且 $P,Q$ 分割余部。任何可数无限集 $S_\xi$ 都在两侧各有一个聚点，因所选两点在 $\overline{S_\xi}\setminus S_\xi$ 且空间是 $T_1$。因此任何点列在 $A=\mathbb N\cup P$ 或 $B=\mathbb N\cup Q$ 各自有聚点：要么某值重复无限次，要么其无限值集可取上述聚点。故 $A,B$ 可数紧且有要求的并交。

**b)** $A\times B$ 与 $\beta\mathbb N$ 的乘积对角线之交为 $\{(n,n):n\in\mathbb N\}$，因而是无限闭离散子空间（各 $n$ 在 $\beta\mathbb N$ 中孤立）。按习题 14 a)，乘积不可数紧。

---
