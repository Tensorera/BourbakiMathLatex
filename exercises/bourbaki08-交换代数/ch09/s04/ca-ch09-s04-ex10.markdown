## 题面

**第 10 题**

设 A 是一个局部诺特整环，$\hat{\mathbf{A}}$ 是其完备化，$\mathfrak{p}_1, \ldots, \mathfrak{p}_n$ 是 $\hat{\mathbf{A}}$ 的极小素理想，并且对于 $1 \leqslant i \leqslant n$，置 $\mathbf{B}_i = \hat{\mathbf{A}} / \mathfrak{p}_i$。

**a)** 环 $\mathbf{B}_i$ 是日式的。

**b)** $\overline{\mathbf{B}}_{i}$ 是 $\mathbf{B}_{i}$ 的整闭包，且是 Krull 环。

**c)** $\overline{\mathbf{A}}$ 是 $\mathbf{A}$ 的整闭包，且是 Krull 环。（使用习题 8 和 VII，§ 1，第 3 号，例 3 和 4。）

**d)** $\overline{\mathrm{A}}$ 只有有限个极大理想，并且它们的剩余域是 A 的剩余域的有限扩张。（使用习题 9(b)。）

**e)** 对于 A 的每个素理想 p，$\overline{A}$ 在 p 之上的素理想 P 只有有限多个，并且域 $\kappa(\mathfrak{P})$ 是 $\kappa(p)$ 的有限扩张（将情形化归到 A 是以 p 为极大理想的局部环的情形。）

## 解答

**a)** 每个 $B_i$ 是完备 Noether 局部整环，由 §4 第 2 号的定理是日式环。

**b)** 其整闭包有限于 $B_i$，所以是 Noether 整闭整环，故为 Krull 环（第 VII 章 §1）。

**c)** 利用完备化忠实平坦，习题 8 将 $\overline A$ 写为 $K$ 中各 $\overline B_i$ 的逆像的交。把每个 $\overline B_i$ 的 Krull 赋值限制到 $K$ 上；若限制非平凡，其值群是 $\mathbb Z$ 的非零子群，归一化后仍为离散赋值。有限个原 Krull 环保证所得赋值族对每个 $K^*$ 元素仍只有有限个非零赋值；去掉平凡项后其赋值环的交恰为 $\overline A$。由 Krull 环的赋值判别，结论成立。

**d)** 整性使 $\overline A$ 的每个极大理想都在 $A$ 的极大理想之上。由习题 9 b)，该纤维的约化坐标环为有限维的剩余域代数，所以只有有限个素理想，其剩余域均有限。

**e)** 在 $\mathfrak p$ 处局部化，整闭包与此局部化可交换；在 $\mathfrak p$ 之上的素理想成为该整闭包的极大理想。应用 d)。

---
