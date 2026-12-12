## 题面

**第 3 题**

在 § 2 的习题中，$p$ 是一个固定的素数。若 $a$ 是环 A 的理想，则用 $a^p$ 表示由元素 $a^p$（其中 $a$ 取遍 $a$）所生成的理想。

设 $n$ 是正整数。设 C 是 $p$-Cohen 环，其剩余域为 $k$，长度为 $n+1$。设 $(x_{\lambda})_{\lambda\in\Lambda}$ 是 C 中提升 $p$-基 $(\xi_{\lambda})_{\lambda\in\Lambda}$（$k$ 的）的元素族。用 $\rho_{i}:k\to C$（对每个 $i\in\mathbf{N}$）表示习题 2 中定义的映射 $\rho_{n,i}^{\mathrm{C}}$，其中 $\mathbf{J}_{m}$ 取理想 $p^{m+1}\mathbf{C}$。

**a)** 对 $r \in \mathbf{N}$，用 $\mathbf{M}_r$ 表示由重指标 $m \in \mathbf{N}^{(\Lambda)}$（满足对每个 $\lambda \in \Lambda$ 有 $0 \leqslant m_{\lambda} < p^{r}$）所成的集合。于是，对 C 的每个元素 $\alpha$，存在唯一的有限支撑族 $(a_{i,m})$（$0 \leqslant i \leqslant n$，$m \in \mathbf{M}_{n-i}$），其元素属于 $k$，使得

$$
\alpha = \sum_ {i = 0} ^ {n} \sum_ {m \in \mathbf {M} _ {n - i}} \rho_ {i} (a _ {i, m}) x ^ {m},
$$

其中记号 $x^{m}$ 表示乘积 $\prod x_{\lambda}^{m_{\lambda}}$。

**b)** 考虑由生成元 $[x_{\lambda}]$（$\lambda$ 取遍 $\Lambda$）与 $[\rho_{i}(a)]$（i 取遍 N，a 取遍 k）所生成的环 U，这些生成元只须满足下列关系（其中多项式 $R_{i}$ 是第 42 页习题 3 中引入的那些）。

**(i)** $[\rho_i(a)] = 0$ 对 $a \in k, i > n$ 成立，

**(ii)** $\left[\rho_0(1)\right] = 1$ 且 $\left[\rho_0(0)\right] = 0,$

**(iii)** $[\rho_i(a)][\rho_j(b)] = [\rho_{i + j}(a^{p^j}b^{p^i})]$ 对 $i,j$（属于 $\mathbf{N}$）与 $a,b$（属于 $k$）成立，

**(iv)** $[\rho_i(a)] + [\rho_i(b)] = \sum [\rho_{i+m}(\mathbf{R}_m(a,b))]$（对 $i\in \mathbf{N}$ 与 $a,b$（属于 $k,$）），

**(v)** $[x_{\lambda}]^{p^{n - i}}[\rho_i(a)] = [\rho_i(\xi_{\lambda}a)]$ 对 $0 \leqslant i \leqslant n, \lambda \in \Lambda, a \in k$ 成立。

证明我们有 $[\rho_i(0)] = 0$（对每个 $i \in \mathbf{N}$）。

利用第 42 页习题 3 b) 证明：若 $p$ 为奇数，则有 $[\rho_0(-1)] = -1$；若 $p$ 为偶数，则有 $\sum_{i=0}^{n} [\rho_i(1)] = -1$。

**c)** 存在唯一的从 U 到 C 的映射，它把 U 中与每个有限支撑族 $(a_{i,m})_{0\leqslant i\leqslant n,m\in M_{n - i}}$（其元素属于 $k$）相伴的元素

$$
\left\langle \left(a _ {i, m}\right) \right\rangle = \sum_ {i = 0} ^ {n} \sum_ {m \in \mathbf {M} _ {n - i}} \left[ \rho_ {i} (a _ {i, m}) \right] \prod_ {\lambda \in \Lambda} [ x _ {\lambda} ] ^ {m _ {\lambda}}
$$

映到 C 的元素 $\sum_{i=0}^{n}\sum_{m\in M_{n-i}}\rho_i(a_{i,m})x^m$；它是环同构。

**d)** 由前述结果给出 § 2, n° 3 各结果的另一个证明。

## 解答

**a)** 通过乘以 $p^i$，第 $i$ 层 $p^iC/p^{i+1}C$ 与 $k$ 等同。题述第 $i$ 层项的像为 $\sum_m a_{i,m}^{p^{n-i}}\xi^m$。这些单项式 $\xi^m$ 是 $k$ 在 $k^{p^{n-i}}$ 上的基，且取 $p^{n-i}$ 次幂在 $k$ 上单射。故从剩余类开始逐层减去这一项，依次唯一确定数组，直到 $p^{n+1}=0$。

**b)** 关系 (iii) 给出 $[\rho_i(0)]=[\rho_i(1)][\rho_0(0)]=0$。奇素数时 Witt 加法的 $R_m(1,-1)$ 全为零，故 $[\rho_0(-1)]+1=0$。当 $p=2$ 时，$R_m(1,1)$ 模 $2$ 仅在 $m=1$ 为 $1$，故 $2=[\rho_1(1)]$，而 (iii) 给出 $2^i=[\rho_i(1)]$。于是 $\sum_{i=0}^n[\rho_i(1)]=2^{n+1}-1=-1$。

**c)** 第 2 题及定义保证 $C$ 中各指定元素满足 (i)–(v)，因而给出同态 $U\to C$。由 (iii) 展开乘积，由 (v) 将各层的单项式指数化到指定范围，负号则用 b) 中的 $-1$ 表式消去。对于相同层和相同单项式，(iv) 把两系数合并成一个，增添的项都在更高层。自第 $0$ 层逐层进行，所得即题述的有限正规式。由 a) 其系数由在 $C$ 中的像唯一决定，同态遂为双射。

**d)** 设指定了剩余域同态及源 $p$-基提升元在目标 $p$-环中的像。在有限长度同态问题中，若目标长度不超过源，可先将源截断到目标长度，然后由 c) 按生成元与关系构造唯一同态。目标长度大于源时，源中消失的 $p$ 的幂在目标中不消失，故没有同态。无限长度的情形取截断的相容逆极限。若剩余域同态为同构且两环长度相同，各 $p$-进分次层都同构，逐层并取极限即知所构造的同态为同构。特别得到指定 $p$-基提升的唯一同构。

也可用这一正规式直接构造这些环。令 $D_n\subset W_{n+1}(k)$ 由 $V^i\tau(a^{p^n})$ 和 $\tau(\xi_\lambda)$ 生成。恒等式 $p^i\tau(a^{p^{n-i}})=V^i\tau(a^{p^n})$ 及第 2 题（用 Verschiebung 滤过）表明同样的关系成立，所以每一元素有 c) 的正规式。若前 $i$ 层系数为零，则第 $i$ 个 Witt 坐标为
$$
\sum_m a_{i,m}^{p^n}\xi^{p^i m}=\Big(\sum_m a_{i,m}^{p^{n-i}}\xi^m\Big)^{p^i}.
$$
由基的线性独立性，该坐标为零恰当第 $i$ 层的系数全为零，故正规式唯一。第 $i$ 层的像恰为 $k^{p^i}$，乘 $p$ 在相继两层上给出 Frobenius 双射。逐层提升可见首坐标的核为 $pD_n$，且 $p^n=V^n(1)\ne0$。从而 $D_n$ 为长度 $n+1$、剩余域 $k$ 的 $p$-环。截断把生成元送入前一环，在各未被截掉的层上都满射，因而满射且核为 $p^nD_n$。逆极限所给出的环即为无限长度的情形。

---
