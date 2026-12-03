## 题面

若 V 是有限生成投射 A-模，则 End(V) 亦然，且典范地等同于 $V \otimes_{A} V^{*}$ （II，§4，第 2 号，命题 2 的推论）。若将每个元素 $u \in \text{End}(V)$ 与 End(V) 上的 A-线性形式 $v \mapsto \text{Tr}(uv)$ 相关联，就定义了从 End(V) 到其对偶 (End(V))\* 上的一个 A-线性双射。在此映射下将 End(V) 与其对偶 A-模等同，则 End(V) 上的 A-代数结构通过对偶性（第 1 号，例 3）在 End(V) 上定义一个 A-余代数结构，它是余结合的，并以映为 $V \to A$ 的形式 Tr 作为余单位。特别地，对 $V = A^{n}$ ，在 $\mathbf{M}_{n}(\mathbf{A})$ 上定义了一个余代数结构，其余积由 $c(E_{ij}) = \sum_{k} E_{kj} \otimes E_{ik}$ 给出。这个余代数结构与 $\mathbf{M}_{n}(\mathbf{A})$ 上的代数结构不定义双代数结构。

## 解答

有限投射性给出 $\operatorname{End}(V)\simeq V\otimes_A V^*$，也是有限投射模。对两个秩一算子 $x f,y g$，$\operatorname{Tr}((x f)(y g))=f(y)g(x)$。这正是两个因子交叉求值的完美配对，故迹配对给出所述对偶同构。将乘法的转置搬到 $\operatorname{End}(V)$ 上得到余积，结合律的转置是余结合律。单位的转置对应在 $\mathrm{id}_V$ 处的取值，即迹，所以迹是余单位。

若 $V=A^n$，题给的 $\sum_k E_{kj}\otimes E_{ik}$ 与 $E_{ab}\otimes E_{cd}$ 的配对为 $\delta_{ja}\delta_{bc}\delta_{id}$，等于 $\operatorname{Tr}(E_{ij}E_{ab}E_{cd})$，故确为 $c(E_{ij})$。若 $n\ge2$ 且 $A\ne0$，$\operatorname{Tr}(E_{12})=\operatorname{Tr}(E_{21})=0$，而 $\operatorname{Tr}(E_{12}E_{21})=1$。因此余单位不保持乘法，不能定义双代数。$n=1$ 时所得是 $A$ 的标准双代数，题末的结论须排除此情形。

---
