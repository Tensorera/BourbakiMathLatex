## 题面

**第 21 题**

**(a)** 设 $\mathbf{K}$ 是特征为 $p > 0$ 的域，$\mathbf{L}$ 是 $\mathbf{K}$ 上不必结合的代数。证明 $\mathbf{L}$ 的导子构成一个李 $p$-代数，其 $p$-映射为 $\mathbf{D} \mapsto \mathbf{D}^p$。

**(b)** 设 $\mathbf{L}$ 为代数 $\mathrm{K}[\mathrm{X}] / (\mathrm{X}^p)$，$\mathfrak{w}$ 为 $p$ 的导子所成的 $\mathbf{L}$-代数。令 $\mathrm{D}_i$（$0 \leqslant i \leqslant p - 1$）表示满足 $\mathbf{L}$ 的 $\mathrm{D}_i(\mathbf{X}) = \mathbf{X}^i$ 的导子。证明 $\mathrm{D}_i$ 构成 $\mathfrak{w}$ 在 $\mathbf{K}$ 上的一组基，并且当 $[\mathrm{D}_i, \mathrm{D}_j] = (j - i)\mathrm{D}_{i + j - 1}$ 时 $i + j \leqslant p$，当 $[\mathrm{D}_i, \mathrm{D}_j] = 0$ 时 $i + j > p$，且 $\mathrm{D}_i^p = 0$；但 $i = 1$ 时例外，此时 $\mathrm{D}_1^p = \mathrm{D}_1$。

**(c)** 证明，若 $p \geqslant 3$，李代数 $\mathfrak{w}$ 只有理想 $\{0\}$ 和 $\mathfrak{w}$。（利用 $D_i$ 的乘法表，证明 $\mathfrak{w}$ 的每个非零理想都包含 $D_{p-1}$ 的一个非零倍数。）

**(d)** 令 $V_{k}$ 为 w 的子空间，其基由 $D_{i}$（指标为 $\geqslant k$）构成。证明，若 $p \geqslant 5$，则 $V_k$ 恰为 $Z \in w$ 中中心化子维数为 $\geqslant k + 1$ 的元素所成的集合。推出，若 $p \geqslant 5$，$w$ 的自同构群是可解的。

## 解答

**(a)** 导子的交换子仍是导子。Leibniz 归纳式
$$
D^m(ab)=\sum_{j=0}^m\binom mj(D^ja)(D^{m-j}b)
$$
对不结合乘法也成立。取 $m=p$ 时中间项消失，故 $D^p$ 仍是导子。应用第 19、20 题至结合代数 $\operatorname{End}_K(L)$，可见此子代数继承 $p$-映射。

**(b)** 每个导子由 $D(X)=f\in L$ 决定，且任意 $f$ 都可取，因为 $f\partial_X(X^p)=0$。故 $D_i=X^i\partial_X$ 是一组基，而
$$
[f\partial_X,g\partial_X]=(fg'-gf')\partial_X.
$$
代入即得所列括号，其中 $i=j=0$ 的括号直接为零。当 $i=0$ 时，$D_0$ 降低次数，故 $D_0^p=0$；当 $i\ge2$ 时，$D_i$ 将正次数提高至少一阶，也有 $D_i^p=0$。而 $D_1(X^j)=jX^j$，且 $j^p=j$ 在 $K$ 中成立。

**(c)** 对非零理想中的一个元素 $\sum_{i=0}^r a_iD_i$，取 $a_r\ne0$，施 $(\operatorname{ad}D_0)^r$，得到非零元素 $r!a_rD_0$。于是理想包含 $D_0$，再取 $[D_{j+1},D_0]$ 得 $D_j$（$0\le j\le p-2$）。最后 $[D_1,D_{p-1}]=(p-2)D_{p-1}$，故理想是全体。

**(d)** 题面的中心化子维数等式不成立，例如 $D_1\in V_1$，但 $[D_1,D_i]=(i-1)D_i$，所以 $D_1$ 的中心化子为一维，只由 $D_1$ 张成。可用下面的精确公式证明要求的可解性。设 $0\ne Z=f\partial_X$，且 $r=\operatorname{ord}_X f$。对阶数 $s$ 的 $g$，若 $r+s-1<p$ 且 $r\ne s$，则 $fg'-gf'$ 在阶 $r+s-1$ 的项非零。另一方面，凡 $g\in X^{p-r+1}L$ 均与 $Z$ 交换（当指数大于或等于 $p$ 时此理想为零）。若中心化子另有元素，其阶必须等于 $r$，减去 $f$ 的合适倍数后即落在 $X^{p-r+1}L$。所以中心化子正是
$$
K Z+X^{p-r+1}L\,\partial_X.
$$
其维数在 $r=0$ 时为 $1$，在 $1\le r\le(p-1)/2$ 时为 $r$，在 $r\ge(p+1)/2$ 时为 $r-1$。

当 $p\ge5$ 时，非零元素的最大中心化子维数 $p-2$ 恰在 $r=p-1$ 取得，因此 $V_{p-1}$ 由李代数结构确定。其正规化子为 $V_1$：只有 $D_0$ 分量会在与 $D_{p-1}$ 取括号后产生非零 $D_{p-2}$ 分量。对 $j\ge1$ 有
$$
V_{j+1}=\{x\in V_j:[\mathfrak w,x]\subseteq V_j\}.
$$
事实上 $[D_0,D_j]=jD_{j-1}$ 排除阶数正好为 $j$ 的元素，而阶数至少为 $j+1$ 的元素满足包含式。因此自同构保持全旗 $V_0\supset V_1\supset\cdots\supset V_p$，自同构群嵌入可逆三角矩阵群，后者的对角商交换、单位三角子群幂零，故自同构群可解。

---
