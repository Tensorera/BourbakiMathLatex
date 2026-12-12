## 题面

**第 11 题**

设 A 为环 $\mathbf{Z}[\mathbf{X}]$，其中 $\mathbf{X} = (X_i)_{i\in I}$ 为一个有限的未定元族。设 J 为 A 的一个由单项式生成的理想。

**a)** 设 $i \in I$；设生成 J 的单项式为 $\mathrm{P}_{1}, \ldots, \mathrm{P}_{r}$ 与 $\mathrm{Q}_{1}, \ldots, \mathrm{Q}_{s}$，其中 $\mathrm{P}_{j}$ 被 $\mathrm{X}_{i}$ 整除而 $\mathrm{Q}_{k}$ 则否。证明传递子 J: $\mathrm{X}_{i}$（由满足 $\mathrm{X}_{i} \mathrm{P} \in \mathrm{J}$ 的元素 P 所组成的 A 的理想）由单项式 $\mathrm{X}_{i}^{-1} \mathrm{P}_{1}, \ldots, \mathrm{X}_{i}^{-1} \mathrm{P}_{r}$ 与 $\mathrm{Q}_{1}, \ldots, \mathrm{Q}_{s}$ 生成。

**b)** 由此推出：若 $J: X_i$ 等于 $J$ 或 $A$ 对每个 $i \in I$ 成立，则 $J$ 是变量 $X_i$（它们属于 $J$）所生成的理想。

**c)** 设 M 为一个 A-模，p 为一个整数。假设 $\operatorname{Tor}_{p}^{A}(A/J',M)$（相应地，$\operatorname{Ext}_{A}^{p}(A/J',M)$）对每个理想 $J'$（包含 J 且由某些 $X_{i}$ 生成）均为零。证明 $\operatorname{Tor}_{p}^{A}(A/J,M)$（相应地，$\operatorname{Ext}_{A}^{p}(A/J,M)$）为零（取一个理想 $J'$，它包含 J、由单项式生成、使 $\operatorname{Tor}_{p}^{A}(A/J',M) \neq 0$ 且对这些性质为极大；由正合列

$$
0 \rightarrow \mathrm{A} / (\mathrm{J} ^ {\prime}: \mathrm{X} _ {i}) \longrightarrow \mathrm{A} / \mathrm{J} ^ {\prime} \longrightarrow \mathrm{A} / (\mathrm{J} ^ {\prime} + \mathrm{AX} _ {i}) \rightarrow 0
$$

以及 b) 推出 J' 由它所包含的元素 $X_{i}$ 生成，这与假设矛盾）。

**d)** 由此推出不等式 $\mathrm{dp}_{\mathrm{A}}(\mathrm{A}/\mathrm{J}) \leqslant \mathrm{Card}(\mathrm{I})$。

**e)** 设 A 为环，$\mathbf{x} = (x_{i})_{i \in I}$ 为 A 中元素的一个有限族；假设对 I 的每个子集 I′，族 $(x_{i})_{i \in I'}$ 对 A 是完全割的。设 J 为由元素 $x^{\alpha}$ 生成的 A 的理想，其中 $\alpha$ 取遍 $N^{1}$ 的一个有限子集 F。证明不等式 dp $_{A}$(A/J) ≤ Card(I)（设 J $_{0}$ 为环 A $_{0}$ = Z[(X $_{i}$) $_{i \in I}$] 中由诸 $X^{\alpha}$（$\alpha \in F$）生成的理想；由 c) 推出 Tor $_{p}^{A_{0}}$(A $_{0}$/J $_{0}$, A) 为零，并考虑 A $_{0}$-模 A $_{0}$/J $_{0}$ 的一个长度 ≤ n 的投射分解来完成证明）。

## 解答

**a)** 单项式理想的成员资格逐单项式检验，$X_iP$ 可被原生成项整除，恰等于 $P$ 可被去掉一份 $X_i$ 的 $P_j$ 或未含 $X_i$ 的 $Q_k$ 整除。

**b)** 设 $J$ 为真理想。若某个极小单项式生成元不是一个变量，它至少有一个变量因子 $X_i$，且 $X_i\notin J$，否则原生成元不极小。除去一份该变量后落在 $J:X_i$ 而不在 $J$，且 $1\notin J:X_i$，矛盾。故所有极小生成元均为变量。若 $J=A$，题述不适用（生成变量的理想不含 $1$）。

**c)** 若有反例，取包含 $J$ 的极大单项式反例 $J'$，用 Noether 上升链取得。若 $J':X_i$ 严格介于 $J'$ 和 $A$，则 $X_i\notin J'$，所以 $J'+(X_i)$ 也严格更大。两个商在题述次数的 Tor（或 Ext）均消失。用题列短正合（首映射乘 $X_i$）及长正合，得 $A/J'$ 在该次数也消失，矛盾。因此各传递子只有两种可能，由 b) 得 $J'$ 是坐标理想，也与所假设的消失矛盾。

**d)** 变量的任一子集是正则序列，坐标理想的商有相应长度的 Koszul 自由分解。对所有系数模用 c) 的 Ext 版本，次数超过 $|I|$ 时消失，故得到投射维数上界。

**e)** 用 $A_0\to A,\ X_i\mapsto x_i$。因各子族完全割，各坐标商的 Koszul 分解张量 $A$ 后在正次正合。c) 的 Tor 版本给 $\operatorname{Tor}_{>0}^{A_0}(A_0/J_0,A)=0$，故 d) 的长度至多 $|I|$ 的投射分解张量后给 $A/J$ 的投射分解。

---
