## 题面

**第 7 题**

设 A 为交换环，E 为 A-模，F 为 E 的子模，B 为外代数 $\wedge$ (E)，而 $\Im$ 为 B 中由 F 的元素在 B 中的典范像生成的双边理想。令 $\operatorname{gr}^{\Im}(B)$ 为 B 按 $\Im$-进滤过所得的伴随分次环。

**(a)** 定义一个满射的典范（非分次）A-代数同态 $(\wedge (\mathbf{F})) \otimes_{\mathbf{A}}^{g}(\wedge (\mathbf{E} / \mathbf{F})) \to \mathrm{gr}^{\Im} (\mathbf{B})$（这里指分次代数的斜张量积（代数，第 III 章）。

**(b)** 证明若 $\mathbf{F}$ 在 $\mathbf{E}$ 中有补子模，则 (a) 中定义的同态是同构。

**(c)** 取 $\mathbf{A} = \mathbf{Z}$、$\mathbf{E} = \mathbf{Z} / 4\mathbf{Z}$、$\mathbf{F} = 2\mathbf{Z} / 4\mathbf{Z}$；证明此时 (a) 中定义的同态不是单射。

## 解答

**(a)** $F$ 的元素在 $\Im/\Im^2$ 中给出权重 $1$ 的像，而 $E/F$ 的元素经任意提升在 $B/\Im$ 中给出权重 $0$ 的像。两类映射都遵守交错关系，彼此也满足由通常外次数决定的反交换关系，故外代数的泛性质给出所求斜张量积同态。每个 $\Im^q/\Im^{q+1}$ 由 $q$ 个 $F$ 元素和其余 $E$ 元素的外积的类生成，所以满射。

**(b)** 若 $E=F\oplus P$，则 $B=\Lambda F\otimes^g\Lambda P$。$\Im^q$ 对应于其中 $F$ 外次数至少为 $q$ 的直和部分，所以每个分次商恰为 $\Lambda^qF\otimes\Lambda P$。与 $P\simeq E/F$ 结合可知 (a) 的映射同构。

**(c)** $E$ 循环，故 $\Lambda^2 E=0$。但斜张量积的双次数 $(1,1)$ 项是 $F\otimes_{\mathbb Z}(E/F)\simeq\mathbb Z/2$。这个非零项的像来自两个一次元素的外积，因 $\Lambda^2 E=0$ 全为零，故映射不单射。

---
