## 题面

令 E 为一个集合，并令 f 为从 $\mathfrak{P}(\mathbf{E}) - \{\varnothing\}$ 到 E 中的一个映射，使得对于 E 的每个非空子集 X，我们有 $f(\mathbf{X}) \in \mathbf{X}$ （“选择函数”）。

(a) 设 $\mathfrak{b}$ 为一个基数，并令 $\mathbf{A}$ 为 $x \in \mathbf{E}$ 中所有使得 $\operatorname{Card}(\overline{f}^1(x)) \leqslant \mathfrak{b}$ 的元素所成的集合 . 证明：如果 $\mathfrak{a} = \operatorname{Card}(\mathbf{A})$ ，那么 $2^{\mathfrak{a}} \leqslant 1 + \mathfrak{a}\mathfrak{b}$ （注意，如果 $\mathbf{Y} \subset \mathbf{A}$ 和 $\mathbf{Y} \neq \emptyset$ ，那么 $f(\mathbf{Y}) \in \mathbf{A}$ ).

(b) 设 B 是所有 $x \in E$ 所成的集合，使得对每个非空子集 $X$ （$f^{-1}(x)$ 的子集）, 都有 Card $(X) \leqslant \mathfrak{b}$ . 证明 Card $(B) \leqslant \mathfrak{b}$ .

## 解答

**(a)** 在 $\mathfrak P(A)\setminus\{\varnothing\}$ 上限制 $f$，其值仍在 $A$，因为所选值属于输入集合。此限制的每个纤维包含在原纤维中，故基数至多 $\mathfrak b$。按 $A$ 中的取值对非空子集分块，再加入空集，得到
$$
2^{\mathfrak a}=|\mathfrak P(A)|\le 1+\mathfrak a\mathfrak b.
$$

**(b)** 对每个 $x\in E$，纤维 $f^{-1}(x)$ 非空，因为 $f(\{x\})=x$。取整条纤维作为所述非空子集，说明 $B=A$。若 $\mathfrak a>\mathfrak b$ 且 $\mathfrak a$ 无穷，则 $1+\mathfrak a\mathfrak b\le\mathfrak a$，由 (a) 得 $2^{\mathfrak a}\le\mathfrak a$，与 Cantor 定理矛盾。若 $\mathfrak a=n$ 有限且 $\mathfrak b\le n-1$，仍有矛盾，因为 $2^n>1+n(n-1)$ 对 $n\ge1$ 恒成立。确实 $n=1,2$ 可直接看出，之后用 $2^n\ge 2n$ 比较两边从 $n$ 到 $n+1$ 的增量。故 $\mathfrak a\le\mathfrak b$，即所求。

---
