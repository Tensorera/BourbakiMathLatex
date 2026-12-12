## 题面

**第 1 题**

设 A 为一个维数为 1 的半局部诺特整环。

**a)** A 的整闭包是有限 A-代数，当且仅当 A 的完备化 $\hat{\mathbf{A}}$ 是约化的。（若 $\hat{\mathbf{A}}$ 是约化的，使用 § 4 第 2 号定理 2 的推论。反之，将情形化归到 A 是整闭的情形，并仿照 § 4 第 4 号定理 3 的证明进行论证。）

**b)** 以下三个条件等价：

**(i)** A 是日式环；

**(ii)** A 是 Nagata 环；

**(iii)** $\hat{\mathbf{A}}$ 是约化的，并且若 $q_{1},\ldots,q_{n}$ 是 $\hat{\mathbf{A}}$ 的极小素理想，则域 $\kappa(q_{i})$ 是 A 的分式域的可分扩张。

## 解答

**a)** 若 $\widehat A$ 既约，则它的整闭包在其总分式环中有限（§4 第 2 号）。由完备化忠实平坦，$A$ 的每个非零元在 $\widehat A$ 中仍正则。因而将 $A$ 的整闭包 $B\subset\operatorname{Frac}(A)$ 张量到 $\widehat A$，所得环嵌入 $\widehat A$ 的总分式环，且全体元素在 $\widehat A$ 上整。它是上述有限整闭包的子模，故有限；由忠实平坦下降，$B$ 在 $A$ 上有限。

反过来，若 $B$ 有限，则它是维数 $1$ 的半局部 Noether 正规整环。其极大理想处的局部环均是离散赋值环（习题 2）。$\widehat A\otimes_A B$ 是 $B$ 的半局部完备化，等于这些离散赋值环的完备化的有限积，故既约。平坦性使 $\widehat A\to \widehat A\otimes_A B$ 单射，故 $\widehat A$ 也既约。

**b)** 除零理想外，$A$ 的所有素理想均为极大理想，商环为域，自动为日式环。因此 (i) 与 (ii) 等价。记 $K=\operatorname{Frac}A$、$S=A\setminus0$。如果 (i) 成立，每个有限域扩张 $E/K$ 中的整闭包 $B_E$ 有限，且 $\widehat A\otimes_A B_E$ 如 a) 为既约环。局部化后知 $(S^{-1}\widehat A)\otimes_KE$ 既约。取 $E=K$ 已知 $\widehat A$ 既约。$S^{-1}\widehat A$ 为零维 Noether 环（$A$ 的非零极大理想在 $\widehat A$ 上的纤维为零维），故在此情形是 $\prod_i\kappa(q_i)$；于是各 $\kappa(q_i)\otimes_KE$ 对所有有限 $E$ 皆既约，即各 $\kappa(q_i)/K$ 可分。

反之，在 (iii) 下 $(S^{-1}\widehat A)\otimes_KE$ 既约。取 $E$ 中的有限 $A$-子代数 $D$，其分式域为 $E$（把域的一组基的元素各乘适当的非零分母，使它们在 $A$ 上整）。$\widehat D=\widehat A\otimes_A D$ 对 $S$ 无挠，且其 $S$-局部化就是上述既约环，故 $\widehat D$ 既约。由 a)，$D$ 在 $E$ 中的整闭包为有限 $D$-模，也即有限 $A$-模。因此 (i) 成立。

---
