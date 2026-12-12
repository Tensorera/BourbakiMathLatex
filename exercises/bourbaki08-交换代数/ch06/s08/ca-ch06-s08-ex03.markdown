## 题面

**第 3 题**

令 k 为素域  上无穷多个不定元的有理函数域 ，并令 $\mathbf{F}_{p}(\mathbf{X}_{n})_{n\in\mathbf{N}}$ 为 k 上两个不定元的有理函数域。$F_{p}$$K = k(\mathbf{U}, \mathbf{V})$ 为 k 上两个不定元的有理函数域。

**(a)** 证明形式幂级数域  的元素  在有理函数域 $\mathbf{P}(\mathbf{U}) = \sum_{n=0}^{\infty} \mathbf{X}_n^p \mathbf{U}^{np}$ 上不代数。映射 $k((\mathbf{U}))$$k(\mathbf{U})$ 从 $\mathbf{F}(\mathbf{U}, \mathbf{V}) \mapsto \mathbf{F}(\mathbf{U}, \mathbf{P}(\mathbf{U}))$ 到 $k[\mathbf{U}, \mathbf{V}]$ 可延拓为 $k((\mathbf{U}))$ 到 $\mathbf{K}$ 的一个子域上的同构；将 $k((\mathbf{U}))$ 上等于形式幂级数的阶的赋值（§ 3，第 3 节，例 3）限制到该子域，得到 $k((\mathbf{U}))$ 上的离散赋值 v，其剩余域为 k。$v$$\mathbf{K}$$k$ 上的离散赋值 v，其剩余域为 k。

**(b)** 令  为  的代数扩张，使得 $\mathbf{K}'$$\mathbf{K}(\mathbf{V}^{1/p})$$\mathbf{K}$；若 $[\mathbf{K}':\mathbf{K}] = p$ 为 $v'$ 上延拓 v 的唯一赋值，证明 $\mathbf{K}'$。因此，赋值 $v$$e(v'/v) = f(v'/v) = 1$ 的环不是赋值 v 的环上的有限生成模。$v'$$v$ 的环不是赋值 v 的环上的有限生成模。

## 解答

**(a)** 若 $P(U)$ 满足非零代数方程，其系数只涉及有限多个 $X_n$。取未涉及的 $X_N$，令 $k_N=\mathbb F_p(X_n:n\ne N)$。$X_N$ 在 $k((U))$ 中超越于 $k_N((U))$：一个关于 $X_N$ 的有限多项式关系可按 $U$ 的指数比较系数，逐项成为关于 $X_N$ 的关系。可是
\[
P(U)=R(U)+X_N^p U^{Np},\qquad R(U)\in k_N[[U]],
\]
于是 $P(U)$ 也超越于 $k_N((U))$，矛盾。故题中的代入确为嵌入。限制 $U$-阶后，$U$ 生成值群 $\mathbb Z$，而常数域 $k$ 给出完整的剩余域 $k$。

**(b)** $V$ 在有理函数域中并非 $p$ 次幂（可取 $V$-阶），故纯不可分扩张次数为 $p$，且赋值延拓唯一。嵌入可延拓到 $K'$，将 $V^{1/p}$ 送到 $\sum_n X_nU^n\in k[[U]]$；同一左端的值群及剩余域已等于环境中的值群及剩余域，所以 $e=f=1$。设赋值环分别为 $A,A'$。若 $A'$ 有限生成为 $A$-模，因二者同以 $U$ 为一致化元且剩余域相同，有 $A'=A+UA'$，从而有限 $A$-模 $A'/A$ 由 Nakayama 引理为零。取分式域却有 $K'\ne K$，矛盾。

---
