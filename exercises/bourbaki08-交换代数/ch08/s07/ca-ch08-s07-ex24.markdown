## 题面

**第 24 题**

\* 设 A 为诺特局部环，$\widehat{A}$ 为其完备化。本习题旨在证明下列性质等价：

**(i)** A 是正则环；

**(ii)** $\hat{\mathbf{A}}$ 是等维的且没有嵌入素理想，并且 $e(\mathbf{A}) = 1$；

**(iii)** $\hat{\mathbf{A}}$ 是整环且 $e(\mathbf{A}) = 1$。

证明蕴含 (i) $\Rightarrow$ (ii) $\Rightarrow$ (iii)。注意 (iii) 蕴含等式 $e(\hat{\mathbf{A}}) = 1$，且为证明 (iii) $\Rightarrow$ (i)，只需证明 $\hat{\mathbf{A}}$ 是正则环。因此，为证明 (iii) $\Rightarrow$ (i)，可以假设 A 完备，以下均如此。我们先处理剩余域 $\kappa_{\mathrm{A}}$ 含有无穷多个元素的情形。对 A 的维数作归纳。考察 $\dim(A) = 0$ 的情形，以下设 $\dim(A) > 0$。此时存在表面元素 $x \in \mathrm{A}$（§ 7, no. 5, 注记 4）。根据串联性（习题 22）及 § 3, no. 1, 命题 1，对于包含 xA 的每个极小素理想 p，都有 $\dim(A/p) = \dim(A/xA)$。由于有 $e(\mathrm{A}/x\mathrm{A}) = 1$（§ 7, no. 5, 定理 1），包含 xA 的极小素理想中存在唯一一个 p，且有 $xA_{p} = pA_{p}$、$e(\mathrm{A}/p) = 1$（习题 23）。根据归纳假设，A/p 是正则环，因而是整闭的（§ 5, no. 2, 定理 1 的推论 1）。由 Hironaka 引理（习题 22）推出 p = xA。因此 A/xA 是正则环，并且由于 A 是整环，A 是正则环（§ 5, no. 3, 命题 2）。

现在假设 $\kappa_{A}$ 是有限域。证明只需证明爆破 A]X[（IX, 附录, no. 2）是正则环。注意 A 以及由此得到的 A]X[ 同构于正则环的商（IX, § 2, no. 5, 定理 3），且 $e(A]X[)=1$。根据 Macaulay 环理论（第 X 章），完备化 $\widehat{A]X[}$ 是等维的且没有嵌入素理想。推出 $\widehat{A]X[}$ 是整环（习题 23）且 $e(\widehat{A]X[})=1$，因而 $A]X[$ 是正则环。得出结论。*

## 解答

---
