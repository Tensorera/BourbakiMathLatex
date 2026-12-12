## 题面

**第 14 题**

设 $\rho: A \to B$ 为诺特环的同态，使 $B$ 成为忠实平坦的 $A$-模。

**a)** 若 B 为正则环，则 A 为正则环（参见 p. 94, 习题 2 和 3）。

**b)** 若 A 为正则环，且对于 A 的每个极大理想 m，B/mB 都是正则环，则 B 为正则环。（通过局部化归约到 A、B 为局部环且 ρ 为局部同态的情形。此时有 dim(B) = dim(A) + dim(B/mB)（§ 3, no. 4, 命题 7 的推论 1）。为 B 构造一个含有 dim(B) 项的正则序列。）

## 解答

**(a)** 任取 $\mathfrak p\in\operatorname{Spec}A$，忠实平坦性给出上方的 $\mathfrak q\in\operatorname{Spec}B$。$A_{\mathfrak p}\to B_{\mathfrak q}$ 平坦且是局部同态，因而忠实平坦。$B_{\mathfrak q}$ 正则，故由习题 2、3，$A_{\mathfrak p}$ 的同调维数有限，因而正则。于是 $A$ 正则。

**(b)** 题面只检查 $A$ 的极大理想上的纤维，按这个表述不成立。取 $A=k[t]_{(t)}$、$K=k(t)$，令 $B=A\times K[\epsilon]/(\epsilon^2)$，通过对角映射视为 $A$-代数。它 Noether 且忠实平坦，因为第二分量是 $K$ 上自由模而第一分量就是 $A$。$A$ 正则，唯一极大理想 $(t)$ 的纤维是 $k$，但 $B$ 的第二分量是非约化零维局部环，故不正则。这个分量的极大理想在 $A$ 中收缩为非极大的零理想。

若改为检查所有 $\mathfrak p$ 上的纤维 $B\otimes_A\kappa(\mathfrak p)$，则结论成立。事实上对 $\mathfrak q$ 及其收缩 $\mathfrak p$ 局部化，记底环为 $(R,\mathfrak m)$，上环为 $(D,\mathfrak n)$。平坦局部维数公式给出 $\dim D=\dim R+\dim D/\mathfrak mD$。提升纤维的一组正则坐标，再加入 $R$ 的一组正则坐标的像，便生成 $\mathfrak n$，故其嵌入维数至多这个等于 $\dim D$ 的数。已知嵌入维数总不小于维数，所以 $D$ 正则。如果另有条件保证每个 $B$ 的极大理想在 $A$ 中收缩为极大理想，例如 $B$ 整于 $A$，则原纤维假设也足够，由习题 6(a) 对极大理想检查即可。

---
