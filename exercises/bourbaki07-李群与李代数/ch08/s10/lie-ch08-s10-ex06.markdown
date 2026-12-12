## 题面

**第 6 题**

设基域 $k$ 的特征为零。

除非另有明确说明，李代数均假定为有限维的。

**a)** 证明下列性质等价：

**(i)** g 没有 $\neq 0$ 的幂零元素。

**(ii)** g 没有异于 g 的抛物子代数。

（使用定理1的推论2。）

称这样的代数为各向异性的。

**b)** 令 $\mathfrak{p}$ 为 $\mathfrak{g}$ 的极小抛物子代数，$\mathfrak{r}$ 为 $\mathfrak{p}$ 的根基，$\mathfrak{s} = \mathfrak{p} / \mathfrak{r}$。证明 $\mathfrak{s}$ 是各向异性的。（注意，若 $\mathfrak{q}$ 是 $\mathfrak{s}$ 的抛物子代数，则 $\mathfrak{q}$ 在 $\mathfrak{p}$ 中的逆像是 $\mathfrak{g}$ 的抛物子代数，参见§3习题5 a)。）

## 解答

**(a)** 真抛物子代数在代数闭包上按根分类有非零幂零根基（它包含至少一个正根空间而不含其反向根空间），故在 $k$ 上也有非零由 $\mathfrak g$-幂零元素组成的理想。因此存在真抛物子代数蕴含存在非零幂零元素。反过来，对非零幂零 $x$，应用本节定理 1 推论 2 到 $kx$，得到一个抛物子代数 $\mathfrak q$，其由幂零元组成的根基包含 $x$。由于 $\mathfrak g$ 半单，自身无这样的非零根基，所以 $\mathfrak q\ne\mathfrak g$。

**(b)** 若 $\mathfrak s$ 有真抛物子代数，其在 $\mathfrak p$ 下的逆像由 §3 第 5 题（a）仍是 $\mathfrak g$ 的抛物子代数，并严格包含于 $\mathfrak p$。这违背极小性。于是由（a），$\mathfrak s$ 各向异性。

---
