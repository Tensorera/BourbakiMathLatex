## 题面

**第 4 题**

设 A 为诺特局部环，极大理想为 m。

**a)** 假设 $\mathrm{gr}_{\mathfrak{m}}(\mathrm{A})$ 是分次完全相交环（参见习题 3）。证明 A 的完备化 $\widehat{A}$ 是完全相交的，即是正则局部环对一个由完全相交序列生成的理想的商。

**b)** 设 $x \in \mathfrak{m}$，且 $\xi$ 为 $x$ 在 $\mathfrak{m}^{\nu}/\mathfrak{m}^{\nu+1}$ 中的像，其中 $\nu$ 满足 $x \in \mathfrak{m}^{\nu}$ 且 $x \notin \mathfrak{m}^{\nu+1}$。证明 $e_{\mathfrak{m}}(\mathbf{A}/x\mathbf{A}) = \nu e_{\mathfrak{m}}(\mathbf{A})$ 当且仅当 $\xi$ 不是 $\mathrm{gr}_{\mathfrak{m}}(\mathbf{A})$ 中的零因子，并且在此情形下有 $\mathrm{gr}_{\mathfrak{m}}(\mathbf{A}/x\mathbf{A}) = \mathrm{gr}_{\mathfrak{m}}(\mathbf{A})/\xi\mathrm{gr}_{\mathfrak{m}}(\mathbf{A})$，且 $x$ 不是 A 中的零因子。（令 I 为 $\mathrm{gr}_{\mathfrak{m}}(\mathbf{A})$ 的齐次理想，由 $\eta \in \mathrm{gr}_{\mathfrak{m}}(\mathbf{A})$ 中满足 $\xi\eta = 0$ 的元素构成。考虑 A 的理想 $\mathrm{N}_n = \mathfrak{m}^{\nu+n}:x$，以及从 $\mathrm{I}_n$ 到 $\mathrm{N}_{n+1}/\mathfrak{m}^{n+1}$ 的映射，它将 $\eta \in \mathrm{I}_n$ 送到模 $\mathfrak{m}^{n+1}$ 下的、元素 $y \in A$ 提升 $\eta$ 后的类。我们将证明它是单射，并由此推出不等式

$$
\operatorname{long} _ {\mathbf {A} / \mathfrak {m}} (\mathbf {I} _ {n}) \leqslant \operatorname{long} _ {\mathbf {A} / \mathfrak {m}} (\mathbf {N} _ {n + 1} / \mathfrak {m} ^ {n + 1});\tag{i}
$$

此外，我们将证明等式

$$
(1 - \mathrm{T} ^ {\mathrm{v}}) \mathrm{H} _ {\mathrm{A}} ^ {(1)} = \mathrm{T} ^ {- \mathrm{v}} \mathrm{H} _ {\mathrm{A} / x \mathrm{A}} ^ {(1)} - \sum_ {n \geqslant \mathrm{v}} \operatorname{long} _ {\mathrm{A} / \mathfrak {m}} (\mathrm{N} _ {n} / \mathfrak {m} ^ {n}). \mathrm{T} ^ {n}.\tag{ii}
$$

最后注意到，$\xi$ 是零因子当且仅当 I $\neq$ \{0\}；利用上一习题，由 (i) 推出 $\sum_{n\geqslant 0}\mathrm{long}_{\mathrm{A / m}}(\mathbf{N}_{n + 1} / \mathfrak{m}^{n + 1})$ $\mathbf{T}^n = \frac{\mathbf{S}(\mathbf{T})}{(1 - \mathbf{T})^\nu}$，其中 $\mathbf{S}(1)\neq 0$，并由 (ii) 得到不等式 $e_{\mathfrak{m}}(\mathbf{A} / x\mathbf{A}) > e_{\mathfrak{m}}(\mathbf{A})$。c) 设 $(x_{1},\dots,x_{s})$ 为极大理想 m 中元素组成的序列。假设 $x_{i}\in \mathfrak{m}^{\nu_i}$ 且 $x_{i}\notin \mathfrak{m}^{\nu_i + 1}$，并令 $\xi_{i}$ 为 $x_{i}$ 在 $\mathfrak{m}^{\nu_i} / \mathfrak{m}^{\nu_i + 1}$ 中的类。证明有 $e_{\mathfrak{m}}(\mathbf{A} / x)\geqslant e_{\mathfrak{m}}(\mathbf{A})\nu_{1}\dots \nu_{s}$，且等号成立当且仅当序列 $(\xi_1,\dots,\xi_s)$ 在环 $\mathrm{gr}_{\mathfrak{m}}(\mathbf{A})$ 中是完全相交的。在此情形下，$\mathrm{gr}_{\mathfrak{m}}(\mathbf{A} / x)$ 与 $(\mathrm{gr}_{\mathfrak{m}}(\mathbf{A}))/\xi$ 之间有分次环同构，其中 $\mathbf{x} = \sum_{i}x_{i}\mathbf{A}$，$\xi = \sum_{i}\xi_{i}\mathrm{gr}_{\mathfrak{m}}(\mathbf{A})$。

## 解答

**a)** 先用完备化不改变相伴分次环，以 Cohen 结构定理取一个完备正则局部环 $(S,\mathfrak n)$ 满到 $\widehat A$，记核为 $J$。有 $\operatorname{gr}_{\mathfrak n}S=k[\mathbf Y]$，且它对 $\operatorname{gr}_{\mathfrak m}A$ 的齐次满射的核是 $J$ 的初始理想。因为目标是标准分次完全相交环，该核可由齐次正则序列生成。具体地，任两个标准多项式表示在去掉核中的一次线性变量后，都是用目标一次空间的一组基生成，因而由线性换元对应。一个完全相交初始理想可选最小齐次生成组包含其一次部分的基，这组仍是正则序列（在齐次极大理想处比较最小生成组或 Koszul 复形）；去掉这些线性变量保留该性质。再加上表示中的多余线性变量即得所称核。

将其正则生成元逐项升成 $f_i\in J$。一个有正则初始形式的元素是正则元，且取商的相伴分次为模掉该初始形式：因为任意非零 $y$ 有 $\operatorname{ord}(yf)=\operatorname{ord}y+\operatorname{ord}f$，故主理想的初始理想正是该初始形式生成的理想。逐次取商可施此论证，得到 $f_i$ 正则且 $S/(f_i)$ 与 $\widehat A$ 的相伴分次同构。二者之间的满射因此单射（任何非零核元素在分离过滤中有非零初始形式），故 $J=(f_i)$。

**b)** 首先给统一的长度式。写 $L_D(n)=\ell(D/\mathfrak m^nD)$，$N_n=(\mathfrak m^{n+\nu}:x)$。乘 $x$ 的短复形给
$$
L_{A/xA}(n+\nu)=L_A(n+\nu)-L_A(n)+\ell(N_n/\mathfrak m^n).
$$
又题示注入 $I_n\hookrightarrow N_{n+1}/\mathfrak m^{n+1}$ 确实成立：提升 $y$ 乘 $x$ 落在 $\mathfrak m^{n+\nu+1}$，且两提升只差 $\mathfrak m^{n+1}$。这也给所述级数关系的正确指标。若 $S_D(T)=\sum_{n\ge0}L_D(n)T^n$、$C(T)=\sum_{n\ge0}\ell(N_n/\mathfrak m^n)T^n$，则
$$
S_{A/xA}=(1-T^\nu)S_A+T^\nu C ;
$$
求和时低于 $\nu$ 的两组长度相同，故抵消。

若 $\xi$ 正则，由 a) 的阶数等式得 $x$ 正则、相伴分次商同构及 $C=0$，故比较最高项得到 $e(A/xA)=\nu e(A)$。

若 b) 延续 a) 的相伴分次完全相交假设，反向也成立。此时 $A$ 为 Cohen–Macaulay，且非零的 $I$ 由习题 3 为满维。若 $\dim(A/xA)=\dim A-1=d-1$，则 $\ell(I_n)$ 的首项为正的 $n^{d-1}$ 级，注入与长度式给 $e(A/xA)>\nu e(A)$。若 $\dim(A/xA)=d$，非零理想 $xA$ 在等维无嵌入素的 $A$ 中为满维，故由重数可加性 $e(A/xA)=e(A)-e(xA)<e(A)\le\nu e(A)$。两种情形都不可能等号。严格大于式只适用于降维一的情形。

若 b) 读作没有 a) 的条件，等号判据本身可失败：取下一题的 $A=k[[X,Y,Z]]/(XY,XZ)$ 及 $x=X$，则 $\nu=1$、$e(A)=1=e(A/xA)$，但 $X^*$ 为零因子。

**c)** 按字面，任意序列的下界也不成立。例如在 $k[[t]]$ 取 $(t^2,t^2)$，商的重数为 $2$，右端为 $4$。一个成立的版本是延续 a) 的完全相交假设，并要求 $x_i$ 为部分参数序列。逐步在 $A/(x_1,\ldots,x_{i-1})$ 内考察 $x_i$，其实际次数 $\mu_i\ge\nu_i$。这些取商每步降维一，长度式的非负性给每步 $e_i\ge\mu_i e_{i-1}$，不需要此时的相伴分次仍完全相交。若总等号成立，每步均等号且 $\mu_i=\nu_i$。从第一步起用 b) 的逆向，则各 $\xi_i$ 逐次为分次商的正则元，相伴分次商逐步按 a) 识别，且各步仍为完全相交，从而可继续归纳。反之若各初始形式为正则序列，a)、b) 的正向逐步给等号和所述分次同构。

---
