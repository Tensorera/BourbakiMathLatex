## 题面

**第 8 题**

设基域 $k$ 的特征为零。

除非另有明确说明，李代数均假定为有限维的。

记 $\mathfrak{s}$ 为李代数 $\mathfrak{sl}(2,k)$。

证明 $\mathfrak{s}$-模 $V(m)$ 可实现为两个变量中的齐次多项式 $f(u,v)$（次数为 $m$）所成的空间，其中算子 $X_{+}, X_{-}$ 和 $H$ 由下式给出：

$$
X _ {+} f = u \frac {\partial f}{\partial v}, X _ {-} f = - v \frac {\partial f}{\partial u}, H f = u \frac {\partial f}{\partial u} - v \frac {\partial f}{\partial v}.
$$

## 解答

在 $k^2$ 的标准基 $u,v$ 上，$E(v)=u,\ F(u)=-v,\ H(u)=u,\ H(v)=-v$，其余根算子作用为零。把它们按 Leibniz 法则延拓到对称代数 $k[u,v]$，恰得 $u\partial_v,-v\partial_u,u\partial_u-v\partial_v$。它们保持次数，且 $u^m$ 是权 $m$ 的最高向量。反复施 $F$ 得 $u^{m-j}v^j$ 的非零倍直到 $j=m$，所以全齐次分量是由该向量生成的 $V(m)$。

---
