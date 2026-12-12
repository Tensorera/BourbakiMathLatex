## 题面

**第 22 题**

设 g 是特征为 p 的环 K 上的李 p-群（p 为素数）。令 $x \mapsto x^{[p]}$ 表示 p-映射。对于 g 的每个子集 E，令 $E^{p}$ 表示由 $x^{p}$（其中 $x \in E$）生成的 g 的子模。理想 $a \subset g$ 若满足 $a^{p} \subset a$，则称为 p-理想。

**(a)** 对于理想 $\mathfrak{a} \subset \mathfrak{g}$，它为 $p$-理想的充要条件是它是某个 $p$-同态的核（练习 20）。

**(b)** 两个 $p$-理想之和是 $p$-理想。$p$-理想与 $p$-子代数之和是 $p$-子代数。

**(c)** 设 $\mathfrak{h}$ 是 $\mathfrak{g}$ 的李子代数。最小李 $p$-子代数（包含 $\mathfrak{h}$）是 $\mathfrak{h} + \mathfrak{h}^p + \mathfrak{h}^{p^2} + \cdots = \overline{\mathfrak{h}}$；若记 $\mathfrak{h}_i = \mathfrak{h} + \mathfrak{h}^p + \cdots + \mathfrak{h}^{p^i}$，则 $\mathfrak{h}_i$ 是 $\overline{\mathfrak{h}}$ 的理想，且 $\overline{\mathfrak{h}}/\mathfrak{h}$ 是交换的。若 $\mathfrak{h}$ 是 $\mathfrak{g}$ 的理想，则 $\mathfrak{h}_i$ 和 $\overline{\mathfrak{h}}$ 也是理想，并且后者是最小 $p$-理想，包含 $\mathfrak{h}$。

**(d)** g 的任意子模的正规化子和中心化子都是 g 的 p-子代数。

## 解答

用 $x^{[p^i]}$ 表示 $p$-映射迭代 $i$ 次。

**(a)** 一个 $p$-同态的核显然是 $p$-理想。反过来，若 $\mathfrak a$ 是 $p$-理想，则对于 $a\in\mathfrak a$，$(x+a)^{[p]}-x^{[p]}=a^{[p]}+\Lambda_p(x,a)\in\mathfrak a$，因为混合项是含 $a$ 的括号之和。因此商李代数继承 $p$-映射，商映射即所求。

**(b)** 设 $\mathfrak a$ 是 $p$-理想而 $\mathfrak b$ 是 $p$-子代数。括号封闭性来自理想性，而 $(a+b)^{[p]}-b^{[p]}\in\mathfrak a$ 由（a）的计算成立。若 $\mathfrak b$ 也是理想，则和已经是李理想，因而是 $p$-理想。

**(c)** 当 $x,y\in\mathfrak h$ 时，$[x^{[p^i]},y]\in\mathfrak h$，因为 $\operatorname{ad}(x^{[p^i]})=(\operatorname{ad}x)^{p^i}$。故首个括号 $[y,x^{[p^i]}]$ 落在 $\mathfrak h$，再反复施 $\operatorname{ad}y$ 得 $[y^{[p^j]},x^{[p^i]}]\in\mathfrak h$。于是 $S=\sum_{i\ge0}\mathfrak h^{p^i}$ 的所有括号均落在 $\mathfrak h$，从而 $\mathfrak h_i\triangleleft S$，且 $S/\mathfrak h$ 交换。又 $p$-映射使每个生成元的迭代次数增加一，作用于有限线性组合时的混合项落在 $\mathfrak h$，故 $S$ 是 $p$-子代数。包含 $\mathfrak h$ 的任何 $p$-子代数必包含这些迭代幂，给出最小性。若 $\mathfrak h\triangleleft\mathfrak g$，则 $[x^{[p^i]},z]=(\operatorname{ad}x)^{p^i}z\in\mathfrak h$ 对 $z\in\mathfrak g$ 同样成立，故每个 $\mathfrak h_i$ 与 $S$ 都是理想。

**(d)** 若 $\operatorname{ad}x$ 保持给定子模，则它的 $p$ 次幂也保持该子模；若它在该子模上为零，其 $p$ 次幂也为零。结合 Jacobi 恒等式给出的括号封闭性，得到两者均为 $p$-子代数。

---
