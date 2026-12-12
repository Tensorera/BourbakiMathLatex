## 题面

**第 13 题**

设基域 $k$ 的特征为零。

除非另有明确说明，李代数均假定为有限维的。

$\mathfrak{g}$ 的不变多项式函数代数由下列元素生成：

$a$ ) 在 $\mathrm{A}_l$ 型情形，由函数 $X\mapsto \mathrm{Tr}(X^i)$（$2\leq i\leq l + 1$）生成；

**b)** 在 $B_{l}$ 型情形，由函数 $X \mapsto \operatorname{Tr}(X^{2i})$（$1 \leq i \leq l$）生成；

**c)** 在 $C_{l}$ 型情形，由函数 $X \mapsto \operatorname{Tr}(X^{2i})$（$1 \leq i \leq l$）生成；

$d$ ) 在 $\mathrm{D}_l$ 型情形，由函数 $X \mapsto \operatorname{Tr}(X^{2i})$（$1 \leq i \leq l - 1$）以及两个多项式函数 $\tilde{f}$ 之一（满足 $\tilde{f}(X)^2 = (-1)^l \det(X)$）生成。

## 解答

用 Chevalley 限制在分裂嘉当上检验。$A_l$ 的 Weyl 群置换 $l+1$ 个对角坐标，总和为零；Newton 恒等式把对称多项式生成元写为次数 $2,\ldots,l+1$ 的幂和。对 $B_l,C_l$，Weyl 群是全有符号置换，故不变量是各对角坐标平方的对称多项式。次数 $2i$ 的矩阵迹是平方坐标第 $i$ 幂和的两倍（奇维多出的对角零无贡献）。

$D_l$ 只许偶数次变号。逐单项式检查，变号不变量中的指数奇偶非全偶即全奇。再取置换不变量，应由平方坐标的对称多项式和 $x_1\cdots x_l$ 生成；最高基本对称函数是其平方，故只需平方幂和至 $l-1$。在反对角矩阵 $S$ 的模型里，$SX$ 斜对称，Pfaffian 的平方为 $\det(SX)=(-1)^l\det X$，限制为 $\pm x_1\cdots x_l$。正负两种选择生成同一环。

---
