## 题面

证明：若 A 是整环，则多项式环 $A[X_{\iota}]_{\iota \in I}$ 不是主理想整环，只要以下条件之一成立：1） $\operatorname{Card}(I) \geqslant 2$ ；2） A 不是域（考虑理想 $(\mathbf{X}_{\alpha}) + (\mathbf{X}_{\beta})$ ，对于 $\alpha \neq \beta$ ，以及 $(a) + (\mathbf{X}_{\alpha})$ ，其中 $a \neq 0$ 是A的一个不可逆元素）。

## 解答

若有两个不同的变量 $X_\alpha,X_\beta$，则 $(X_\alpha,X_\beta)$ 是真理想，因为令这两个变量为零可得到保单位的商映射。若它由 $h$ 生成，则 $h$ 整除 $X_\alpha$ 和 $X_\beta$。$X_\alpha$ 是素元，因为模去它所得的多项式环仍为整环，而它不整除 $X_\beta$。因此公因子 $h$ 只能是单位，与理想为真矛盾。

若 $A$ 不是域且 $I$ 非空，取 $0\ne a\in A$ 不可逆及 $X_\alpha$。类似地，$(a,X_\alpha)$ 是真理想，因为令 $X_\alpha=0$ 并将系数模 $(a)$ 后所得的环非零。若它为主理想，其生成元同时整除 $a$ 和素元 $X_\alpha$，而 $X_\alpha$ 不整除非零常数 $a$，又得矛盾。

第二种情形需要 $I\ne\varnothing$。若允许 $I=\varnothing$，多项式环就是 $A$ 本身，例如 $A=\mathbb Z$ 就是主理想整环。

---
