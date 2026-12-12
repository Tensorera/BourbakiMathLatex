## 题面

**第 12 题** ¶

设 A 是一个环，I 是一个 A-模，B 是以其底层加法群为 A ⊕ I 的唯一的环，其中 A 是 B 的子环，I 是平方为零的理想，且 I 经纯量限制得到的 A-模结构就是给定的结构（《代数》第 II 章 § 1 习题 7）。

**(a)** 假设 A 的每个不可逆元素都属于 I 的某个 $\neq0$ 元素的零化子。证明 B 中每个不是零因子的元素都可逆，换言之，B 等于它的全分式环。

**(b)** 设 $(\mathfrak{m}_{\lambda})_{\lambda \in L}$ 是 A 的极大理想的一个族，使得 A 的每个不可逆理想都至少属于某个 $\mathfrak{m}_{\lambda}$ 。证明：若取 I 为诸 A-模 $\mathrm{A} / \mathfrak{m}_{\lambda}$ 的直和，则条件 (a) 得到满足。

**(c)** 由 (b) 推出：若存在一个非自由的秩 1 投射 A-模，则可以这样选取 I，使得 B 等于它的全分式环，但存在一个非自由的秩 1 投射 B-模（由于 B 是 B 的唯一的非退化子 B-模，这个模必然不是可逆的）。

**(d)** 假设 A 中存在一个极大理想 m，使得对所有 $x \in m$ ，存在 A 的包含 x 的极大理想 $m' \neq m$ 。若取 I 为诸 A/m′ 组成的直和 A-模，其中 $m'$ 取遍 A 的异于 m 的极大理想组成的集合，则相应的环 $B = A \oplus I$ 等于它的全分式环；若记 $n = m \oplus I$ （它是 B 的一个极大理想），证明 $B_n$ 同构于 $A_m$ ；若 A 是一个整环（由假设必然不是域），则 $B_n$ 是一个不同于其分式域的整环。若进一步 $mA_m$ 是整环 $A_m$ 的主理想，证明 B 的理想 $mB = m \otimes_A B$ 是一个非自由的退化投射 B-模，秩为 1。（我们将在第 VII 章看到，存在这样的 Dedekind 整环 A：其中有极大理想 m，它的任何幂都不是主理想；对这样的环 A，上述所有假设都满足。）

## 解答

写 $B=A\oplus I$，乘法为 $(a,x)(b,y)=(ab,ay+bx)$。

**(a)** $(a,x)$ 在 $B$ 可逆当且仅当 $a$ 在 $A$ 可逆：逆元可显式写作 $(a^{-1},-a^{-2}x)$。若 $a$ 非单位，由假设取 $0\ne y\in I$ 使 $ay=0$，则 $(0,y)\ne0$ 且 $(a,x)(0,y)=0$。故所有非零因子都可逆，$B$ 已是其全分式环。

**(b)** 这里需要的条件是每个真主理想 $(a)$（$a$ 非单位）都含于某个 $\mathfrak m_\lambda$，例如让所选极大理想覆盖所有真理想。此时 $a$ 湮灭 $I$ 中 $A/\mathfrak m_\lambda$ 分量的 $1$，得到 (a)。若“不可逆理想”被读作分式理想意义的非可逆理想，则题设不足：在 $A=\mathbb Z$ 中只有零理想不是可逆分式理想，只选 $\mathfrak m=(2)$ 已覆盖它，但 $3$ 在 $I=\mathbb Z/2$ 上不湮灭非零元素。因此此处应取前述真理想读法。

**(c)** 取全部极大理想给出 $I$，由 (a) 得 $Q(B)=B$。若 $L$ 是一个非自由秩一投射 $A$-模，则 $B\otimes_A L$ 是秩一投射 $B$-模，且若它自由，模 $I$ 后的 $L$ 也自由，矛盾。在 $B=Q(B)$ 中，一个非退化子理想包含非零因子，而每个这样的元素是单位，所以该理想只能为 $B$。因此此秩一投射模不能实现为 $Q(B)$ 中的可逆分式理想。

**(d)** 设 $I=\bigoplus_{\mathfrak m'\ne\mathfrak m}A/\mathfrak m'$。任一非单位属于某极大理想，若只先找到 $\mathfrak m$，题设给另一个，所以 (a) 仍适用。$\mathfrak n=\mathfrak m\oplus I$ 极大。对每项 $A/\mathfrak m'$，取 $s\in\mathfrak m'\setminus\mathfrak m$，则 $s$ 局部化时变成单位而杀掉此项，故 $I_\mathfrak m=0$。于是 $B_\mathfrak n\simeq A_\mathfrak m$：先在 $A\setminus\mathfrak m$ 下局部化已变成这个局部环，$\mathfrak n$ 外的其他元也已可逆。若 $A$ 整，$\mathfrak m$ 非零（否则 $A$ 为域，不可能有别的极大理想），故 $A_\mathfrak m$ 整且不是域。

对 $\mathfrak m'\ne\mathfrak m$，$\mathfrak m(A/\mathfrak m')=A/\mathfrak m'$，且 $\mathfrak m\otimes_A A/\mathfrak m'\to A/\mathfrak m'$ 是同构，因为 $\mathfrak m A_{\mathfrak m'}=A_{\mathfrak m'}$。取直和得 $\mathfrak mB=\mathfrak m\oplus I\simeq\mathfrak m\otimes_A B$。若再假设 $\mathfrak m$ 有限生成且 $\mathfrak m A_\mathfrak m$ 主，则由第 6 题它在整环上投射秩一，故 $\mathfrak mB$ 也如此。$\mathfrak m$ 非主，因为若由 $a$ 生成，则含 $a$ 的极大理想只能是 $\mathfrak m$，违反假设。将 $\mathfrak mB$ 模 $I$ 后即为 $\mathfrak m$，故 $\mathfrak mB$ 非自由。它退化，因为它是真理想，且在 $Q(B)=B$ 中每个非零因子都是单位。

字面题设漏了有限生成性，局部主不足以保证投射。取 $k=\mathbb C$，选非零互异 $c_i\in k$，令
$$
A=k[t,x_1,x_2,\ldots]/(x_i^2-1-c_it:i\ge1).
$$
它是整环：每个有限阶段按各 $x_i$ 的次数 $0,1$ 为 $k[t]$-自由模，张量 $k(t)$ 后是多二次域，因为 $1+c_it$ 的平方类独立（在各互异零点取赋值即知任意非空乘积非平方）。故各阶段嵌入域，所给并也是整环。令 $\mathfrak m$ 为 $t=0$、所有 $x_i=1$ 的求值核。在 $A_\mathfrak m$，$x_i-1=c_it/(x_i+1)$，故 $\mathfrak m A_\mathfrak m=(t)$。每个 $a\in\mathfrak m$ 只涉及有限个 $x_i$，故把另一个 $x_j$ 的求值改为 $-1$ 给不同极大理想同样包含 $a$。类似地，任意有限个候选生成元均被某个不同极大理想包含，而它不包含 $\mathfrak m$（其中 $x_j-1$ 在该点非零），故 $\mathfrak m$ 不有限生成。若 $\mathfrak mB$ 投射，则基变换到 $B/I=A$ 后 $\mathfrak m$ 投射；它在整环上的泛秩一，由第 6 题应有限生成，矛盾。于是题面所给条件下的投射性确有反例。

---
