## 题面

设 D 是一个体，V 是 D 上的一个右向量空间，A 是环 $\operatorname{End}_{\mathbb{D}}(\mathrm{V})$。对 V 的任一线性子空间 W，用 $\mathfrak{a}(\mathrm{W})$（相应地，b(W)）表示 A 中满足 aW = 0（相应地，aV ⊂ W）的元素 a 所成的集。

a) 证明映射 $W \mapsto \mathfrak{a}(W)$（相应地，$W \mapsto \mathfrak{b}(W)$）是从 V 的线性子空间之集到 A 的由幂等元生成的左（相应地，右）理想之集上的一个递减（相应地，递增）双射。

b) A 的极小左理想是诸理想 $\mathfrak{a}(\mathrm{H})$，其中 H 是 V 中一个超平面。A 的极小右理想是诸理想 $\mathfrak{b}(\mathrm{D})$，其中 D 是 V 中一条直线。由此推出 A 的有限长度的左（相应地，右）理想的形式。

c) 设 W 与 $W'$ 是 V 的两个子空间，满足 $W \neq 0$ 且 $W' \neq V$。证明交 $\mathfrak{a}(W) \cap \mathfrak{b}(W')$ 不约化为 0。

$d$ ) 映射 $u\mapsto{}^{t}u$ 定义了从 A 到 $\mathrm{End}_{\mathrm{D}^{\circ}}(\mathrm{V}^{*})$ 的一个子环 B 的环同构。证明在此同构下，$\mathfrak{a}(\mathrm{W})$（相应地，$\mathfrak{b}(\mathrm{W}))$）的像是理想 $\mathfrak{b}(\mathrm{W}^{\circ})$（相应地，$\mathfrak{a}(\mathrm{W}^{\circ}))$）在 B 上的迹，其中 $\mathrm{W}^{\circ}$ 表示 W 在 $\mathrm{V}^*$ 中的正交

e) 设 $\mathfrak{F}$ 是 V 的线性子空间所成的集。对 A 的任一左理想 $\mathfrak{a}$，用 $\mathfrak{F}(\mathfrak{a})$ 表示 $\mathfrak{F}$ 中由诸子空间 $\operatorname{Ker} u$（$u$ 取遍 $\mathfrak{a}$）组成的子集。集 $\mathfrak{F}(\mathfrak{a})$ 对交运算稳定，且 V 的每个包含 $\mathfrak{F}(\mathfrak{a})$ 中一个元素的线性子空间都属于 $\mathfrak{F}(\mathfrak{a})$。证明映射 $\mathfrak{a} \mapsto \mathfrak{F}(\mathfrak{a})$ 是从 A 的左理想之集到 $\mathfrak{F}$ 的具有这两条性质的子集之集上的一个双射。f) 设 V 的维数无限，并用 $\mathfrak{c}$ 表示它。设 $\mathfrak{m}$ 是 A 的一个极大左理想，它不具有 $\mathfrak{a}(D)$ 的形式。证明诸子空间 $W \in \mathfrak{F}(\mathfrak{m})$ 的交约化为 0，这些子空间中的每一个都是无限维的，并且存在余维数为 $\mathfrak{c}$ 的这样的子空间。

## 解答

**a)** 若 $e$ 为以 $W$ 为核的投影，则 $\mathfrak a(W)=Ae$，因为 $uW=0$ 当且仅当 $ue=u$。若 $f$ 为以 $W$ 为像的投影，则 $\mathfrak b(W)=fA$。任一幂等元均有这两种描述。理想中诸算子的公共核或诸像的和可以恢复 $W$，也给出题述单调性。

**b)** 对任一算子 $u$，$Au=\mathfrak a(\ker u)$，因为杀死 $\ker u$ 的映射可先通过 $u$ 的像分解，再把所得映射延拓到 $V$。同样 $uA=\mathfrak b(\operatorname{im}u)$，可在像上选线性截面提升。若 $u$ 秩为一，左理想由算子 $z\mapsto v\ell(z)$ 构成，其中 $\ell$ 固定、$v$ 任意，故同构于单模 $V$。右边固定 $0\ne v$、让 $\ell$ 遍历 $V^*$，对于两个非零线性型可借助预合成把一个送到另一个，故也为单模。任一非零左、右理想都含相应秩一乘积，所以极小理想正是这些。

若一个有限长度左理想含无限秩 $u$，则在 $Au$ 中可取由 $V/\ker u$ 的无穷多个独立坐标线性型给出的极小左理想，其和是直和，矛盾。右边可用 $u$ 的像中无穷多个独立向量。因此有限长度理想的元素均有限秩。它又有限生成，而每个有限秩生成元是其主理想中有限个秩一元素之和。等式
$$
\mathfrak a(W_1)+\mathfrak a(W_2)=\mathfrak a(W_1\cap W_2)
$$
由如下分解得到：凡杀死交核的算子都可通过 $z\mapsto(e_1z,e_2z)$ 的像分解，再延拓到 $V\oplus V$，其中 $\ker e_i=W_i$。右边相应有 $\mathfrak b(W_1)+\mathfrak b(W_2)=\mathfrak b(W_1+W_2)$，因为向 $W_1+W_2$ 的映射可分解为到两子空间的映射之和。故有限长度的左理想正是 $\mathfrak a(W)$（$W$ 有限余维），右理想正是 $\mathfrak b(W)$（$W$ 有限维）；充分性也由有限个秩一理想之和得到。

**c)** 应为 $W\ne V$ 且 $W'\ne0$。此时取杀死 $W$ 的非零线性型 $\ell$ 及 $0\ne v\in W'$，则 $z\mapsto v\ell(z)$ 是交中非零元素。题面允许 $W=V,W'=0$（$V\ne0$），这时交为零。

**d)** 记 $t_u(\ell)=\ell\circ u$。它单射，因为线性型分离向量。通常复合下 $t_{uv}=t_vt_u$，故为到 $B$ 的反同构，或从 $A^{\mathrm{op}}$ 出发的同构。$uW=0$ 等价于 $\operatorname{im}t_u\subset W^\circ$。又 $W$ 是 $W^\circ$ 中各线性型的公共核，故 $\operatorname{im}u\subset W$ 等价于 $t_u W^\circ=0$。这给出所述两个交。

**e)** 若 $u\in\mathfrak a$，则 $\mathfrak a(\ker u)=Au\subset\mathfrak a$。所以核族向上封闭，且由 b) 的等式对有限交封闭。反过来，对任一非空的这种族 $\mathcal F$，$\bigcup_{W\in\mathcal F}\mathfrak a(W)$ 是左理想，交封闭保证对加法封闭。由于每个 $W$ 都可由投影的核实现，且有向上封闭性，该理想的核族恰为 $\mathcal F$。两个构造互逆。族必须非空，因为任一理想的核族都因零算子而包含 $V$。

**f)** 若公共交含直线 $L$，则 $\mathfrak m\subset\mathfrak a(L)$，而后者是极大左理想，因为对直线生成元求值得到单商 $V$。这违背假设。若族含有限维 $W$，取 $W$ 与有限多个族中成员之交中具有最小维数的一个，继续求交不会使它变小，故它是公共交中的非零子空间（真理想的核族不含 $0$），仍矛盾。最后取维数和余维均为 $\mathfrak c$ 的子空间 $U$。若 $U$ 在族里，即得所需。否则最大性说明加入 $U$ 后生成的向上及交封闭族含 $0$，所以存在族中 $W$ 使 $W\cap U=0$。$U$ 注入 $V/W$，从而 $W$ 的余维为 $\mathfrak c$。

---
