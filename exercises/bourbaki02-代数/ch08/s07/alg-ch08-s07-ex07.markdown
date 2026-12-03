## 题面

设 A 是一个环。

a) 设 $\mathfrak{a}$ 是 A 的一个极小左理想。证明我们有 $\mathfrak{a}^2 = 0$ 或 $\mathfrak{a}^2 = \mathfrak{a}$。在后一情形，证明存在一个幂等元 $e$（在 $\mathfrak{a}$ 中），使得 $\mathfrak{a} = \mathrm{A}e$（若 $a \in \mathrm{A}$ 满足 $\mathfrak{a}a = \mathfrak{a}$，考虑自同构 $x \mapsto xa$（$\mathfrak{a}$ 的））。

b) 设 e 是 A 中的幂等元。理想 Ae 是极小的当且仅当环 eAe 是一个体。

c) 设 $\mathfrak{a}$ 与 $\mathfrak{b}$ 是 A 的两个同构的左理想。证明我们有 $\mathfrak{ab} = \mathfrak{b}$（若 $\mathfrak{a}^2 = \mathfrak{a}$），而 $\mathfrak{ab} = 0$（若 $\mathfrak{a}^2 = 0$）。

## 解答

**a)** $\mathfrak a^2$ 是 $\mathfrak a$ 的左子模，故为零或全体。若非零，取 $a\in\mathfrak a$ 使其右乘在 $\mathfrak a$ 上非零，由单性得自同构。取 $e\in\mathfrak a$ 使 $ea=a$。$e^2a=ea$，由单射性得 $e^2=e$，且 $e\ne0$，故 $\mathfrak a=Ae$。

**b)** 若 $Ae$ 极小，由 Schur 引理知其交换子为体，它与 $(eAe)^{\mathrm{op}}$ 同构。反向对一般环不成立：取 $A$ 为域上 $2$ 阶上三角矩阵环，$e=E_{22}$，则 $eAe$ 是体，而 $Ae$ 含真非零左子模 $KE_{12}$。若额外假设 $A$ 本原，反向成立。采用稠密表示，$eAe$ 稠密作用在 $eV$ 上，若维数至少二则可插值得到非零但有核的算子，违反除性。故 $eV$ 一维，此时在其生成元上求值把 $Ae$ 同构到单模 $V$。

**c)** 若 $f:\mathfrak a\to\mathfrak b$ 为左线性同构，则 $f(\mathfrak a^2)=\mathfrak a f(\mathfrak a)=\mathfrak a\mathfrak b$，给出两种情形。

---
