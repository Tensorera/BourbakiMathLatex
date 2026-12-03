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

---
