## 题面

**第 9 题**

在以下习题中，用 B* 表示 A-模 Hom $_{A}$(B, A)，并赋予其自然的 B-模结构。

设 A 为环，n 为整数，S 为代数 $A[X_{1},\ldots,X_{n}]$（相应地，$A[[X_{1},\ldots,X_{n}]]$），a 为 S 的一个由对 S 完全割的序列 $\mathbf{P}=(\mathbf{P}_{1},\ldots,\mathbf{P}_{n})$ 生成的理想。令 $B=S/a$，并用 $\pi$ 表示 S 到 S/a 上的典范同态。假设 A-模 B 是有限型自由的。我们旨在证明 B-模 $B^{*}$ 是秩 1 自由的，且 B 在 A 上的微差理想由 $\pi(\det(\frac{\partial P_{i}}{\partial X_{j}}))$ 生成。

**a)** 令 $C = S \otimes_{A} B$，并令 $\xi_{i} = X_{i} \otimes 1 - 1 \otimes \pi(X_{i})$（$1 \leqslant i \leqslant n$）。用 $\varphi : C \to B$ 表示满足 $\varphi(P \otimes b) = \pi(P)b$ 的 A-代数同态。证明 $\varphi$ 的核由序列 $\boldsymbol{\xi} = (\xi_{1}, \ldots, \xi_{n})$ 生成，且该序列对 C 是完全割的。

**b)** 设 $(c_{ij}) \in \mathbf{M}_{n}(\mathbf{C})$ 为满足 $P_{i} \otimes 1 = \sum_{j} c_{ij} \xi_{j}$ 的矩阵。证明等式 $\pi(\frac{\partial P_{i}}{\partial X_{j}}) = \varphi(c_{ij})$。

**c)** 矩阵 $(c_{ij})$ 定义复形的一个态射 $\mathbf{K}_{\bullet}(\mathbf{P},\mathrm{C})\to\mathbf{K}_{\bullet}(\boldsymbol{\xi},\mathrm{C})$（A, X, 第~151 页），从而给出 S-模复形的一个态射 $u:\mathbf{K}_{\bullet}(\mathbf{P},\mathrm{S})\to\mathbf{K}_{\bullet}(\boldsymbol{\xi},\mathrm{C})$。同态 $u_{n}:S\to C$ 把 $1_{S}$ 映到 C 的元素 $d=\det(c_{ij})$。

**d)** 设 $v: \mathrm{Hom}_{\mathrm{S}}(\mathrm{C}, \mathrm{S}) \otimes_{\mathrm{C}} \mathrm{B} \to \mathrm{B}$ 为满足 $v(f \otimes 1) = \pi(f(d))$ 的 B-线性同态；证明 $v$ 是同构（把 $v$ 与 $\mathrm{H}^n(\mathrm{Homgr}_{\mathrm{S}}(u, 1_{\mathrm{S}}))$ 等同，并注意复形 $\mathbf{K}_{\bullet}(\mathbf{P}, \mathrm{S})$ 与 $\mathbf{K}_{\bullet}(\boldsymbol{\xi}, \mathrm{C})$ 中的每一个都给出 B 的一个由有限型自由 S-模组成的分解）。

**e)** 考虑复合映射 $t: \mathrm{Hom}_{\mathrm{A}}(\mathrm{B}, \mathrm{A}) \to \mathrm{Hom}_{\mathrm{S}}(\mathrm{C}, \mathrm{S}) \to \mathrm{B}$，其中第一个箭头由纯量扩张得到，第二个由 $v$ 得到。证明 $t$ 是 B-线性且双射的（把 $\mathrm{Hom}_{\mathrm{S}}(\mathrm{C}, \mathrm{S})$ 与 $\mathrm{Hom}_{\mathrm{A}}(\mathrm{B}, \mathrm{A}) \otimes_{\mathrm{B}} \mathrm{C}$ 等同）。

**f)** 证明公式 $t(\mathrm{Tr}_{\mathrm{B / A}}) = \varphi (d)$（用 $d$ 与 $\mathrm{Tr}_{\mathrm{B / A}}$ 由 B 的一个基及 $\mathrm{B}^*$ 的对偶基表出，参见习题 7, a)）。

**g)** 由 b)、e) 与 f) 推出 B 在 A 上的微差理想由 $\pi(\det(\frac{\partial P_i}{\partial X_j}))$ 生成。

## 解答

**a)** 对多项式，$C=B[X_1,\ldots,X_n]$，逐项代 $X_i=b_i=\pi(X_i)$ 的核由 $X_i-b_i$ 生成，各差在模掉之前差后仍是首一线性非零因子。幂级数情形也可代值，因为已经有 $\pi$，且 $B$ 有限自由于 $A$，所以 $C=B[[X_1,\ldots,X_n]]$。更具体地，要消掉变量 $X_i$，先把相应系数看作 $B[[Y_i]]=B\otimes_A A[[Y_i]]$，用 $\pi|_{A[[X_i]]}$ 给这个系数环到 $B$ 的映射，然后逐个其余变量取系数。对一变量 $f$，形式差商
$$
D f(X,Y)=\frac{f(X)-f(Y)}{X-Y}\in B[[X,Y]]
$$
逐系数在 $Y=b_i$ 代值后给 $f(X)-f(b_i)=(X-b_i)D_b f(X)$，并且 $D_b((X-b_i)f)=f$，因差商乘法展开中的余项含 $Y-b_i$。故该差是非零因子且其商正是消去此变量所得环。逐变量重复时这些代值与原 $\varphi$ 相容，可用同一多变量差商身份核对（或对 $f\in S$ 直接在第二组变量上用 $\pi$），所以核正是诸差并且它们完全割。

**b)** 在 $C$ 对第一因子的 $X_j$ 作形式偏导，第二因子视为常数，再应用 $\varphi$。因各 $\xi_j$ 的值为零，乘积求导只剩 $\varphi(c_{ij})$，即所求。

**c)** 在次数一将 $P_i$ 的外基送到 $\sum_j c_{ij}$ 倍的 $\xi_j$ 外基。与 Koszul 微分相容，由外幂扩至各次数。顶外幂作用显然为乘行列式 $d$，再从 $S$ 向 $C$ 基变换即给 $u_n(1)=d$。底层诱导 $B$ 的恒等。

**d)** $C$ 有限自由于 $S$，a) 的 Koszul 复形以及源 Koszul 复形都是 $B$ 的自由 $S$-分解。链映射提升恒等，故对偶在 $\operatorname{Ext}^n_S(B,S)$ 诱导同构。源顶次上同调为 $B$，目标顶次上同调为 $\operatorname{Hom}_S(C,S)$ 模 $\boldsymbol\xi$ 倍数，即题中的张量。按 c)，顶端对偶在 $f$ 上取 $\pi(f(d))$，故该同构就是 $v$。

**e)** 有自然 $C$-线性识别 $\operatorname{Hom}_S(C,S)\simeq B^*\otimes_B C$（亦即 $B^*\otimes_A S$，第二个因子 $B$ 按对偶上的乘法作用）。模 $\ker\varphi$ 后正好得到 $B^*$。由 d) 的 $v$ 给出的复合 $t$ 因而 $B$-线性且为双射。

**f)** 对基及对偶基写 $d=\sum_i s_i\otimes e_i$。公式 d) 给 $t(e_i^*)=\pi(s_i)$，所以习题 7 和 $B$-线性给
$t(\operatorname{Tr})=\sum_i e_i t(e_i^*)=\sum_i\pi(s_i)e_i=\varphi(d)$。

**g)** 取 $\ell=t^{-1}(1)$ 为 $B^*$ 的基，f) 给微差的生成元即 $\varphi(d)$。再用 b) 把矩阵的每一项代值即题称 Jacobian 行列式。

---
