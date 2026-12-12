## 题面

**第 20 题**

设 A 为诺特环，M 为有限生成的 A-模，$q_{1}, \ldots, q_{k}$ 为 A 的理想，且对于每个 i，$M/q_{i}M$ 具有有限长度。假设 $M \neq 0$，并置 $d = \dim_{\mathbf{A}}(\mathbf{M})$。a) 证明 $M/q_{1}^{n_{1}} \ldots q_{k}^{n_{k}}M$ 对每个由正整数组成的 k-元组 $(n_{1}, \ldots, n_{k})$ 都具有有限长度。

**b)** 考虑类型为 $\mathbf{N}^k$ 的分次环 H，使得

$$
\mathrm{H} _ {n _ {1}, \dots , n _ {k}} = \mathfrak {q} _ {1} ^ {n _ {1}} \mathfrak {q} _ {2} ^ {n _ {2}} \dots \mathfrak {q} _ {k} ^ {n _ {k}} / \mathfrak {q} _ {1} ^ {n _ {1} + 1} \mathfrak {q} _ {2} ^ {n _ {2}} \dots \mathfrak {q} _ {k} ^ {n _ {k}},
$$

以及分次 H-模 N，使得

$$
\mathrm{N} _ {n _ {1}, \dots , n _ {k}} = \mathrm{q} _ {1} ^ {n _ {1}} \mathrm{q} _ {2} ^ {n _ {2}} \dots \mathrm{q} _ {k} ^ {n _ {k}} \mathrm{M} / \mathrm{q} _ {1} ^ {n _ {1} + 1} \mathrm{q} _ {2} ^ {n _ {2}} \dots \mathrm{q} _ {k} ^ {n _ {k}} \mathrm{M};
$$

证明 N 是有限生成的分次 H-模，由 $N_{0,\ldots,0}$ 及有限个次数为 $\mathbf{Z}^{k}$ 的标准基向量的元素生成。

由此推出，存在多项式 $\mathbf{Q}(\mathrm{T}) \in \mathbf{Z}[\mathrm{T}_1,..,\mathrm{T}_k]$ 及整数 $s_1 \geqslant 1, ..., s_k \geqslant 1$，使得有

$$
\sum_ {n \in \mathbb {N} ^ {k}} \operatorname{long} _ {\mathrm{A}} (\mathrm{H} _ {n}). \mathrm{T} ^ {n} = \frac {\mathrm{Q} (\mathrm{T})}{(1 - \mathrm{T} _ {1}) ^ {s _ {1}} \dots (1 - \mathrm{T} _ {k}) ^ {s _ {k}}}.
$$

（我们对 d 使用归纳法。）

**c)** 由此，通过将 § 6, no. 1 的结果延拓到 $\mathbf{Z}((\mathrm{T}_{1},\ldots,\mathrm{T}_{k}))$，推出存在整数 $c(\alpha_{1},\ldots,\alpha_{k})$，对应于序列 $(\alpha_{1},\ldots,\alpha_{k})$，其中 $|\alpha| = \sum_{i=1}^{k}\alpha_{i} = d$，使得有

$$
e _ {\mathfrak {q} _ {1} ^ {\nu_ {1}} \dots \mathfrak {q} _ {k} ^ {\nu_ {k}}} (\mathbf {M}) = \sum_ {| \alpha | = d} \frac {d !}{\alpha_ {1} ! \dots \alpha_ {k} !} c (\alpha_ {1},..., \alpha_ {k}) v _ {1} ^ {\alpha_ {1}}... v _ {k} ^ {\alpha_ {k}}
$$

其中 $(\mathbf{v}_1,\dots,\mathbf{v}_k)$ 属于 $\mathbf{N}^k$

**d)** 现在假设 A 是剩余域为无限域 κ 的局部环。利用分次 H-模 N 的表面元素的存在性，证明有

$$
c (\alpha_ {1}, \dots , \alpha_ {k}) = \inf _ {\mathbf {q} _ {\alpha}} (e _ {\mathbf {q} _ {\alpha}} (\mathbf {M}))
$$

其中 $q_{\alpha}$ 遍历 A 的理想集，这些理想分别由 $\alpha_{1}$ 个 $q_{1}$ 中的元素、$\alpha_{2}$ 个 $q_{2}$ 中的元素、…、$\alpha_{k}$ 个 $q_{k}$ 中的元素生成。有时我们将 $e(\mathbf{q}_{1}^{[\alpha_{1}]} + \cdots + \mathbf{q}_{k}^{[\alpha_{k}]}; \mathbf{M})$ 记为整数 $c(\alpha_{1}, \ldots, \alpha_{k})$；当 M = A 时，简写为 $e(\mathbf{q}_{1}^{[\alpha_{1}]} + \cdots + \mathbf{q}_{k}^{[\alpha_{k}]})$。e) 证明等式

$$
e _ {\mathfrak {q} _ {1}, \mathfrak {q} _ {2}} (\mathbf {M}) = \sum_ {i = 1} ^ {d} \binom {d} {i} e (\mathfrak {q} _ {1} ^ {[ i ]} + \mathfrak {q} _ {2} ^ {[ d - i ]}; \mathbf {M}).
$$

**f)** 证明有：

$$
e \left(\overline {{{\mathfrak {q}}}} _ {1} ^ {[ \alpha_ {1} ]} + \dots + \overline {{{\mathfrak {q}}}} _ {k} ^ {[ \alpha_ {k} ]}; \mathrm{M}\right) = e \left(\mathfrak {q} _ {1} ^ {[ \alpha_ {1} ]} + \dots + \mathfrak {q} _ {k} ^ {[ \alpha_ {k} ]}; \mathrm{M}\right)
$$

其中 $\overline{\mathfrak{q}}_{i}$ 表示理想 $\mathfrak{q}_{i}$ 在 A 中的整闭包（参见习题 19）。

## 解答

记 $I(\mathbf n)=\prod_i\mathfrak q_i^{n_i}$，$\ell$ 为长度，$\mathbf e_i$ 为第 $i$ 个单位向量。

**a)** 对有限模 $M$，$\operatorname{Supp}(M/IM)=\operatorname{Supp}M\cap V(I)$，由局部化后使用 Nakayama 引理得到。因此当 $n_i>0$ 时，$\operatorname{Supp}(M/I(\mathbf n)M)$ 是各 $\operatorname{Supp}(M/\mathfrak q_iM)$ 的并，只有有限个极大理想。该商有限生成，故具有有限长度。这个论证也允许部分 $n_i=0$，只保留有正指数的指标。

**b)** 多分次 Rees 环 $\mathcal R=\bigoplus_{\mathbf n} I(\mathbf n)\mathbf T^{\mathbf n}$ 由有限个次数为 $\mathbf e_i$ 的元素在 $A$ 上生成，而 $\bigoplus_{\mathbf n}I(\mathbf n)M\mathbf T^{\mathbf n}$ 由 $M$ 的零次部分生成。$H=\mathcal R/\mathfrak q_1\mathcal R$，$N$ 是上述 Rees 模模去 $\mathfrak q_1$ 所得，所以 $N$ 实际上只需 $N_{\mathbf 0}$ 就能生成。每个 $N_{\mathbf n}$ 是 $M/I(\mathbf n+\mathbf e_1)M$ 的子模，故有限长。也可把系数环换为 $A/\operatorname{Ann}M$，这时再模 $\mathfrak q_1$ 是 Artin 环，因为其谱等于 $\operatorname{Supp}(M/\mathfrak q_1M)$。在该 Artin 环上，用各 $\mathbf e_i$ 次生成元以多项式环作用于 $N$，逐个变量运用乘变量的正合列，得到
$$
\sum_{\mathbf n}\ell(N_{\mathbf n})\mathbf T^{\mathbf n}
=\frac{Q(\mathbf T)}{\prod_i(1-T_i)^{s_i}},\qquad Q\in\mathbb Z[\mathbf T].
$$
原版左边确实写 $H_{\mathbf n}$，但一般须改成 $N_{\mathbf n}$，或先把 $A$ 换为 $A/\operatorname{Ann}M$ 再对修改后的 $H$ 论证。例如 $A=k[[x,y]]$、$M=A/(x)$、$\mathfrak q_1=(y)$ 时，$M/\mathfrak q_1M=k$，而 $H_0=k[[x]]$ 的长度无限。

**c)** 令 $N^{(i)}$ 表示 b) 的构造中用 $\mathfrak q_i$ 代替 $\mathfrak q_1$ 得到的模。令 $F(\mathbf n)=\ell(M/I(\mathbf n)M)$。依次增加每个坐标，逐次取商给出
$$
F(\mathbf n)=\sum_{i=1}^k\sum_{r=0}^{n_i-1}
\ell\!\left(N^{(i)}_{(n_1,\ldots,n_{i-1},r,0,\ldots,0)}\right).
$$
对右边第 $i$ 项，先只用前 $i$ 个指标的 Rees 环和模。其 Hilbert 级数与 b) 同形，而对第 $i$ 坐标作上述部分和，只是再乘 $T_i/(1-T_i)$。展开 $1/(1-T_i)^s$ 的系数，知 $F(\mathbf n)$ 在每个 $n_i$ 都充分大时等于一个有理系数多项式 $P(\mathbf n)$。

记 $d=\dim_A M$。书中重数的通常定义还要求所用理想包含于 Jacobson 根基，可在 $A/\operatorname{Ann}M$ 中施加这个条件；局部情形只需各 $\mathfrak q_i$ 为真理想。在此条件下 $d$ 有限，且正整数方向 $\mathbf n=t\boldsymbol\nu$ 上，$P(t\boldsymbol\nu)$ 是 $I(\boldsymbol\nu)$ 的 Hilbert–Samuel 多项式，次数为 $d$。若 $P$ 的总次数大于 $d$，最高次齐次项将在所有正整数方向为零，从而恒为零，矛盾。故总次数为 $d$。在充分大的整数格上用各坐标的二项式多项式 $\binom{n_i-N_i}{\alpha_i}$ 作基，系数是迭代有限差分在 $\mathbf N$ 处的值，均为整数。于是顶次部分写成
$$
P_d(\mathbf n)=\sum_{|\alpha|=d}c(\alpha)\frac{\mathbf n^\alpha}{\alpha_1!\cdots\alpha_k!},
\qquad c(\alpha)\in\mathbb Z.
$$
令 $\mathbf n=t\boldsymbol\nu$ 并比较 $t^d$ 系数，便得到所求式。若某些 $\nu_i=0$ 但 $\boldsymbol\nu\ne0$，取固定的充分大的 $\mathbf b$：$I(\boldsymbol\nu)$ 与 $I(\mathbf b)$ 在 $\operatorname{Supp}M$ 上有同一零点集，故存在 $s$ 使 $I(\boldsymbol\nu)^sM\subset I(\mathbf b)M$。于是
$$
\ell(M/I(\boldsymbol\nu)^tM)\le F(t\boldsymbol\nu+\mathbf b)
\le \ell(M/I(\boldsymbol\nu)^{t+s}M),
$$
比较首项仍得相同公式。全零向量给出单位理想，通常不在重数定义的范围内。若只保留题印的有限长度条件，对于正整数方向，可把 $e_I$ 理解为 $\ell(M/I^tM)$ 在次数 $d$ 的归一化系数（允许为零）。此时在有限多个支集中的极大理想处分别计算，知道每条正方向的次数都不超过 $d$，同样证明等式在正方向成立；但不能保证通常定义的 $e_I$ 存在，例如 $\mathfrak q_i=A$ 就不在定义范围内。

**d)** 设 $(A,\mathfrak m)$ 局部、剩余域无限，各 $\mathfrak q_i$ 为真理想。下确界取在所选 $d$ 个元素生成的理想 $J$ 满足 $\ell(M/JM)<\infty$ 的那些选择上；其他选择的重数无定义。例如即使每个 $\mathfrak q_i=\mathfrak m$，取全部为零也未必给出这种理想。证明一个表面元素引理，然后证明所得值最小。$d=0$ 时空的参数列给出 $e_{(0)}(M)=\ell(M)$，已是结论。

先固定一个方向 $i$。可以选取一个一般的 $x\in\mathfrak q_i$，使 $0:_Mx$ 有限长，且当 $\mathbf n$ 的所有坐标充分大时，
$$
xM\cap I(\mathbf n)M=xI(\mathbf n-\mathbf e_i)M. \tag{1}
$$
为此在 $N^{(j)}$（$1\le j\le k$）上同时要求乘以 $xT_i$ 在充分大的多次数单射。每个模的相关素理想有限。只需避开不含 $\mathcal R_{++}=(\mathcal R_{(1,\ldots,1)})$ 的相关素理想，因为核若只有含 $\mathcal R_{++}$ 的相关素理想，就被它的某一幂零化，高多次数皆零。在须避开的每个素理想里，$\mathcal R_{\mathbf e_i}$ 都未被全部包含，否则它也包含由各单位次数相乘生成的 $\mathcal R_{(1,\ldots,1)}$。这些条件在 $\mathfrak q_i/\mathfrak m\mathfrak q_i$ 中排除有限个真线性子空间。同时避开 $M$ 的非极大相关素理想（$\mathfrak q_i$ 在它们中都不全落入），就使 $0:_Mx$ 有限长。无限剩余域保证可作这些选择。

为证 (1)，$\bigoplus_{\mathbf n}(xM\cap I(\mathbf n)M)\mathbf T^{\mathbf n}$ 是有限 Rees 模的子模，故由有限个次数生成。因此有固定多重指标 $\mathbf c\ge\mathbf e_i$，对大 $\mathbf n$ 有 $xM\cap I(\mathbf n)M\subset xI(\mathbf n-\mathbf c)M$。写其中的元素为 $xu$，$u\in I(\mathbf a)M$、初始 $\mathbf a=\mathbf n-\mathbf c$。若 $a_j<n_j-(\mathbf e_i)_j$，则 $xu\in I(\mathbf a+\mathbf e_i+\mathbf e_j)M$。由 $N^{(j)}$ 上的单射，$u\in I(\mathbf a+\mathbf e_j)M$。逐步增加各坐标至 $\mathbf n-\mathbf e_i$ 即得 (1)，反向包含直接成立。

设 $\bar M=M/xM$。乘法正合列、(1) 以及 $I(\mathbf n-\mathbf e_i)M\cap(0:_Mx)=0$（有限长及 Krull 交定理）给出
$$
P_{\bar M}(\mathbf n)=P_M(\mathbf n)-P_M(\mathbf n-\mathbf e_i)+\ell(0:_Mx).
$$
若 $\dim M>1$，那么 $\dim\bar M=\dim M-1$，且最高次部分就是对 $n_i$ 求导所得。因此当 $\alpha_i>0$ 时 $c_{\bar M}(\alpha-\mathbf e_i)=c_M(\alpha)$。若 $\dim M=1$，该等式改写成
$$
c_M(\mathbf e_i)=\ell(M/xM)-\ell(0:_Mx)=e_{(x)}(M);
$$
末一等式也可由对诸 $x^rM$ 使用同样的乘法正合列得到。

按 $\alpha_i$ 的要求依次选一般元素，每次在当前的商模上应用上述步骤，得到一个参数理想 $J_{\rm gen}$。反复降维给出 $e_{J_{\rm gen}}(M)=c_M(\alpha)$。证明这里的重数可以逐次降维：对一组参数，重数是该列 Koszul 复形的 Euler 示性数；剥离第一个 $x$ 后得到在 $M/xM$ 与在 $0:_Mx$ 上用余下参数计算的两个示性数之差。若仍有余下参数，有限长模 $0:_Mx$ 的 Koszul 示性数是零（交替项长度之和为 $(1-1)^{d-1}\ell(0:_Mx)$）；只剩最后一个元素时就使用前面的一维公式。这个论证也说明同样的结论适用于系数取独立不定元的一般选择，先对每一行参数选择，再逐次把域扩张到剩下的系数变量。

最后比较任意合格选择 $J$ 与一般选择。将其生成元 $a_l$ 变形为
$$
a_l+T\sum_j U_{lj}b_{lj},
$$
其中 $b_{lj}$ 为相应 $\mathfrak q_i$ 的固定生成元，$U_{lj},T$ 独立。记 $D=A[\mathbf U]_{\mathfrak m A[\mathbf U]}$、$C=D[T]_{(\mathfrak m_D,T)}$。在 $T=0$ 恢复 $J$（延标量到 $D$）；在 $C_{\mathfrak m_DC}$ 中系数是一般的，所以得到上述 $J_{\rm gen}$。两种剩余域扩张都保持有限模长度。给定 $r>0$，取 $s$ 足够大，使在这两个纤维上将 $M$ 再模去 $\mathfrak m^s M$ 不改变模对应理想 $r$ 次幂的商。令 $L$ 为 $M\otimes_A C$ 模去变形理想的 $r$ 次幂及 $\mathfrak m^s$ 所成的商。它的支集在 $V(\mathfrak m_DC)$ 中，维数至多 $1$。$T$ 的次数 $1$ 重数等于 $\ell_{C_{\mathfrak m_DC}}(L_{\mathfrak m_DC})$，由重数结合公式及 $C/\mathfrak m_DC=\kappa_D[T]_{(T)}$ 的重数为 $1$ 得到。且 $\ell_C(L/TL)$ 至少为这个数，因为每个 $T^jL/T^{j+1}L$ 都是 $L/TL$ 的商。于是
$$
\ell(M_{\rm gen}/J_{\rm gen}^rM_{\rm gen})\le \ell(M/J^rM).
$$
比较 $r^d$ 的系数，得 $c_M(\alpha)\le e_J(M)$。结合一般选择达到此值，得到下确界等式。

**e)** 法文原版左侧为乘积理想，但和式漏了 $i=0$ 项。由 c) 取 $k=2$、$\nu_1=\nu_2=1$，
$$
e_{\mathfrak q_1\mathfrak q_2}(M)=\sum_{i=0}^{d}\binom di
e(\mathfrak q_1^{[i]}+\mathfrak q_2^{[d-i]};M).
$$
例如在 DVR 上取 $M=A$、$\mathfrak q_1=\mathfrak q_2=\mathfrak m$，左边为 $2$，从 $i=1$ 起的右边为 $1$。即使把题面的逗号解释为理想和，该等式也一般不成立：取 $\mathfrak q_1=\mathfrak m^2,\mathfrak q_2=\mathfrak m$，和的重数是 $1$，从 $i=1$ 起的右边是 $2$。

**f)** 置 $\mathfrak q_i'=\overline{\mathfrak q_i}$。各理想的 Rees 代数有限扩张给出 $\mathfrak q_i'{}^{r_i+t}=\mathfrak q_i^t\mathfrak q_i'{}^{r_i}$（$t\ge0$，取 $r_i$ 至少为有限组分次生成元的次数）。故对正整数方向 $\boldsymbol\nu$，可统一取 $s$，使
$$
\prod_i\mathfrak q_i'{}^{\nu_i(t+s)}
\subset \prod_i\mathfrak q_i^{\nu_i t}
\subset \prod_i\mathfrak q_i'{}^{\nu_i t}.
$$
比较相应商长度的 $t^d$ 系数，知该方向的重数不变。由 c)，两组理想对应的齐次重数多项式在全部正整数方向相同，故各混合系数相同。

---
