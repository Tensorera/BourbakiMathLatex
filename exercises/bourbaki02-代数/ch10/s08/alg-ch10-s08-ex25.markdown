## 题面

我们用 $\mathbf{A}^e$ 表示 $k$ -代数 $\mathbf{A} \otimes_k \mathbf{A}^*$ ，并且我们把 $\mathbf{A}$ 视为一个左 $\mathbf{A}^e$ -模。我们设

$$
\mathrm{da} _ {k} (\mathrm{A}) = \mathrm{dp} _ {\mathrm{A} ^ {e}} (\mathrm{A}).
$$

如果 n 是一个整数 $\geqslant0$ ，则不等式 $\mathrm{da}_{k}(\mathrm{A})\leqslant n$ 等价于 $\mathrm{H}^{n+1}(\mathrm{A},\mathrm{M})$ 的消没（对每个 (A, A)-双模 M）（X，第 195 页，习题 26）。我们有 $\mathrm{da}_{k}(\mathrm{A})=\mathrm{da}_{k}(\mathrm{A}^{\circ})$ 。

a) 证明有 $\mathrm{da}_k(\mathbf{M}_n(k)) = 0$ 且 $\mathrm{da}_k(k[\mathbf{X}_1, \ldots, \mathbf{X}_n]) = n$ （对所有 $n \geqslant 0$ ）。

b) 若 $k$ 是一个域，则 $\mathrm{da}_{k}(\mathbf{A}) = 0$ 当且仅当 $k$ -代数 $\mathbf{A}$ 是绝对半单的（参见 VIII，§ 11，n° 3，定理 2）。

c) 设 M 是一个自由 $k$ -模。证明我们有 $\mathrm{da}_{k}(\mathbf{T}_{k}(\mathbf{M})) = 1$ （若 $(e_{i})_{i \in I}$ 是 M 的一组基，证明元素 $(e_{i} \otimes 1 - 1 \otimes e_{i})$ 构成 $\mathbf{A}^{e}$ 的左理想的一组基，该左理想是乘法 $\mathbf{A} \otimes_{k} \mathbf{A}^{-} \to \mathbf{A}$ 的核，其中 $\mathbf{A} = \mathbf{T}_{k}(\mathbf{M})$ ）。

d) 现在我们假设 $k$ -模 A 是投射的。设 $\rho: k \to k'$ 是交换环的一个同态；证明有 $\mathrm{da}_k(\mathbf{A} \otimes_k k') \leqslant \mathrm{da}_k(\mathbf{A})$ 。若 $\rho$ 是单射且 $\rho(k)$ 是 $k$ -模 $k'$ 的一个直和项，则有等式（利用 X，第 195 页，习题 26，c)）。

e) 设 B 是第二个 k-代数（结合的且有单位元），在 k 上投射。证明：

$$
\mathrm{da} _ {k} (\mathbf {A} \otimes_ {k} \mathbf {B}) \leqslant \mathrm{da} _ {k} (\mathbf {A}) + \mathrm{da} _ {k} (\mathbf {B}).
$$

此外，若 k 是一个域，且 A 和 B 在 k 上是有限维的，则等号成立（利用 X，第 195 页，习题 26，d)）。

f) 假设 k 是一个域。证明不等式 $\mathrm{dh}(\mathbf{A}) \leqslant \mathrm{da}_{k}(\mathbf{A})$ 与 $\mathrm{dh}(\mathbf{A}^{\circ}) \leqslant \mathrm{da}_{k}(\mathbf{A})$ （参见 X，第 196 页，习题 26，e)）。

## 解答

记 $A^e=A\otimes_k A^\circ$，作用为 $(a\otimes b^\circ)x=axb$。换成反环时，交换两因子给出相应包络代数和模的同构，故代数维数不变。

**a)** 对 $A=\mathbf M_n(k)$（$n\ge1$），元素 $e=\sum_i E_{i1}\otimes E_{1i}^\circ$ 的乘积为 $1$，且 $(a\otimes1)e=(1\otimes a^\circ)e$，逐矩阵单位计算即可。它定义乘法映射 $A^e\to A$ 的截面 $a\mapsto (a\otimes1)e$。因此维数为 $0$。对多项式环，$A^e=k[X_1,\ldots,X_n,Y_1,\ldots,Y_n]$，$A$ 是模去 $X_i-Y_i$ 所得的商。换元后这些元素为独立变量，构成正则序列，相应 Koszul 复形是长 $n$ 的自由分解。对 $A^e$ 取对偶，顶次 Ext 是商 $A$，非零，故维数恰为 $n$。印本矩阵式使用 $n=0$ 时须采用零环及零模的相应维数约定；多项式的 $n=0$ 对应 $A=k$。

**b)** 若 $\operatorname{da}_k A=0$，乘法有 $A^e$-截面，令 $e=\sum_i x_i\otimes y_i^\circ$ 为 $1$ 的像，并令 $y_i$ 线性无关。由 $(a\otimes1)e=(1\otimes a^\circ)e$ 看到 $W=\sum_i kx_i$ 在左乘 $A$ 下稳定。又 $\sum_i x_i y_i=1$，故 $A=\sum_i W y_i$，特别是有限维。任意扩域后该截面仍在，任一左模 $M$ 的作用映射 $A\otimes_k M\to M$ 有截面 $m\mapsto\sum_i x_i\otimes y_i m$（扩域后同式）。从而各扩域的代数都半单。反之，按绝对半单的条件，扩到代数闭包后为有限个矩阵代数之积，其包络代数半单，故扩域后的正则双模投射。原模有限表示，投射性由忠实平坦扩域下降，得到结论。

**c)** 写 $A=T_k(M)$，词基包含空词。乘法 $A^e\to A$ 按连接两词所得的词 $w$ 分块，对于长度 $l$ 的词 $w$，该块以 $l+1$ 个切割位置为基，且各基向量映为同一个词 $w$。故其核以相邻切割之差为基。若 $w=u e_i v$，这一个差正是 $(u\otimes v^\circ)(e_i\otimes1-1\otimes e_i^\circ)$。遍历标记一个字母的词即可见所有差互异，故核是以题给元素为自由基的左 $A^e$-模。于是 $\operatorname{da}_k A\le1$。

若基非空且 $k\ne0$，取一个基字母的系数泛函 $\ell:M\to k$。向双侧均经增广作用的双模 $k$ 有非零导子，取词的一次部分后施 $\ell$。此双模上的内导子全零，故一次 Hochschild 上同调非零，维数为 $1$。若 $M=0$，张量代数是 $k$，维数为 $0$。

**d)** 法文印本左端的基环是 $k'$。令 $A'=A\otimes_k k'$，则 $(A')^e\simeq A^e\otimes_k k'$。取 $A$ 的投射 $A^e$-分解，它逐项在 $k$ 上投射，且因 $A$ 在 $k$ 上投射，从增广开始逐步在 $k$ 上分裂。因此任意基变换保持正合与投射性，得
$$
\operatorname{da}_{k'} A'\le\operatorname{da}_k A.
$$
若 $k\hookrightarrow k'$ 在 $k$-模意义分裂，则任一 $A^e$-模 $N$ 是 $N\otimes_k k'$ 作为 $A^e$-模的直和项。而由上述分解及伴随，
$$
\operatorname{Ext}_{(A')^e}^i(A',N\otimes_k k')
\simeq\operatorname{Ext}_{A^e}^i(A,N\otimes_k k').
$$
故基变换后的高次消没推出 $\operatorname{Ext}_{A^e}^i(A,N)$ 的高次消没，给出反向不等式。若误以旧基环 $k$ 计算左端，取 $A=k$ 为域、$k'=k[t]$，则左端为 $1$、右端为 $0$。

**e)** 用两个包络代数上的投射分解作张量总复形。各分解在 $k$ 上分裂，故总复形分解 $A\otimes_k B$，各项在 $(A\otimes_k B)^e\simeq A^e\otimes_k B^e$ 上投射，得上界。若 $k$ 是域且 $A,B$ 有限维，各自可取逐项有限生成的投射分解。对系数 $M\otimes_k N$ 取 Hom 时，结合有限生成投射性与域上的 Künneth 公式，得
$$
\operatorname{Ext}_{(A\otimes B)^e}^l(A\otimes B,M\otimes N)
\simeq
\bigoplus_{i+j=l}\operatorname{Ext}_{A^e}^i(A,M)\otimes_k
\operatorname{Ext}_{B^e}^j(B,N).
$$
取两因子中最高非零次数的系数便得到下界，因为域上两个非零向量空间的张量非零。若一侧无穷，在该侧取任意高次数，在另一侧取零次非零系数，也得下界。

**f)** 取投射双模分解 $P_\bullet\to A$，限制为右 $A$-模时各项投射，增广亦以投射模为靶，故逐级分裂。于是对任一左模 $M$，$P_\bullet\otimes_A M$ 正合并分解 $M$，各项是自由左模 $A\otimes_k M$ 的若干直和的直和项，故投射。这给出 $\operatorname{dh}(A)\le\operatorname{da}_k(A)$。对反环运用同式得到另一不等式。

---
