## 题面

**第 7 题**

在下列习题中，假设 §5 的假设和记号成立。F 表示自由群 $\mathrm{F}(\mathbf{X})$，g 表示从 F 到 Magnus 群 $\Gamma(\mathbf{X})$ 的唯一同态，满足 $g(x)=1+x$ 对所有 $x\in X$ 成立（参见~定理 1）。

沿用习题 6 的记号。

**(a)** 令 G 是类 $<c$ 的幂零群，令 $(i, \overline{G})$ 是 G 的一个 P-包络。令 $\rho: \mathrm{F}^{c} \to \mathrm{G}$ 是满同态（适当选取 X 时这样的同态存在），令 $\bar{\rho}$ 是相应的 $\mathrm{F}_{\mathbf{P}}^{c} \in \overline{G}$ 的同态（§4，习题 15）。同态 $\bar{\rho}$ 是满射，并将 $\mathrm{C}^{n}\mathrm{F}_{\mathbf{P}}^{c} = \mathrm{F}_{\mathbf{P}, n}^{c}$ 映到 $\mathrm{C}^{n}\overline{G}$ 上。证明 $\mathrm{C}^{n}\overline{G}$ 是 $i(\mathrm{C}^{n}\mathrm{G})$ 在 $\overline{G}$ 中的 P-包络，并且李代数 $\mathrm{gr}(\overline{G})$ 可与 $\mathbf{Z}_{\mathbf{P}} \otimes \mathrm{gr}(\mathrm{G})$ 相识别。

**(b)** 推出 G 是 P-可除且 P-无挠的，当且仅当各个 $C^{n}G/C^{n+1}G$ 具有这些性质。

## 解答

**(a)** 设 $R=\ker\rho$。由 §4 第 15 题，$\overline G$ 可识别为 $F_P^c$ 对 $R$ 的 $P$-饱和取商；故 $\bar\rho$ 满射，并由交换子的定义满射各下中心项。第 6 题说明 $C^nF_P^c$ 是 $C^nF^c$ 的 $P$-饱和，且自身 $P$-可除。其像 $C^n\overline G$ 亦 $P$-可除。由于 $\overline G$ 为 $P$-无挠幂零群，任何其中的 $P$-可除子群都是饱和的（一个元素的 $P$ 次根至多一个）。又该像的每个元素可取 $P$ 次幂落在 $i(C^nG)$ 中。因此 $C^n\overline G$ 恰是 $i(C^nG)$ 的饱和，连同限制映射是 $C^nG$ 的包络。

令 $A_n=C^nG/C^{n+1}G$、$\bar A_n=C^n\overline G/C^{n+1}\overline G$。后者因分母正规且饱和，既 $P$-可除又 $P$-无挠。其每个元素的某个 $P$ 倍来自 $A_n$。若 $x\in C^nG$ 的类映为零，则 $i(x)\in C^{n+1}\overline G$。由上述饱和性质，有 $P$-整数 $s$ 及 $z\in C^{n+1}G$ 使 $i(x)^s=i(z)$。于是 $x^s z^{-1}$ 为 $P$-挠元，因此 $A_n$ 中 $x$ 的类为 $P$-挠。反向所有 $P$-挠类当然进核。故 $\mathbb Z_P\otimes A_n\to\bar A_n$ 为同构，且这些映射由群同态诱导，保李括号。因为目标中的 $P$ 整数乘法可逆，该相容性也延伸到局部化，得到分次李代数同构。

**(b)** 若 $G$ 已 $P$-可除且 $P$-无挠，取自身为包络，由 (a) 得各下中心商有此性质。反之，若每层都有此性质，则 $i$ 在各关联分次上为同构。利用下中心列有限终止逐层提升，$i$ 本身满射；逐层追踪一个核元素，又得它在每个滤子项中，因而为单位。故 $G\simeq\overline G$，得到所需性质。

---
