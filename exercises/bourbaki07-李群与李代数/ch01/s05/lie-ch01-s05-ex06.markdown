## 题面

**第 6 题**

第 5 节的约定除非另有说明均有效。

**(a)** 验证以下乘法表定义了一个 5 维可解李代数 g：

$$
\begin{array}{r} \left[ x _ {1}, x _ {2} \right] = x _ {5}, \qquad \left[ x _ {1}, x _ {3} \right] = x _ {3}, \qquad \left[ x _ {2}, x _ {4} \right] = x _ {4} \\ \left[ x _ {1}, x _ {4} \right] = \left[ x _ {2}, x _ {3} \right] = \left[ x _ {3}, x _ {4} \right] = \left[ x _ {5}, \mathfrak {g} \right] = 0. \end{array}
$$

**(b)** 证明 $\mathfrak{g}$ 关于 Killing 形式的正交子空间是 $\mathcal{D}\mathfrak{g} = \mathrm{K}x_3 + \mathrm{K}x_4 + \mathrm{K}x_5$。由此推出 $\mathcal{D}\mathfrak{g}$ 是 $\mathfrak{g}$ 的最大幂零理想。

**(c)** 证明不存在 $\mathcal{D}\mathfrak{g}$ 在 $\mathfrak{g}$ 中的补子代数。由此推出 $\mathfrak{g}$ 不是交换代数与一个幂零理想的半直积。（证明该幂零理想必然就是 $\mathcal{D}\mathfrak{g}$。）

## 解答

令 $W=\langle x_3,x_4,x_5\rangle$。

**(a)** $W$ 交换，$x_1,x_2$ 在 $W$ 上分别作用为投影到 $Kx_3,Kx_4$ 的算子。这两个作用交换，且 $[x_1,x_2]=x_5$ 对 $W$ 的作用是零。含一个 $W$ 元素的 Jacobi 恒等式由此成立，含两个 $W$ 元素时显然成立，而只含 $x_1,x_2$ 时由交错性成立。导出代数是 $W$，故可解。

**(b)** 对 $x=\sum a_i x_i$，其伴随作用在 $W$ 上是 $\operatorname{diag}(a_1,a_2,0)$，在商上为零。若 $y=\sum b_i x_i$，Killing 形式是 $a_1b_1+a_2b_2$，故正交子空间即 $W$。若 $\mathfrak n$ 为幂零理想，任意 $x\in\mathfrak n$ 的伴随作用先把 $\mathfrak g$ 映到 $\mathfrak n$，再于此理想上幂零，从而 $a_1=a_2=0$。所以 $\mathfrak n\subseteq W$，而 $W$ 本身交换，正是最大的。

**(c)** 若有补子代数，可升商基为 $x_1+u,x_2+v$（$u,v\in W$）。这两元素必须对易，因为它们的括号在补子与 $W$ 的交中。但计算括号时除了固定的 $x_5$ 项，只可能增添 $x_3,x_4$ 项，故不可能为零。若存在有交换因子的半直积分解，其幂零理想包含导出代数 $W$，由（b）又包含于 $W$，也导致上述矛盾。

---
