## 题面

**第 24 题**

\* 设 A 为诺特局部环，$\widehat{A}$ 为其完备化。本习题旨在证明下列性质等价：

**(i)** A 是正则环；

**(ii)** $\hat{\mathbf{A}}$ 是等维的且没有嵌入素理想，并且 $e(\mathbf{A}) = 1$；

**(iii)** $\hat{\mathbf{A}}$ 是整环且 $e(\mathbf{A}) = 1$。

证明蕴含 (i) $\Rightarrow$ (ii) $\Rightarrow$ (iii)。注意 (iii) 蕴含等式 $e(\hat{\mathbf{A}}) = 1$，且为证明 (iii) $\Rightarrow$ (i)，只需证明 $\hat{\mathbf{A}}$ 是正则环。因此，为证明 (iii) $\Rightarrow$ (i)，可以假设 A 完备，以下均如此。我们先处理剩余域 $\kappa_{\mathrm{A}}$ 含有无穷多个元素的情形。对 A 的维数作归纳。考察 $\dim(A) = 0$ 的情形，以下设 $\dim(A) > 0$。此时存在表面元素 $x \in \mathrm{A}$（§ 7, no. 5, 注记 4）。根据串联性（习题 22）及 § 3, no. 1, 命题 1，对于包含 xA 的每个极小素理想 p，都有 $\dim(A/p) = \dim(A/xA)$。由于有 $e(\mathrm{A}/x\mathrm{A}) = 1$（§ 7, no. 5, 定理 1），包含 xA 的极小素理想中存在唯一一个 p，且有 $xA_{p} = pA_{p}$、$e(\mathrm{A}/p) = 1$（习题 23）。根据归纳假设，A/p 是正则环，因而是整闭的（§ 5, no. 2, 定理 1 的推论 1）。由 Hironaka 引理（习题 22）推出 p = xA。因此 A/xA 是正则环，并且由于 A 是整环，A 是正则环（§ 5, no. 3, 命题 2）。

现在假设 $\kappa_{A}$ 是有限域。证明只需证明爆破 A]X[（IX, 附录, no. 2）是正则环。注意 A 以及由此得到的 A]X[ 同构于正则环的商（IX, § 2, no. 5, 定理 3），且 $e(A]X[)=1$。根据 Macaulay 环理论（第 X 章），完备化 $\widehat{A]X[}$ 是等维的且没有嵌入素理想。推出 $\widehat{A]X[}$ 是整环（习题 23）且 $e(\widehat{A]X[})=1$，因而 $A]X[$ 是正则环。得出结论。*

## 解答

**(i) $\Rightarrow$ (ii) $\Rightarrow$ (iii)。** 正则局部环的完备化正则，故为整环，尤其等维且没有嵌入素理想。正则局部环重数为 $1$。重数在完备化下不变，因此由习题 23 b) 得 (ii) 蕴含 (iii)。

**(iii) $\Rightarrow$ (i)，剩余域无限。** 由于重数和正则性都可用完备化检验，可假设 $A$ 本身是完备局部整环、重数 $1$。按维数归纳。零维时 $A$ 是域。维数 $d>0$ 时，取 $\mathfrak m_A$-进滤过的表面元素 $x\in\mathfrak m_A$；可取其首阶为 $1$。它非零且是非零因子。表面元素的重数公式给出 $e(A/xA)=1$，且 $\dim(A/xA)=d-1$。完备局部整环的串联性及主理想定理说明 $A/xA$ 等维：$xA$ 的每个极小素理想高度为 $1$，故商的维数为 $d-1$。由习题 23 a)，只有一个这样的素理想 $\mathfrak p$，且 $A_{\mathfrak p}/xA_{\mathfrak p}$ 长度 $1$，即 $xA_{\mathfrak p}=\mathfrak pA_{\mathfrak p}$，又 $e(A/\mathfrak p)=1$。完备整环 $A/\mathfrak p$ 仍有无限剩余域，由归纳假设正则，从而整闭。习题 22 给出 $\mathfrak p=xA$，因此 $A/xA$ 正则。提升其极大理想的 $d-1$ 个生成元，再加 $x$，就生成了 $A$ 的极大理想，故 $A$ 正则。

**有限剩余域。** 置 $B=A[X]_{\mathfrak m_A A[X]}$。这是忠实平坦局部扩张，$\mathfrak m_B=\mathfrak m_AB$，剩余域 $\kappa_A(X)$ 无限。每个 $\mathfrak m_A$-进分次层经该剩余域扩张成为 $B$ 的对应层，故 $\dim B=\dim A$、嵌入维数相同，且 $e(B)=e(A)=1$。$B$ 是整环。由 Cohen 结构定理，完备环 $A$ 是正则局部环 $R$ 的商。于是 $B$ 是正则局部环 $R[X]_{\mathfrak m_R R[X]}$ 的整商。第 X 章的形式无混杂性定理适用于正则局部环的整商，给出 $\widehat B$ 等维且无嵌入素理想。也可用 $A$ 完备 Noether 因而优良，$B$ 本质有限型于 $A$ 亦优良，故其完备化既约且等维。由习题 23 b) 及 $e(\widehat B)=1$，$\widehat B$ 是整环。对 $\widehat B$ 应用无限剩余域的情形，得 $B$ 正则，继而由维数和嵌入维数相同得 $A$ 正则。

---
