## 题面

设 G 为紧群，$\mu$ 为 G 上的 Haar 测度，u 为 G 的一个自同态，满足 $u(\mathrm{G})$ 是 G 的开子群，且核 $\overline{u}(e)$（记为 $G_{u}$）是 G 的有限子群。

**a)** 证明存在实数 $h(u) > 0$ 及开邻域 $U$，它是 $e$ 在 $G$ 中的开邻域，使得对每个开集 $V \subset U$，$u(V)$ 是 $G$ 中的开集且 $\mu(u(V)) = h(u)\mu(V)$（参见 §1, No. 7, 命题 9 的推论）。

**b)** 证明 $h(u) = \operatorname{Card}(\mathrm{G} / u(\mathrm{G})) / \operatorname{Card}(\mathrm{G}_u)$（使用 a) 和 No. 7 的命题 10，以两种方式计算 $\mu(u(\mathrm{G}))$）。

## 解答

记 $N=\ker u$、$J=u(G)$、$d=|N|$、$q=[G:J]$。由紧性且 $J$ 开，$q$ 有限。取开单位邻域 $U$，使 $U^{-1}U\cap N=\{e\}$，则 $u$ 在 $U$ 上单射。连续映射 $G/N\to J$ 是从紧空间到 Hausdorff 空间的连续双射，故是同胚。因此 $u$ 相对 $J$ 开，而 $J$ 在 $G$ 中开，所以对开 $V\subset U$，$u(V)$ 在 $G$ 中开。

可归一 $\mu(G)=1$。推前 $u_*\mu$ 是 $J$ 上的概率 Haar 测度，故等于 $q\,\mu|_J$，因为 $\mu(J)=1/q$。对 $V\subset U$，$u^{-1}(u(V))=VN$ 是 $d$ 个互不相交右平移的并。紧群内 Haar 左右不变，所以
\[
q\,\mu(u(V))=(u_*\mu)(u(V))=d\,\mu(V).
\]
于是 (a) 的局部比例为 $h(u)=d/q$。题面 (b) 将比值倒置了。例如圆周上的平方映射，像的指数为一，核大小为二，小圆弧的长度乘二，故 $h(u)=2$，不能等于题给的 $1/2$。

---
