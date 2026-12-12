## 题面

**第 10 题**

假设 K 是 Q-代数。令 E 为带有与其双代数结构相容的滤子的余交换 K-双代数。证明态射

$$
f _ {\mathbf {E}} \colon \mathrm{U} (\mathrm{P} (\mathrm{E})) \rightarrow \mathrm{E}
$$

在第 4 号命题 8 中定义的态射是同构，只要假设 P(E) 是自由 K-模（证明与定理 1 相同）。

## 解答

记 $\eta\varepsilon$ 为卷积代数 $\operatorname{Hom}_K(E,E)$ 的单位，$J=\mathrm{id}-\eta\varepsilon$。设 $c^{(r)}$ 是取 $r$ 个张量因子的迭代余乘法。若 $x\in E_n$，则在 $c^{(r)}(x)$ 的滤子分量中，当 $r>n$ 时至少一因子属于 $E_0=K1$。因此 $J^{*r}(x)=0$（$r>n$），其中 $*$ 表示卷积。由此可逐点定义
$$
L=\log^{*}(\mathrm{id})=\sum_{r\ge1}\frac{(-1)^{r-1}}r J^{*r}.
$$
所有使用的分母都在 $K$ 中可逆。

在 $\operatorname{Hom}_K(E,E\otimes E)$ 的卷积代数中，令 $a(x)=x\otimes1$、$b(x)=1\otimes x$。则 $a*b=c$，且由余交换性 $a*b=b*a$。余乘法是代数同态，所以它与卷积以及上述逐点有限的级数相容。于是
$$
cL=\log^*(a*b)=\log^*a+\log^*b,\qquad
c(L(x))=L(x)\otimes1+1\otimes L(x).
$$
对数相加恒等式可用交换形式幂级数验证，代入合法性来自同样的滤子估计。因此 $L(E)\subset P(E)$，且对本原元 $L(x)=x$，因为 $J^{*r}(x)=0$ 对 $r\ge2$。现在 $\mathrm{id}=\exp^*(L)$，由卷积幂的定义，$\exp^*(L)(x)$ 是由 $L(E)$ 中元素的乘积组成的有限和（连同单位项）；这证明 $f_E$ 满射。

为证单射，若 $\xi\ne0$ 属于 $U(P(E))$，用自由基与 PBW 定理取它的最高次数 $n$ 及非零首部 $\bar\xi\in S^n(P(E))$。$n=0$ 时由余单位即可检测。$n\ge1$ 时，对 $f_E(\xi)$ 施加 $L^{\otimes n} c^{(n)}$，再把 $n$ 个因子在 $S(P(E))$ 中相乘。低于 $n$ 次的单项式没有足够的本原因子分给 $n$ 个位置，故被 $L(1)=0$ 消灭。对次数 $n$ 的单项式，恰有每个位置分到一个生成元的 $n!$ 种分配，且 $L$ 在本原元上为恒等。所以结果为 $n!\bar\xi\ne0$。这证明单射，从而 $f_E$ 为双代数同构。

---
