## 题面

**第 12 题**

使用第三章，§ 2，第 8 节，定理 1 的推论 3 证明第 8 节命题 5。

## 解答

令 $B=A[[X]]$，$M$ 是次数小于 $s$ 的多项式的 $A$-模。考虑 $A$-线性映射
$$
u:M\oplus B\longrightarrow B,\qquad (r,g)\longmapsto r+fg.
$$
在级数模上用系数逐项属于 $\mathfrak m^n$ 的子模定义滤过，在 $M$ 上取诱导滤过，和模上取直和滤过。由 $A$ 完备 Hausdorff，这些滤过穷尽、分离且完备。这里逐系数定义滤过，不需要 $\mathfrak m^n$ 有限生成。

记 $V_n=\mathfrak m^n/\mathfrak m^{n+1}$，则在第 $n$ 次分次分量上，$\operatorname{gr}(u)$ 作用为
$$
V_n[X]_{<s}\oplus V_n[[X]]\longrightarrow V_n[[X]],\qquad
(r,g)\longmapsto r+\bar f g.
$$
$\bar f=X^s h$，其中 $h\in (A/\mathfrak m)[[X]]$ 为单位。因此 $\bar f V_n[[X]]=X^s V_n[[X]]$ 且乘以 $\bar f$ 单射。每个级数唯一分成前 $s$ 项和其余诸项，这给出分次映射的双射性。由第三章 §2 第 8 段定理 1 的推论 3，$u$ 自身为双射，得到 $B=M\oplus fB$，并且 $f$ 不是零因子。

---
