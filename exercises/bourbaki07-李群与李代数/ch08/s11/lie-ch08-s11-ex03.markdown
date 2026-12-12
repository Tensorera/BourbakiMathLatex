## 题面

**第 3 题**

设基域 $k$ 的特征为零。

除非另有明确说明，李代数均假定为有限维的。

令 $\mathfrak{r}$ 为 $\mathfrak{g}$ 的根基，$\mathfrak{s} = \mathfrak{g} / \mathfrak{r}$。证明下列条件等价：

**(i)** g 不含 $sl_{2}$ 三元组；

**(ii)** $\mathfrak{s}$ 不含 $\mathfrak{sl}_2$ 三元组；

**(iii)** $\mathfrak{s}$ 是各向异性的（§10习题6）；

**(iv)** $\mathfrak{s}$ 不含非零的可对角化元素（§3习题10）。

（使用§3的命题2和习题10 a)。）

## 解答

李代数中的非平凡三元组等价于嵌入 $\mathfrak{sl}_2$。它的像与可解根基的交是这一个单代数的可解理想，故为零，所以三元组仍嵌入半单商。反过来，用 Levi 分解取半单商的同构提升，即可把三元组提升。这证 (i)⇔(ii)。

在半单商中，三元组的 $x$ 分量是非零幂零元，而 Jacobson–Morozov 定理将每个非零幂零元扩为三元组，故 (ii)⇔(iii)。三元组的 $h$ 分量非零，且在伴随模上由 $\mathfrak{sl}_2$ 表示论可在 $k$ 上对角化。反过来，若 $h$ 在半单商中非零且其伴随可对角化，由中心为零，必有非零本征值 $\lambda$。取非零本征向量 $v$，则 $\operatorname{ad}v$ 把 $\operatorname{ad}h$ 的 $\mu$ 权空间送到 $\mu+\lambda$ 权空间。特征零且权集有限，所以 $\operatorname{ad}v$ 幂零。由此 (iii)⇔(iv)。

---
