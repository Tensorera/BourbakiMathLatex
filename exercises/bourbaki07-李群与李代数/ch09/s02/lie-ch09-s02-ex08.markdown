## 题面

**第 8 题**

设 G 是一个连通紧李群，dg 是 G 上的归一化 Haar 测度。

**a)** 令 $f: \mathrm{G} \to \mathrm{G}$ 为一个流形态射；对于 $g \in \mathrm{G}$，微分 $\mathrm{T}_g(f)$ 可通过左平移识别为从 $\mathrm{L}(\mathrm{G})$ 到 $\mathrm{L}(\mathrm{G})$ 的线性映射。证明下列公式

$$
\deg f. \int_ {\mathrm{G}} \varphi (g) d g = \int_ {\mathrm{G}} \varphi (f (g)) \det \mathrm{T} _ {g} (f) d g
$$

对 G 上每个可积的（复值）函数 $\varphi$，以及

$$
\deg f = \int_ {\mathrm{G}} \det \mathrm{T} _ {g} (f) d g.
$$

**b)** 令 $\psi_k: \mathbf{G} \to \mathbf{G}$ 为映射 $g \mapsto g^k$。证明公式

$$
\deg \psi_ {k} = \int_ {\mathrm{G}} \det (1 + \operatorname{Ad} g + \dots + (\operatorname{Ad} g) ^ {k - 1}) d g.
$$

**c)** 令 $\mathrm{T}$ 是 $\mathrm{G}$ 的极大环面，且 $\mathrm{T}_r$ 是 $\mathrm{T}$ 的正则元集合。证明 $\exp_{\mathrm{G}}^{-1}(\mathrm{T}_r) \subset \mathrm{L}(\mathrm{T})$，并且 $\psi_k^{-1}(\mathrm{T}_r) \subset \mathrm{T}_r$ 对所有 $k \geq 1$ 成立。

$d$) 证明 $\deg \psi_{k} = k^{\dim (\mathrm{T})}$；推出等式

$$
\int_ {\mathrm{G}} \det (1 + \operatorname{Ad} g + \dots + (\operatorname{Ad} g) ^ {k - 1}) d g = k ^ {\dim (\mathrm{T})}.
$$

## 解答

a) 以左不变单位体积形式 \(\eta\) 表示归一化 Haar 测度。则 \(f^*(\varphi\eta)=(\varphi\circ f)\det T_g(f)\eta\)，所以前一题给连续 \(\varphi\) 的等式（先光滑，再一致逼近），进而由有符号测度的唯一性对有界 Borel 函数亦成立。特别取 \(\varphi=1\) 即得第二式。

对任意 \(L^1\) 函数，第一式须要求右端可积。一般光滑自映射不能保证此点：取圆的一个坐标弧，在零右侧令光滑实函数为 \(e^{-1/x^2}\sin(1/x)\)，在零左侧置零，并乘局部截断后通过一个目标坐标弧看成圆的光滑自映射。对每个 \(M\)，可找 \(M\) 个互不交的正向小逆支，将目标中的某个 \((0,\delta_M)\) 覆盖（分别取正峰刚离开零点的部分）。取互不交的小区间 \(I_k\subset(0,\delta_{2^k})\)，在各 \(I_k\) 上置 \(\varphi=2^{-k}/|I_k|\)，其余为零。则 \(\varphi\) 可积，但逐逆支换元给出 \((\varphi\circ f)|\det Tf|\) 的积分至少为 \(\sum_k2^k2^{-k}=\infty\)。故原句的一般性过强；在右端绝对可积时，可由截断从有界情形取极限。

b) 在左平移坐标中，微分 \(\psi_k\) 为 \(\sum_{j=0}^{k-1}(\operatorname{Ad}g)^{-j}\)，由对 \((g\exp(tX))^k\) 的各位置分别求导得到。抽出 \((\operatorname{Ad}g)^{-(k-1)}\)，其行列式为 \(1\)（\(G\) 连通且伴随作用正交），故可把负幂改为题给正幂。用 a) 的第二式即得。

c) 若 \(\exp X=t\in T_r\)，则 \(\exp(sX)\) 是中心化 \(t\) 的连通一参群，故在 \(Z_G(t)_0=T\) 中，因而 \(X\in L(T)\)。若 \(g^k=t\)，把 \(g\) 放入一个极大环面 \(T'\)，则 \(t\in T'\subset Z_G(t)_0=T\)，故 \(T'=T\)。又 \(L(Z_G(g))\subset L(Z_G(t))=L(T)\)，所以 \(g\) 正则。

d) 选 \(t\in T_r\)。其逆像由 c) 全在 \(T_r\)，而环面的 \(k\) 次幂映射每纤维有 \(k^{\dim T}\) 点。对每个这样的 \(g\)，微分在 \(L(T)\) 上行列式 \(k^{\dim T}>0\)；其余复特征空间成共轭对，每对贡献 \(|1+\lambda+\cdots+\lambda^{k-1}|^2>0\)，因为正则 \(g^k\) 保证 \(\lambda^k\ne1\) 于 \(\lambda\ne1\) 的部分。因此所有逆像局部次数均为 \(+1\)，前题给 \(\deg\psi_k=k^{\dim T}\)。与 b) 合并即得最后积分。

---
