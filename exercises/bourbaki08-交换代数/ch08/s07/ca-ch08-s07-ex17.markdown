## 题面

**第 17 题**

设 A 为诺特局部环，具有长度 $d = \dim(A)$ 的完全相交序列；令 $\mathfrak{a}$ 为由此序列生成的理想，令 $f \in A$ 为关于 $\mathfrak{a}$ 整但不属于该理想的元素（例如 $A = k[[X_1, ..., X_d]]$，其中 k 为域，$\mathfrak{a} = (X_1^k, ..., X_d^k)$，且 $f = X_1^{k-1}X_2$）。令 $\mathfrak{a}' = \mathfrak{a} + fA$。证明有不等式 $e_{\mathfrak{a}'}(A) > \text{long}(A/\mathfrak{a}')$。

## 解答

完全割的极大参数序列给 $\operatorname{gr}_{\mathfrak a} A\simeq (A/\mathfrak a)[T_1,\ldots,T_d]$，故 $e_{\mathfrak a}(A)=\ell(A/\mathfrak a)$。又因 $f$ 整于 $\mathfrak a$，习题 9 说明 $\mathfrak a$ 是 $\mathfrak a'$ 的约化，习题 19 或直接按两边理想幂夹逼给 $e_{\mathfrak a'}(A)=e_{\mathfrak a}(A)$。而 $f\notin\mathfrak a$ 意味着从 $A/\mathfrak a$ 到 $A/\mathfrak a'$ 的商有非零有限长度核。因此 $\ell(A/\mathfrak a')<\ell(A/\mathfrak a)=e_{\mathfrak a'}(A)$。

题示例在 $d,k\ge2$ 时，$f\notin\mathfrak a$ 可比较单项式指数，并有 $f^k=(X_1^k)^{k-1}X_2^k\in\mathfrak a^k$，故 $f$ 整于 $\mathfrak a$。

---
