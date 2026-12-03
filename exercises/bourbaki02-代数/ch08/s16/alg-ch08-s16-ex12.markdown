## 题面

设 A 是一个交换环。给 Azumaya A-代数（VIII, 第 270 页，习题 8）的同构类所成之集赋予一个幺半群结构，其作法是令 $\operatorname{cl}(S)\operatorname{cl}(T)=\operatorname{cl}(S\otimes_{A}T)$。

a) 证明关于 Morita 等价的商幺半群是一个交换群；我们把它记作 Br(A)，并称之为 A 的布饶尔群（当 A 是一个体时，这个定义与 VIII, 第 279 页给出的定义重合）。用 [S] 表示一个 Azumaya A-代数 S 在 Br(A) 中的类。Br(A) 的单位元素是 A 的类，而元素 [S] 的逆是 [S°]。

b) 设 S 是一个 Azumaya A-代数。我们有 $[S] = [A]$ 当且仅当存在一个有限生成、投射、忠实的 A-模 P，使得 S 同构于 $\operatorname{End}_{\mathrm{A}}(\mathrm{P})$。

c) 设 B 是一个交换 A-代数。定义一个群同态 $r_{B/A} : \mathrm{Br}(A) \to \mathrm{Br}(B)$，使得 $r_{\mathrm{B/A}}([\mathrm{S}]) = [\mathrm{S}_{(\mathrm{B})}]$（对每个 Azumaya A-代数 S）。我们把这个同态的核记作 $\mathrm{Br(B/A)}$。

## 解答

a) Azumaya 条件对张量积和反代数稳定。例如可在忠实平坦分裂后检验，矩阵代数的张量积仍是矩阵代数。$A$-线性 Morita 等价由可逆双模实现，双模的张量积仍实现张量后的等价。因交换两个代数因子给同构，商幺半群交换。Azumaya 条件给
$$
S\otimes_A S^{\mathrm{op}}\simeq \operatorname{End}_A(S),
$$
而 $S$ 作为有限生成投射忠实 $A$-模是生成元（局部自由秩处处正，其迹理想为 $A$）。故右侧与 $A$ Morita 等价，证明逆元公式。域上由矩阵代数与中心除代数的描述得到同一定义。

b) 若 $[S]=[A]$，Morita 等价把正则模送到一个有限生成投射生成元 $P$，由 Morita 理论取相应左右模约定有 $S\simeq\operatorname{End}_A(P)$。生成元当然忠实。反向，有限生成投射忠实 $P$ 是生成元，故其自同态环 Morita 等价于 $A$。

c) 基变换保持有限投射、生成元以及 Azumaya 同构判准。实现 Morita 等价的双模连同其逆等价及张量恒等式也可基变换。再用张量积与基变换相容，便得到所述群同态，其核即相对群。

---
