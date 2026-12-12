## 题面

**第 46 题**

**a)** 设 A 是一个预 λ -环，$a \in A$。a 的 λ -秩称为 $\overline{R}$ 中整数 $n \in N$（使得 $\lambda_{n}(a) \neq 0$）所成集合的上确界。设 P 是 A 的一个由 λ -秩 $\leqslant 1$ 的元素组成的乘法子集。设 $a = \sum_{i \in I} a_{i}$ 是 P 的元素的一个有限族之和。我们有 $\lambda(a) = \prod_{i \in I} (1 + a_i T)$，从而 $\lambda_n(a) = s_n((a_i)_{i \in I})$，其中 $s_n$ 表示初等对称多项式

其次数为 n（A, IV, 第 63 页）。

**b)** 设 A 是一个环，$a, b$ 是 A 的元素。则在 $\Lambda(A)$ 中，元素 $1 + aT$ 与 $(1 + aT)*(1 + bT) = 1 + abT$ 的 $\lambda$ -秩都 $\leqslant 1$。

**c)** 设 A 是一个预 λ -环。假设存在 A 的一个乘法子幺半群，由 λ -秩 ≤ 1 的元素组成，它生成 A 的加法群。证明这时 A 是一个 λ -环。更一般地，若存在一个从 A 到满足前述性质的预 λ -环中的单射 λ -态射，则 A 是 λ -环（“分裂原理”）。（问题在于证明 Z -双线性映射 $(a, b) \mapsto \lambda(a) * \lambda(b) * \lambda(ab)^{-1}$ 为零，并且证明 Z -线性映射 $a \mapsto \Lambda_{\mathrm{S}}(\lambda_{\mathrm{T}})[\lambda_{\mathrm{S}}(a)]$ 与 $a \mapsto \lambda_{\mathrm{S}}^{\mathrm{A}}(\lambda_{\mathrm{T}}(a))$（都是从 A 到 $\Lambda_{\mathrm{S}}(\Lambda_{\mathrm{T}}(\mathrm{A}))$ 中的映射）相重合。只需对 $a, b \in P$ 验证这些性质即可。）

**d)** 设 $A = \mathbf{Z}[(X_i)_{i\in I}, (X_{i'}')_{i'\in I'}]$ 是两个有限未定元族的多项式环。我们有

$$
\prod_ {i \in I} (1 + X _ {i} T) = \sum_ {n \geqslant 0} s _ {n} ((X _ {i}) _ {i \in I}) T ^ {n}
$$

其中

$$
s _ {n} \left(\left(X _ {i}\right) _ {i \in I}\right) = \sum_ {\mathrm{H} \in \binom {I} {n}} X _ {\mathrm{H}},
$$

其中 $\binom{I}{n}$ 表示 I 的具有 n 个元素的子集所成的集合，而 $X_{H} = \prod_{h \in H} X_{h}$。给 $X_{i}$（以及 $X_{i'}$）赋以权 1，则 $s_{n}$ 是权 n 的齐次多项式。$(X_{i})_{i \in I}$ 的每个对称多项式都可以唯一地表示为 $s_{n}$（$n \geqslant 1$）的多项式（A, IV, 第 58 页）。特别地，对每个 $m \geqslant 0$，有

$$
s _ {m} \left(\left(\mathrm{X} _ {\mathrm{H}}\right) _ {\mathrm{H} \in \binom {\mathrm{I}} {n}}\right) = \mathrm{Q} _ {n, m} \left(s _ {1}, \dots , s _ {n m}\right)
$$

其中 $Q_{n,m}$ 关于诸 $s_r = s_r((X_i)_{i \in I}) (r = 1, \ldots, nm)$ 是权 nm 的齐次多项式。它是 $T^m$ 在 $\prod (1 + X_H T)$ 中的系数，只要 $\text{Card}(I) \geqslant nm$，它就有良好的定义且与 I 无关。

$\mathbf{T}^n$ 在 $\prod (1 + X_iX_i'T)$ 中的系数是

$$
s _ {n} \left(\left(X _ {i} X _ {i ^ {\prime}} ^ {\prime}\right) _ {(i, i ^ {\prime}) \in I \times I ^ {\prime}}\right) = P _ {n} \left(s _ {1}, \dots , s _ {n}, s _ {1} ^ {\prime}, \dots , s _ {n} ^ {\prime}\right)
$$

其中 $s_r' = s_r((X_{i'}')_{i'\in I'})$，而 $P_n$ 是权 $n$ 的齐次多项式——关于变量族 $(s_r)$ 与 $(s_r')$ 的每一个。只要 I 与 I' 的基数都 $\geqslant n$，它就有良好的定义且与 I 和 I' 无关。

证明在 $\lambda$ -环 $\Lambda(A)$ 中，我们有

$$
\left(\sum_ {r \geqslant 0} s _ {r} \mathrm{T} ^ {r}\right) * \left(\sum_ {r \geqslant 0} s _ {r} ^ {\prime} \mathrm{T} ^ {r}\right) = \sum_ {n \geqslant 0} \mathrm{P} _ {n} (s _ {1},..., s _ {n}, s _ {1} ^ {\prime},..., s _ {n} ^ {\prime}) \mathrm{T} ^ {n}
$$

以及

$$
\lambda_ {n} ^ {\mathrm{A}} \left(\sum_ {r \geqslant 0} s _ {r} \mathrm{T} ^ {r}\right) = \sum_ {m \geqslant 0} \mathrm{Q} _ {n, m} \left(s _ {1}, \dots , s _ {n m}\right) \mathrm{T} ^ {m}.
$$

由 a) 与 b)，我们有

$$
\left(\sum_ {r} s _ {r} \mathrm{T} ^ {r}\right) * \left(\sum_ {r} s _ {r} ^ {\prime} \mathrm{T} ^ {r}\right) = \left(\prod_ {i} \left(1 + \mathrm{X} _ {i} \mathrm{T}\right)\right) * \left(\prod_ {i ^ {\prime}} \left(1 + \mathrm{X} _ {i} ^ {\prime} \mathrm{T}\right)\right) = \prod_ {i, i ^ {\prime}} \left(1 + \mathrm{X} _ {i} \mathrm{X} _ {i ^ {\prime}} ^ {\prime} \mathrm{T}\right)
$$

以及

$$
\begin{array}{l} \lambda (\sum_ {r} s _ {r} \mathrm{T} ^ {r}) = \lambda (\prod _{i} (1 + X _ {i} \mathrm{T})) = \prod _{i} (1 + (1 + X _ {i} \mathrm{T}) \mathrm{S}) = \sum _{n} s _ {n} ((1 + X _ {i} \mathrm{T}) _ {i \in \mathrm{I}}) \mathrm{S} ^ {n} \\ \text{且}\quad s _ {n} ((1 + X _ {i} \mathrm{T}) _ {i \in \mathrm{I}}) = \prod _{\mathrm{H} \in \binom {\mathrm{I}} {n}} (1 + X _{\mathrm{H}} \mathrm{T}) . \end{array}
$$

**e)** 设 A 是一个预 λ -环。为使 A 是一个 λ -环，必要且充分的是下列条件对 A 中所有的 a, b 以及 N 中所有的 n, m 都成立。

**(i)** $\lambda(1) = 1 + T,$

**(ii)** $\lambda_{n}(ab) = \mathrm{P}_{n}(\lambda_{1}(a),\dots,\lambda_{n}(a),\lambda_{1}(b),\dots,\lambda_{n}(b)),$

**(iii)** $\lambda_{m}(\lambda_{n}(a)) = Q_{n,m}(\lambda_{1}(a),\dots,\lambda_{nm}(a)).$

**f)** 设 $\rho: A \to B$ 是预 $\lambda$ -环的一个 $\lambda$ -态射。若 A 是 $\lambda$ -环且 $\rho$ 是满射，则 B 是 $\lambda$ -环。若 B 是 $\lambda$ -环且 $\rho$ 是单射，则 A 是 $\lambda$ -环。

## 解答

**a)** 对 $\lambda$ 的可加性反复应用，得到 $\lambda(\sum a_i)=\prod_i(1+a_iT)$。展开时选取 $n$ 个一次项，给第 $n$ 个初等对称多项式。

**b)** $1+aT=E_A(\tau_A(a))$。习题 41(g) 给 $\mu^A(\tau_A(a))=\tau_{U(A)}(\tau_A(a))$。由习题 45 的定义，故 $\lambda^A(1+aT)=1+(1+aT)S$，外层括号是 $\Lambda(A)$ 的元素。该元素及其与另一个一次元的积 $1+abT$ 都是秩至多一。

**c)** $\lambda$ 加性，故两映射 $(a,b)\mapsto\lambda(a)*\lambda(b)$ 与 $(a,b)\mapsto\lambda(ab)$ 都双加性。对生成子幺半群 $P$ 的两个元素，它们分别为 $(1+aT)*(1+bT)$ 与 $1+abT$，由 b) 或习题 43 相等，故普遍相等。又 $1\in P$，故 $\lambda(1)=1+T$ 是靶环单位。现在两复合 $\Lambda_S(\lambda_T)\lambda_S$ 与 $\lambda_S^A\lambda_T$ 都可加；在 $a\in P$，前者把 $1+aS$ 的系数施 $\lambda_T$，得到 $1+(1+aT)S$，后者按 b) 同值。加法生成性给全体相等，所以 $\lambda$ 是 $\lambda$-态射。若 $A$ 以单射 $\lambda$-态射嵌入这样的环，因 $\Lambda$ 保逐系数单射且构造自然，环同态及迭代恒等式可在靶环中检验，故下降到 $A$。

**d)** $s_m((X_H)_{|H|=n})$ 是对称的且总权 $nm$。对称多项式基本定理给唯一的整多项式表达，赋 $s_j$ 权 $j$，便只会出现 $j\le nm$。同理第二族 $s_n((X_iX_{i'}')_{i,i'})$ 分别对两组对称，各有权 $n$，给出 $P_n$，每组只用前 $n$ 项。当变量数增加并把新增变量置零时，原初等对称式保持；这些范围的初等对称式代数独立，故表达在所给变量数界以上稳定。零次情形按空积计算（例如 $Q_{0,m}$ 来自唯一的空子集乘积 $1$）。

在 $\Lambda(A)$ 中由 b) 逐因子应用环乘法的分配律，得到 $f*g=\prod_{i,i'}(1+X_iX_{i'}'T)$。又各 $1+X_iT$ 的外层 $\lambda$ 为 $1+(1+X_iT)S$，乘开取第 $n$ 系数，内层乘法积为 $1+X_HT$，内层加法为通常乘积。故该系数为 $\prod_{|H|=n}(1+X_HT)$。读出其第 $m$ 系数就得 $Q_{n,m}$，同时两种所列公式都成立。公式也对任意级数输入成立：每个指定输出系数由 $\mu$ 和 $E$ 的构造知为有限个输入系数的整多项式；将这些输入的自由变量代为足够多变量的初等对称多项式，是单射。所证公式遂为整多项式恒等式，可任意特化。

**e)** $\lambda$ 保单位正是 (i)，保乘法逐系数正是由 d) 的 $P_n$ 表达得到 (ii)。在已保环运算下，$\Lambda_S(\lambda_T)\lambda_S=\lambda_S^A\lambda_T$ 的 $S^nT^m$ 系数等式由 d) 即为 (iii)。故三项必要且充分。

**f)** 三项都是整数多项式恒等式。对满射，用各元素提升保持它们；对单射，在靶环核对后由单射返回源环。

---
