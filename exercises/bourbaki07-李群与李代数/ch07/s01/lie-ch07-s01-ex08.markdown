## 题面

**第 8 题** ¶

假定所有李代数及其上的模均在 $k$ 上有限维；从 §3 起，假定 $k$ 的特征为零。

假设 k 的特征为 p > 0。设 g 是 k 上的李代数，具有基 $(e_{1},\ldots,e_{n})$ 。用 U 表示 g 的包络代数，C 表示 U 的中心。对 $i = 1,\ldots,n$ ，选取一个非零 p-多项式 $f_{i}$ ，其次数为 $d_{i}$ ，使得 $f_{i}(\mathrm{ad}e_{i}) = 0$ ；于是 $f_{i}(e_{i}) \in \mathrm{C}$ ，参见第一章 §7 习题 5。置 $z_{i} = f_{i}(e_{i})$ 。

**a)** 证明 $z_{1},\ldots,z_{n}$ 代数无关。若 $A=k[z_{1},\ldots,z_{n}]$ ，证明 U 是自由 A-模，以单项式 $e_{1}^{\alpha_{1}}\ldots e_{n}^{\alpha_{n}}$ （其中 $0\leq\alpha_{i}\leq d_{i}$ ）为基。（利用 Poincaré-Birkhoff-Witt 定理。）U 在 A 上的秩 [U:A] 等于 $d_{1}\ldots d_{n}$ ；它是 p 的幂。由此推出 C 是有限型 A-模，从而是有限型 k-代数且维数为 n（《交换代数》第八章）。

**b)** 设 $\mathrm{K}$ 是 $\mathrm{A}$ 的分式域，并置

$$
\mathrm{U} _ {(\mathrm{K})} = \mathrm{U} \otimes_ {\mathrm{A}} \mathrm{K}, \quad \mathrm{C} _ {(\mathrm{K})} = \mathrm{C} \otimes_ {\mathrm{A}} \mathrm{K}.
$$

则有 $\mathrm{U}_{(\mathrm{K})}\supset\mathrm{C}_{(\mathrm{K})}\supset\mathrm{K}$ 。证明 $\mathrm{U}_{(\mathrm{K})}$ 是一个域，其中心为 $\mathrm{C}_{(\mathrm{K})}$ ，且它是 U 的（左、右）商域，参见第一章 §2 习题 10。推出 $[\mathrm{U}_{(\mathrm{K})}:\mathrm{C}_{(\mathrm{K})}]$ 具有 $q^{2}$ 的形式，其中 q 是 p 的幂；我们有 $[\mathrm{C}_{(\mathrm{K})}:\mathrm{K}]=q_{\mathrm{C}}$ ，其中 $q_{C}$ 是 p 的幂，而 $[U:A]=q_{C}q^{2}$ 。

**c)** 设 d 是 A 的非零元素，$\Lambda$ 是 $\mathrm{U}_{(\mathrm{K})}$ 的子环且 $U \subset \Lambda \subset d^{-1}U$ 。证明 $\Lambda = U$ 。[若 x = b/a（$a \in A - \{0\}$ ）是 $\Lambda$ 的元素，对 m 作归纳证明：关系 $b \in Ua + U_m$ 蕴含 $b \in Ua + U_{m-1}$ ，其中 $\{U_m\}$ 是 U 的典则滤链。（为此，利用 gr U 整闭这一事实，并按《交换代数》第五章 §1 第 4 节 命题 15 的方式论证。）对 m = 0，即得 $b \in Ua$ ，亦即 $x \in U$ 。]

推出 C 是整闭的。

**d)** 假设 k 代数闭。设 $\rho: \mathfrak{g} \to \mathfrak{gl}(V)$ 是 g 的不可约线性表示，$\rho_{U}$ 是 U 的相应表示。$\rho_{U}$ 在 C 上的限制是从 C 到 k 的同态 $\gamma_{\rho}$ （k 与 V 的位似群等同）；用 $\alpha_{\rho}$ 表示它在 A 上的限制。证明：对每个从 k-代数 A （相应地 C）到 k 的同态 $\alpha$ （相应地 $\gamma$ ），至少存在 g 的一个不可约表示 $\rho$ 使 $\alpha_{\rho} = \alpha$ （相应地 $\gamma_{\rho} = \gamma$ ），且这样的表示（在等价意义下）只有有限多个。证明 $\dim V \leq q$ ，记号同 b)。$^{5}$

## 解答

**(a)** 在 PBW 关联分次代数 $\operatorname{gr}U=k[\bar e_1,\ldots,\bar e_n]$ 中，$z_i$ 的首符号为 $a_i\bar e_i^{d_i}$（$a_i\ne0$）。不同 $z$ 单项式的首符号为不同的 $\bar e$ 单项式，所以 $z_i$ 代数无关。令 $0\le\alpha_i<d_i$，则 $e_1^{\alpha_1}\cdots e_n^{\alpha_n}\prod_i z_i^{\beta_i}$ 的首符号遍历 $\operatorname{gr}U$ 的单项式基（相差非零标量），因为每个指数唯一写成 $\alpha_i+d_i\beta_i$。按滤过下降证明它们在 $U$ 中也是一组基，故余指数单项式为 $A$-基。原书及题面写 $\alpha_i\le d_i$ 时会有由 $z_i=f_i(e_i)$ 给出的线性关系，应为严格小于。秩为 $\prod_i d_i$，是 $p$ 的幂。由于 $A$ Noether，中心 $C$ 作为有限自由 $A$-模的子模也有限生成，故它是有限 $A$-代数、有限型 $k$-代数，且由整扩张得维数 $n=\dim A$。

**(b)** PBW 给出 $U$ 无零因子。中央局部化 $U_{(K)}$ 因而无零因子，又在 $K$ 上有限维，所以每个非零元素的左右乘法均为线性双射，故它是除环。其任一元素可写 $b/a$，其中 $a\in A\setminus0$。它中心化 $U$ 当且仅当 $b$ 中心化 $U$，故中心为 $C_{(K)}$，也是域。该局部化包含 $U$ 的所有非零元的逆，且每个元素是左右分式，所以是左右商域。由有限维中心除代数的平方维数定理，$[U_{(K)}:C_{(K)}]=q^2$。塔式公式给
$$
[U:A]=[C_{(K)}:K]q^2.
$$
左侧为 $p$ 的幂，故两个因子均为 $p$ 的幂，$q$ 也如此。

**(c)** 对 $x=b/a\in\Lambda$ 且 $a\in A\setminus0$，每个 $m\ge1$ 都满足 $d b^m\in a^mU$，因为 $x^m\in d^{-1}U$。若 $b\ne0$，在 PBW 分次整环中用首符号记为下标 $0$，得 $a_0^m\mid d_0 b_0^m$ 对所有 $m$。该分次环是多项式唯一分解整环，比较每个不可约因子在两侧的指数，并令 $m$ 变大，得到 $a_0\mid b_0$。取首符号为 $b_0/a_0$ 的 $u\in U$，用 $x-u=(b-au)/a\in\Lambda$ 把分子滤过次数严格降低。重复有限次即得 $x\in U$，所以 $\Lambda=U$。

若 $x\in\operatorname{Frac}(C)=C_{(K)}$ 整于 $C$，则 $U[x]$ 由有限个幂 $x^j$ 作为 $U$-模生成，因为 $x$ 中央且满足首一关系。可为这些幂在 $A$ 中取共同非零分母 $d$，故 $U\subseteq U[x]\subseteq d^{-1}U$。由前一步 $x\in U$，又它中央，故 $x\in C$。这证明 $C$ 整闭。

**(d)** 设 $\mathfrak m=\ker\alpha$，则 $U/\mathfrak mU$ 是非零有限维代数，由（a）甚至有给定维数。任一简单模给出所求表示，且这类表示全部来自该商，按有限维代数的半单商分解知等价类有限。若给定 $\gamma$，置 $\mathfrak n=\ker\gamma$。$U$ 是有限 $C$-模，局部化 $U_{\mathfrak n}\ne0$，因为中央非零元无法消去 $1$。由 Nakayama 引理，$U/\mathfrak nU\ne0$，它又是 $U/\mathfrak mU$ 的商，故同理得到存在性及有限性。反过来任一有限维不可约表示中，中心按代数闭域的 Schur 引理作用为标量，所以所用条件正是指定中心特征。

最后令 $D=\dim V$。由于 $k$ 代数闭，有限维密度定理给表示像为 $M_D(k)$。在 $U_{(K)}$ 中，任取 $h=q^2+1$ 个变量 $X_i$，将带固定分隔元的乘积 $Y_0 X_1Y_1\cdots X_hY_h$ 对这些 $X_i$ 作交替化。它是中心域上的交错 $h$ 线性式，因中心维数为 $q^2$ 恒为零。此多项式恒等式传给子环 $U$ 及其像 $M_D(k)$。若 $D^2\ge h$，可选 $h$ 个互异矩阵单位 $X_i=E_{a_i b_i}$，令 $Y_i=E_{b_i,a_{i+1}}$（$1\le i<h$）、$Y_0=E_{r,a_1},\ Y_h=E_{b_h,s}$。乘积非零只在每个槽位 $i$ 恰放 $E_{a_i b_i}$ 时发生，交替和遂等于 $E_{rs}\ne0$，矛盾。因此 $D\le q$。

---
