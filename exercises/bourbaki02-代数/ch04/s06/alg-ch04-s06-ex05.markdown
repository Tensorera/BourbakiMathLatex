## 题面

设 K 为一个交换域，且 $f \in K[X_{1}, \ldots, X_{n}, Y_{1}, \ldots, Y_{n}]$ ；对每个置换 $\sigma \in S_{n}$，记 $\sigma f$ 为有理分式

$$
\sigma f \left(\mathrm{X} _ {1}, \dots , \mathrm{X} _ {n}, \mathrm{Y} _ {1}, \dots , \mathrm{Y} _ {n}\right) = f \left(\mathrm{X} _ {\sigma (1)}, \dots , \mathrm{X} _ {\sigma (n)}, \mathrm{Y} _ {\sigma (1)}, \dots , \mathrm{Y} _ {\sigma (n)}\right).
$$

则称 $f$ 关于这些对 $(\mathbf{X}_i, \mathbf{Y}_i)$ 是对称的，如果 $\sigma f = f$ 对所有 $\sigma \in \mathfrak{S}_n$ 成立。

a) 对每个元素 $\nu = (\lambda_1, \ldots, \lambda_n, \mu_1, \ldots, \mu_n)$（属于 $\mathbf{N}^{2n}$）以及每个置换 $\sigma \in \mathfrak{S}_n$，记

$$
\sigma^ {- 1} (\nu) = \left(\lambda_ {\sigma (1)}, \dots , \lambda_ {\sigma (n)}, \mu_ {\sigma (1)}, \dots , \mu_ {\sigma (n)}\right),
$$

使得 $\mathfrak{S}_n$ 以这种方式成为 $\mathbf{N}^{2n}$ 上的一个算子群。设 $\gamma$ 为 $\mathfrak{S}_n$ 在 $\mathbf{N}^{2n}$ 中的任一轨道，并记 $u_{\gamma}$ 为对称多项式

$$
\sum \mathrm{X} _ {1} ^ {\lambda_ {1}} \mathrm{X} _ {2} ^ {\lambda_ {2}} \dots \mathrm{X} _ {n} ^ {\lambda_ {n}} \mathrm{Y} _ {1} ^ {\mu_ {1}} \dots \mathrm{Y} _ {n} ^ {\mu_ {n}}
$$

，其中 $(\lambda_{1},\ldots,\lambda_{n},\mu_{1},\ldots,\mu_{n})$ 遍历 $\gamma$ 。证明多项式 $u_{\gamma}$ 构成关于 $(X_{i},Y_{i})$ 对称的所有多项式组成的向量空间在 K 上的一个基。

\* b) 假设 K 的特征为 0。证明每个多项式 $u_{\gamma}$ 都等于一个以对称函数为变量的、系数为有理数的多项式

$$
\boldsymbol {v} _ {\lambda \mu} = \sum_ {i = 1} ^ {n} \mathbf {X} _ {i} ^ {\lambda} \mathbf {Y} _ {i} ^ {\mu}
$$

（对 $(\lambda_i, \mu_i)$ 中不等于 $(0, 0)$ 者——在 $\nu = (\lambda_1, \ldots, \lambda_n, \mu_1, \ldots, \mu_n)$ 中——的对数作归纳论证，并考虑乘积 $u_\gamma v_{\lambda \mu}$）。

c) 我们把 $(\mathbf{X}_i, \mathbf{Y}_i)$ 的初等对称函数理解为 $n(n + 3)/2$ 个多项式 $w_{hk} = u_\gamma$，它们对应于轨道 $\gamma$——元素 $(\lambda_1, \ldots, \lambda_n, \mu_1, \ldots, \mu_n)$ 异于 $(0, \ldots, 0)$ 者——且满足：有 $h$ 个对 $(\lambda_i, \mu_i)$ 等于 $(1, 0)$，$k$ 个等于 $(0, 1)$，其余 $n - h - k$ 个为 $(0, 0)$。证明如果 $\mathbf{K}$ 的特征为 0，则每个关于 $(\mathbf{X}_i, \mathbf{Y}_i)$ 对称的多项式都等于一个系数在 $\mathbf{K}$ 中的、以初等对称函数为变量的多项式（考虑和式 $\sum_{i=1}^{n} (\mathrm{UX}_i + \mathrm{VY}_i)^k$，其中 $\mathbf{U}$ 与 $\mathbf{V}$ 是两个不定元，并利用 $b$ )）。

$d)$ 如果 $\mathbf{K}$ 是特征为 3 的域，且 $n \geqslant 4$ ，证明 $\sum_{i=1}^{n} \mathbf{X}_i^2 \mathbf{Y}_i^2$ 不等于对称函数 $w_{hk}$ 的任何系数在 $\mathbf{K}$ 中的多项式。

## 解答

**a)** 置换在所给单项式基上只是置换元素。一个多项式固定，当且仅当其单项式系数在每条轨道上相同。因而它可唯一写成轨道和的有限线性组合，所述 $u_\gamma$ 正构成一组基。

**b)** 对非零指数对的个数 $r$ 归纳。$r=0$ 是常数。$r\ge1$ 时，任选 $\gamma$ 中出现的一个非零指数对 $d=(\lambda,\mu)$，去掉这一对所得轨道记为 $\gamma'$。在 $u_{\gamma'}v_{\lambda\mu}$ 中，若两因子使用了同一指标，则所得轨道只含至多 $r-1$ 个非零指数对。若使用不同指标，得到的恰是 $\gamma$ 的单项式，每个这样的单项式出现 $d$ 在 $\gamma$ 中的重数 $m$ 次，因为可以选择这 $m$ 个位置中的一个作为第二因子。故从乘积中减去归纳可表达的各项，再除以非零整数 $m$，即可表示 $u_\gamma$。

**c)** 令 $Z_i=UX_i+VY_i$。其第 $j$ 个初等对称式为 $\sum_{h+k=j}w_{hk}U^h V^k$。由 Newton 恒等式，$\sum_i Z_i^j$ 是这些初等式的整系数多项式，故其 $U^\lambda V^\mu$ 系数同样可由 $w_{hk}$ 表示。对 $j=\lambda+\mu$，该系数是 $\binom j\lambda v_{\lambda\mu}$。在特征零可以除以二项式系数，因而 b) 与 a) 给出所求生成性。

**d)** 把第 $5$ 对起的变元都置零即可归结为 $n=4$。由于各生成元具有双次数 $(h,k)$，若目标可表示，则只需取生成多项式的双次数 $(2,2)$ 部分。这一部分由以下九个乘积张成，按所列次序编号：

$$
w_{10}^2w_{01}^2,\quad w_{10}^2w_{02},\quad w_{20}w_{01}^2,\quad w_{20}w_{02},
\quad w_{11}w_{10}w_{01},\quad w_{11}^2,\quad w_{21}w_{01},\quad w_{12}w_{10},\quad w_{22}.
$$

对八个单项式依次取系数：

$$
X_1^2Y_1^2,\ X_1^2Y_1Y_2,\ X_1^2Y_2^2,\ X_1^2Y_2Y_3,\
X_1Y_1^2X_2,\ X_1Y_1X_2Y_2,\ X_1Y_1X_2Y_3,\ X_1X_2Y_3^2.
$$

上述乘积的八行系数模 $3$ 为

$$
\begin{pmatrix}
1&0&0&0&0&0&0&0&0\\
2&1&0&0&1&0&0&0&0\\
1&0&0&0&1&1&0&0&0\\
2&1&0&0&2&2&0&1&0\\
2&0&1&0&1&0&0&0&0\\
1&2&2&1&2&2&0&0&0\\
1&2&2&1&0&2&1&1&0\\
2&0&1&0&2&2&1&0&0
\end{pmatrix}.
$$

各项可按同一规则计算：对乘积的每个因子 $w_{hk}$ 选 $h$ 个 $X$ 指标和与其不交的 $k$ 个 $Y$ 指标，再计数乘积等于指定单项式的选法。例如 $w_{11}^2$ 在第三行的系数为 $1$，因为两个因子都必须选 $X_1Y_2$，在第六行的系数为 $2$，因为可交换两个因子所选的 $X_1Y_2$ 与 $X_2Y_1$。

按权重 $(1,-1,-1,1,-1,1,-1,1)$ 对八行求和，九个结果在特征三都为零。可是对 $\sum_i X_i^2Y_i^2$，只有第一行的系数为 $1$，故同一个线性组合的值为 $1$。所以它不在这九个乘积的张成中。

---
