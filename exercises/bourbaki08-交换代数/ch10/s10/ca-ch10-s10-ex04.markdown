## 题面

**第 4 题**

设 A 为局部环，M 为非零的有限生成 A-模，维数为 e。证明 $\mathrm{H}_{\mathrm{A}}^{e}(\mathrm{M})$ 不为零（化为环 A 完备的情形，再借助习题 3 化为 A 正则的情形）。

## 解答

按本节的定义，$A$ 是 Noether 局部环。完备化保持有限模维数，且由习题 3 平坦换基；因此可假设 $A$ 完备。由 Cohen 结构定理，取正则完备局部环 $R$ 满射到 $A$，设 $s=\dim R$。习题 3(a) 给 $H_A^e(M)=H_R^e(M)$。以 $R$ 作其自己的对偶化模，局部对偶说明只须证明 $\operatorname{Ext}_R^{s-e}(M,R)\ne0$。

取 $M$ 支撑中一个满足 $\dim(R/\mathfrak p)=e$ 的极小素 $\mathfrak p$。则 $R_{\mathfrak p}$ 是维数 $s-e$ 的正则局部环，且 $M_{\mathfrak p}$ 非零有限长度。记 $c=s-e$。以 $R_{\mathfrak p}$ 为第二变量，Ext 对其剩余域集中在 $c$ 次，该项一维；对 $M_{\mathfrak p}$ 用组成列归纳，Ext 也集中在 $c$ 次，且该项与 $M_{\mathfrak p}$ 长度相同。故全局 Ext 在 $\mathfrak p$ 处非零，结论随之成立。

---
