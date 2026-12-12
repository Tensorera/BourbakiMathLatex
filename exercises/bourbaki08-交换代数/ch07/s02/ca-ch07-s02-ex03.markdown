## 题面

**第 3 题**

设 A 为 Dedekind 整环，K 为其分式域，P 为 A 的素理想 $\neq 0$ 的集合；对每个 $p \in P$，令 $v_{p}$ 为 K 上相应的本性赋值。对 K 的每个子 A-模 M 以及每个 $p \in P$，记 $v_{p}(M) = \inf v_{p}(x)$（取于 $\overline{\mathbf{R}}$ 中）；若 $M \neq 0$，则 $v_{p}(M) < +\infty$ 对所有 $p \in P$ 成立，且 $v_{p}(M) \leqslant 0$ 对几乎所有 $p \in P$ 成立。若 M、N 是 K 的两个子 A-模，证明关系 $M \subset N$ 等价于 $v_{p}(N) \leqslant v_{p}(M)$ 对所有 $p \in P$ 成立（使用第一节第 5 节命题 9）。反之，对于每族 $(v_{p})_{p \in P}$ 的元素，每个元素等于某个整数或 $-\infty$，且 $v_{p} \leqslant 0$ 对几乎所有 $p \in P$ 成立，证明存在唯一的 K 的子 A-模 M，使 $v_{p}(M) = v_{p}$ 对所有 $p \in P$ 成立。

## 解答

对 $M\ne0$ 取 $0\ne a\in M$。则 $v_{\mathfrak p}(M)\le v_{\mathfrak p}(a)<+\infty$，而后者除了有限多 $\mathfrak p$ 外为零。每个下确界因离散性为整数或 $-\infty$。在离散赋值环 $A_{\mathfrak p}$ 上，$M_{\mathfrak p}$ 恰由满足 $v_{\mathfrak p}(x)\ge v_{\mathfrak p}(M)$ 的非零 $x$ 及零组成：若 $x$ 满足这一条件，选 $y\in M$ 非零，使 $v_{\mathfrak p}(y)\le v_{\mathfrak p}(x)$（整数下确界有限时达到，无下界时可任意小），便有 $x/y\in A_{\mathfrak p}$。反向因局部化只倒置零值元素而成立。于是题列的逐项不等式恰表示 $M_{\mathfrak p}\subseteq N_{\mathfrak p}$ 对所有极大理想成立，等价于 $M\subseteq N$（子模包含可逐极大局部检验）。

对任一题给指标族 $s_{\mathfrak p}$，令 $M$ 为零与满足所有 $v_{\mathfrak p}(x)\ge s_{\mathfrak p}$ 的非零 $x$ 的集合。这是 $A$-子模。固定 $\mathfrak p$，用近似命题在该处取所要求的值（若 $s_{\mathfrak p}=-\infty$，取任意小整数），并同时在其他有限个 $s_{\mathfrak q}>0$ 处取 $s_{\mathfrak q}$，所有未指定处取非负值。所得元素在 $M$ 中，证明各下确界恰为给定值。唯一性由包含判据。

若 $A$ 为域，则 $\mathcal P$ 为空，只有一个非零子模 $K$，结论对非零子模仍成立。若同时计入零模，空的赋值族不能区分 $0$ 与 $K$，因此该退化情形须单独说明。

---
