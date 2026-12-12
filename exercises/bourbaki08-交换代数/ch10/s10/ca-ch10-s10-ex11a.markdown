## 题面

**第 11 题**

设 A 为 Noether 局部环，I 为 A 上的一个 Matlis 模，M 为有限生成 A-模。令 $\mu^{p} = \dim_{\kappa_{A}} \operatorname{Ext}_{A}^{p}(\kappa_{A}, M)$ 对每个 $p \geqslant 0$（参见 § 8, 习题 4）。证明分次 A-模 H $_{A}$ (M) 与一个复形 $\ldots \to 0 \to I^{\mu^{0}} \to I^{\mu^{1}} \to \ldots$ 的同调等同（见该处）。特别地，若 M 非零，则有 $\mu^{p} \neq 0$ 对 $p = \text{prof}(M)$ 与 $p = \dim(M)$（习题 4）。

## 解答

取 $M$ 的极小内射分解 $J^\bullet$。§8 习题 4 的 Matlis 分解给
$$
J^p\simeq\bigoplus_{\mathfrak q\in\operatorname{Spec}(A)}
E_A(A/\mathfrak q)^{(\mu^p(\mathfrak q,M))}.
$$
若 $\mathfrak q\ne\mathfrak m$，有 $x\in\mathfrak m\setminus\mathfrak q$ 在该内射包上作用可逆，所以它无 $\mathfrak m$-幂挠元。若 $\mathfrak q=\mathfrak m$，该内射包就是 $I$，且全由 $\mathfrak m$-幂挠元组成。故 $\Gamma_{\mathfrak m}(J^p)\simeq I^{\mu^p}$，取子复形的微分即得题称复形，其同调由定义为局部上同调。

$M\ne0$ 时，深度是 $\operatorname{Ext}_A^p(k,M)$ 首次非零的次数，故 $\mu^{\operatorname{depth}M}\ne0$。又由习题 4，$H_{\mathfrak m}^{\dim M}(M)\ne0$，故表示它的复形在该次的项不能为零，给 $\mu^{\dim M}\ne0$。

---
