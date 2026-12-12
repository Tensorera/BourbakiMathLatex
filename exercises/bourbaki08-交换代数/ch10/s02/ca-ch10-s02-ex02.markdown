## 题面

**第 2 题**

设 A 为 Macaulay 局部环，并设 $\mathfrak{p} \in \operatorname{Spec}(A)$ 。证明我们有 $\dim(\widehat{A}/\mathfrak{q}) = \dim(A/\mathfrak{p})$ （对每个 $\mathfrak{q} \in \operatorname{Ass}(\widehat{A}/\mathfrak{p}\widehat{A})$ ）。特别地，环 $\widehat{\mathrm{A}}/\mathfrak{p}\widehat{A}$ 没有嵌入素理想。

## 解答

$A\to\widehat A$ 忠实平坦，$\widehat A$ 和它的各局部化是 Macaulay 环。设 $\mathfrak q\in\operatorname{Ass}(\widehat A/\mathfrak p\widehat A)$。每个 $a\notin\mathfrak p$ 在 $A/\mathfrak p$ 上单射，平坦性使它在 $\widehat A/\mathfrak p\widehat A$ 上也单射。因此 $\mathfrak q$ 缩回 $\mathfrak p$。局部平坦映射 $A_\mathfrak p\to\widehat A_\mathfrak q$ 两环均 Macaulay，所以用深度和维数的纤维公式可知闭纤维 $\widehat A_\mathfrak q/\mathfrak p\widehat A_\mathfrak q$ 是 Macaulay 的，又因相伴性深度为零，故维数为零。于是 $\mathfrak q$ 在 $\mathfrak p\widehat A$ 上方极小且 $\operatorname{ht}\mathfrak q=\operatorname{ht}\mathfrak p$。

完备局部 Macaulay 环等维且链长公式成立，所以每个以上 $\mathfrak q$ 的 $\dim(\widehat A/\mathfrak q)$ 都相等。它们的最大值是 $\dim(\widehat A/\mathfrak p\widehat A)=\dim(A/\mathfrak p)$（完备化保持有限模维数），故每个都取这个值。

---
