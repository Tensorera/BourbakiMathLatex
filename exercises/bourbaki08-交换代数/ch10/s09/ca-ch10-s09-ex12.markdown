## 题面

**第 12 题**

设 $k$ 为域，R 为一个 $k$-分次代数，型为 $\mathbf{N}$，满足 $\mathrm{R}_0 = k$ 且 R 是维数 $d$ 的 Macaulay 环。对每个有限生成的分次 R-模 M，用 $\mathrm{P}_{\mathrm{M}}(\mathrm{T})$ 表示 Poincaré 级数 $\sum_{i} (\dim_k \mathrm{M}_i) \mathrm{T}^i$，并令 $\mathrm{Q}_{\mathrm{M}}(\mathrm{T}) = (1 - \mathrm{T})^{\dim(M)} \mathrm{P}_{\mathrm{M}}(\mathrm{T})$；它是 $\mathbf{Z}[\mathrm{T}, \mathrm{T}^{-1}]$ 中的元素（VIII, § 6, 第 3 节, 命题 5）。

**a)** 设 $\Omega$ 为对偶化 R-模；证明 $\Omega$ 具有一个分次 R-模结构，使得 $Q_{\Omega}(T) = (-1)^{d} Q_{\mathbb{R}}(T^{-1})$（把 R 写成多项式代数 $A = k[X_1, \ldots, X_n]$ 的商，其中 $\deg(X_i) = d_i$；若 L 是 A-模 R 的一个分次自由分解，注意复形 $\mathrm{Homgr}_{\mathrm{A}}(\mathrm{L}, \mathrm{A})(-d)$ 定义了 $\Omega$ 的一个这样的结构，并利用 VIII, § 4, 第 2 节的例 3）。

**b)** 假设 R 是 Gorenstein 环；证明存在整数 $a \in \mathbf{Z}$ 满足 $\mathrm{Q}_{\mathbb{R}}(\mathrm{T}^{-1}) = (-1)^{d}\mathrm{T}^{a}\mathrm{Q}_{\mathbb{R}}(\mathrm{T})$。

**c)** 假设 R 是整环，且存在整数 $a \in \mathbf{Z}$ 使得 $\mathrm{Q}_{\mathrm{R}}(\mathrm{T}^{-1}) = (-1)^{d}\mathrm{T}^{a}\mathrm{Q}_{\mathrm{R}}(\mathrm{T})$。证明 R 是 Gorenstein 环（赋予 $\Omega$ 一个使 $\mathrm{Q}_{\Omega} = \mathrm{Q}_{\mathrm{R}}$ 的分次结构，并证明 $\Omega_{0}$ 的一个非零元素构成 $\Omega$ 的基）。

**d)** 设 R 为分次 k-代数 $k[X,Y]/(X^{3},XY,Y^{2})$；证明有 $Q_{R}(T^{-1}) = T^{-2}Q_{R}(T')$，但 R 不是 Gorenstein 环。

## 解答

**a)** 题中符号对应的是 Poincaré 级数 $P$ 的公式。对所定义的 $Q$，正确公式是
$$
P_{\omega_R}(T)=(-1)^dP_R(T^{-1}),\qquad
Q_{\omega_R}(T)=T^dQ_R(T^{-1})
$$
（使用下面的规范分次）。例如 $R=k[X]$、$\deg X=1$ 时 $Q_R=1$，原式要求对偶化模的 Hilbert 分子为 $-1$，任何移位均不可能。

具体地，写 $A=k[X_1,\ldots,X_n]$、$\deg X_i=d_i>0$、$s=\sum_i d_i$，并约定 $A(-u)$ 的生成元在次数 $u$。令 $c=n-d$，取有限分次自由分解 $F$。规范分次对偶化模为 $\omega_R=\operatorname{Ext}_A^c(R,A(-s))$，其余 Ext 消失（Cohen–Macaulay 商的换环定理，或对齐次极大理想用深度再对各分次模检验）。写 $F_i=\bigoplus_j A(-a_{ij})$，则
$$
P_R(T)=\frac{\sum_{i,j}(-1)^iT^{a_{ij}}}{\prod_\ell(1-T^{d_\ell})},
\qquad
P_{\omega_R}(T)=(-1)^c\frac{\sum_{i,j}(-1)^iT^{s-a_{ij}}}{\prod_\ell(1-T^{d_\ell})}.
$$
将前式代入 $T^{-1}$ 得 $P_{\omega_R}(T)=(-1)^dP_R(T^{-1})$，再乘 $(1-T)^d$ 得上述 $Q$ 式。

此外，任意未分次的对偶化模也可以相差一个不可分次的可逆模，故构造适用于所选的规范对偶化模。例取 $R=k[t^2,t^3]$，其为 Gorenstein，令 $L=\{f\in k[t]:f'(0)=f(0)\}$。这是可逆的 $R$-模：在原点可用 $1+t$ 生成，因为 $f/(1+t)$ 可用 $1-t$ 通分成在原点分母可逆且分子分母均无一次项的表达式；离开原点 $t^2$ 可逆，有 $L=R=k[t]$（均在该开集局部化）。若 $L=Rg$，扩至 $k[t]$ 后，$1+t$ 和 $t^2$ 互素，所以 $g$ 是非零常数，这与 $g\in L$ 矛盾。任一有限分次可逆模在齐次极大理想只有一个极小生成元，分次 Nakayama 说明它全局由一个齐次元生成。因此 $L$ 作为对偶化模不能分次。

**b)** 若 $R$ Gorenstein，则 $\omega_R$ 局部自由秩一。取它在齐次极大理想处的一个齐次生成元，分次 Nakayama 说明它全局生成；评价同构给 $\omega_R\simeq R(-b)$。于是 $Q_R(T^{-1})=T^{b-d}Q_R(T)$。题中的 $(-1)^d$ 应删掉，奇数维的多项式环已经否定带符号的原式。

**c)** 若原等式成立，在 $T=1$ 处由 $Q_R(1)>0$ 可知 $d$ 为偶数，故等式仍是正确的无符号版；以下证明无符号版的充分性。由 a)，将 $\omega_R$ 移位后可使 $Q_{\omega_R}=Q_R$，故 $P_{\omega_R}=P_R$。于是 $\omega_R$ 无负次，且其零次为一维。取非零零次元 $u$；因规范模在整环上无挠，$1\mapsto u$ 给分次单射 $R\to\omega_R$。两边每次维数相同，故为同构，$R$ 是 Gorenstein 环。

**d)** 标准分次下，基为 $1,X,Y,X^2$，故 $Q_R(T)=1+2T+T^2$，满足 $Q_R(T^{-1})=T^{-2}Q_R(T)$。但 $Y$ 和 $X^2$ 在底座中线性独立，而 Artin 局部 Gorenstein 环的底座是一维的。

---
