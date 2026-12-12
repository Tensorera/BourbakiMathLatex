## 题面

**第 10 题** ¶

设 G 是有限维实或复李群. 令

$$
p = \dim [ L (G), L (G) ].
$$

令 $(\mathrm{G},\mathrm{G})$ 具有其作为 $\mathbf{G}$ 的积分子群的结构. 存在 $\mathbf{V}$$e$$(\mathrm{G},\mathrm{G})$ 中 e 的一个邻域 $\mathbf{V}$, 使得 $p$ 中的每个元素都是 $\mathbf{G}$ 中元素的 p 个换位子的乘积. (令 $x_{1},y_{1},\ldots ,x_{p},y_{p}$ 为 $\mathbf{L}(\mathbf{G})$ 中的元素, 使 $[x_1,y_1]$ 构成 $\mathbf{L}(\mathbf{G})$ 的一个基. 对于  中的 $s,t$, 记$\mathbf{R}$

$$
\rho_ {i} (s, t) = (\exp s y _ {i}) ^ {- 1} (\exp t x _ {i}) ^ {- 1} (\exp s y _ {i}) (\exp t x _ {i}).
$$

将隐函数定理应用于映射

$$
\left(s _ {1}, t _ {1}, \dots , s _ {p}, t _ {p}\right) \mapsto \rho_ {1} \left(s _ {1}, t _ {1}\right) \dots \rho_ {p} \left(s _ {p}, t _ {p}\right)
$$

从 $\mathbf{R}^{2p}$ 到 (G, G).

## 解答

若 $G$ 连通，$(G,G)$ 是 Lie 代数 $[L(G),L(G)]$ 的积分子群。取 $p$ 对 $x_i,y_i$，使各 $[x_i,y_i]$ 为该导出 Lie 代数的基（题面这里应是导出代数的基）。对固定的小非零 $s$，题设 $\rho_i(s,t)$ 在 $t=0$ 为单位，而其 $t$ 导数为
$$
x_i-\operatorname{Ad}(\exp(-s y_i))x_i
=s[y_i,x_i]+O(s^2).
$$
故对充分小的 $s\ne0$，这 $p$ 个向量仍成基。于是 $t\mapsto\prod_i\rho_i(s,t_i)$ 在零处切映射为同构，逆函数定理给出像中的单位邻域，且其中每点正是 $p$ 个交换子的积。复情形参数可取在 $\mathbb C$ 中，等价地也可在底层实流形用这些复参数。当 $p=0$，连通情形导出群平凡，空积即满足。

原题若不要求 $G$ 连通，一般为假。取 $\mathbb R\rtimes\{\pm1\}$，非平凡元以取负作用。其 Lie 代数交换，故 $p=0$，但导出群为 $\mathbb R$（下一题的计算），在其单位邻域中有非单位元素，不能表示为空积。故需要上述连通性，或直接假定导出积分子群的 Lie 代数恰为 $[L(G),L(G)]$。

---
