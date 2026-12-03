## 题面

设 D 是一个局部环；我们用 $D^{*}$ 表示 D 的可逆元素所成的群，用 $D_{ab}^{*}$ 表示 $D^{*}$ 对其导群的商，用 $\pi : D^{*} \to D_{ab}^{*}$ 表示典范同态。设 V 是一个维数 n 有限的自由右 D-模。我们用 $\mathrm{B(V)}$ 表示 V 的基所成的集合，用 $\Omega(\mathrm{V})$ 表示满足下列两个条件的映射 $\omega : \mathrm{B(V)} \to \mathrm{D}_{\mathrm{ab}}^{*}$ 所成的集合：

(i) 对 D\* 中的 $\lambda_1, \ldots, \lambda_n$ 与 $(v_1, \ldots, v_n) \in \mathrm{B}(\mathrm{V})$，我们有 $\omega(v_1 \lambda_1, \ldots, v_n \lambda_n) = \omega(v_1, \ldots, v_n)\pi(\lambda_1 \ldots \lambda_n)$。

(ii) 对 $i \neq j$ 与 $\lambda \in D$，我们有 $\omega(v_{1},\ldots,v_{i}+v_{j}\lambda,\ldots,v_{n}) = \omega(v_{1},\ldots,v_{n})$。a) 设 e 是 V 的一个元素，W 是 V 的一个与 eD 互补的子模。设 $\varphi \in \Omega(\mathrm{W})$；证明存在唯一的元素 $\omega$ 属于 $\Omega(\mathrm{V})$，满足

$$
\omega (w _ {1}, \dots , w _ {n - 1}, e) = \varphi (w _ {1}, \dots , w _ {n - 1})
$$

对 W 的每个基 $(w_{1},\ldots ,w_{n - 1})$ 成立（把命题 1 的证明加以变通）。

b) 由此推出：给定两个元素 $\omega$ 与 $\omega'$（属于 $\Omega(\mathrm{V})$），存在唯一的元素 t 属于 $D_{ab}^{*}$，使得我们有 $\omega' = t\omega$。

c) 设 u 是 V 的一个自同构。证明存在 $D_{ab}^{*}$ 的唯一元素，记作 $\det u$，使得我们有 $\omega(u(v_{1}),\ldots,u(v_{n}))=(\det u)\omega(v_{1},\ldots,v_{n})$（对 V 的每个基 $(v_{1},\ldots,v_{n})$ 与每个元素 $\omega$，后者属于 $\Omega(\mathrm{V})$）。映射 $u\mapsto\det u$（从 $\mathbf{GL}(\mathrm{V})$ 到 $D_{ab}^{*}$）是一个群同态。

$d$ ) 取 $\mathrm{V} = \mathrm{D}_d^n$，于是 $\mathbf{GL}(\mathrm{V})$ 与群 $\mathbf{GL}_n(\mathrm{D})$（$n$ 阶可逆方阵所成的群）等同。证明映射 $\operatorname{det}:\mathbf{GL}_n(\mathrm{D})\to \mathrm{D}_{\mathrm{ab}}^*$ 是唯一的在所有矩阵 $B_{ij}(\lambda)$（$i\neq j$，$\lambda \in \mathrm{D}$）上取值 1 且满足 $\operatorname{det}(\operatorname{diag}(\lambda_1,\dots ,\lambda_n)) = \pi (\lambda_1\dots \lambda_n)$（对 $\lambda_1,\ldots ,\lambda_n$，在 $\mathrm{D}^*$ 中）的群同态。

e) 把第 4 目的例 2 至例 6 变通到这个框架中。

## 解答

以下写 $[d]=\pi(d)$。局部性给两点：可逆矩阵的原始行、列中有一个单位；且若 $a,b$ 非单位，则 $1-a,1-b$ 是单位。还需要恒等式
$$
[1-ab]=[1-ba]\qquad (1-ab\text{ 可逆}).
$$
若一个因子可逆，两元共轭。若两者都非单位，把加号情形写成
$$
1+ab=(1+(a+1)b(1-b)^{-1})(1-b),\qquad
1+ba=(1-b)(1+(1-b)^{-1}b(a+1)).
$$
两个括号由单位 $a+1$ 共轭（$b$ 与 $1-b$ 交换），故类相同；将 $a$ 改为 $-a$ 得减号情形。

a) 取 $V=W\oplus eD$，其中 $e$ 是秩一自由直因子的基向量，令 $p:V\to W$ 为投影。对于基 $(v_1,\ldots,v_n)$，写 $e=\sum_i v_i\mu_i$，取一个单位坐标 $\mu_i$（模极大理想后 $e$ 仍非零）。去掉 $v_i$、添上 $e$ 是基，故去掉 $p(v_i)$ 余下的投影是一组 $W$ 基。初等加列与单位缩放推出交换两列乘 $[-1]$，并迫使
$$
\omega(v_1,\ldots,v_n)
=[-1]^{\,n-i}[\mu_i]^{-1}
\varphi(p(v_1),\ldots,\widehat{p(v_i)},\ldots,p(v_n)).
$$
若 $\mu_i,\mu_j$ 都为单位，关系 $\sum p(v_k)\mu_k=0$ 使两组投影基在公共向量间仅须用 $p(v_i)\mu_i=-p(v_j)\mu_j$ 模其余向量以及一次重排，代入两表达即相等。因此定义与选择无关，并显然在指定 $(w_1,\ldots,w_{n-1},e)$ 上给 $\varphi$。

单位缩放时 $\mu_i$ 变为 $\lambda_i^{-1}\mu_i$，其余投影基变为原向量乘 $\lambda_j$，故满足 (i)。对 $v_i\mapsto v_i+v_j a$，只有 $\mu_j$ 变为 $\mu_j-a\mu_i$。若 $\mu_i$ 为单位，以它作主元，表达不变；若存在 $i,j$ 之外的单位主元，以该主元计算，投影基只作同样的加列，也不变。最后若 $\mu_i$ 非单位且 $j$ 是唯一单位主元，$\mu_j-a\mu_i$ 仍为单位。用 $\sum p(v_k)\mu_k=0$ 消去 $p(v_j)$，可见在删去 $j$ 的投影基中，变换第 $i$ 列等于将其乘 $1-\mu_i\mu_j^{-1}a$，再加其他列的倍数。另一方面，$\mu_j-a\mu_i=(1-a\mu_i\mu_j^{-1})\mu_j$，两括号的单位类由上面的恒等式相同，恰好抵消。故满足 (ii)，亦证唯一性。

b) 从秩零（空基）逐次用 a)，可任意指定一组标准基的取值，且唯一。两个映射的该值之比即唯一的 $t$。

c) $\omega\circ u$ 仍满足 (i)、(ii)，故由 b) 为 $\omega$ 的唯一常数倍。换掉 $\omega$ 不改变倍数，两自同构合成则倍数相乘。

d) 题给取值由 (i)、(ii) 读出。局部环的可逆矩阵可用单位主元消元，分解成加列矩阵、置换矩阵及单位对角矩阵，而互换由加列与对角 $-1$ 表出。因此这些取值唯一确定同态。

e) 置换矩阵的值为其符号类；通过对角共轭可以把所有增广初等矩阵集中到一边，并把对角化成 $\operatorname{diag}(1,\ldots,1,d)$（用二阶初等恒等式移合单位），从而总值为 $[d]$。单位保持的环同态在矩阵及单位阿贝尔化上诱导自然交换图，由 d) 在生成元上检查。秩一时映射就是 $\pi$。二阶时若 $a$ 是单位，块消元给
$$
\det\begin{pmatrix}a&b\\c&d\end{pmatrix}=[a]\,[d-ca^{-1}b].
$$
若 $a$ 非单位，第一列迫使 $c$ 是单位，交换行后得 $[-1][c][b-ac^{-1}d]$。这些都是域上各式的局部版。

---
