## 题面

设 A 是一个环，M 是一个 A-模。证明若 M 是生成模，则右 A-模 $\mathrm{M}^{*} = \mathrm{Hom}_{\mathrm{A}}(\mathrm{M}, \mathrm{A}_{s})$ 是生成模。用一个例子证明 $M^{*}$ 可以是生成模而 M 不是（参见习题 6）。

## 解答

若 $M$ 是生成模，左正则模 $A$ 是 $M^n$ 的一个直因子。取 $A$-对偶得到右正则模 $A$ 是 $(M^*)^n$ 的直因子，所以 $M^*$ 生成右 $A$-模。

取习题 6 的 $A=\prod_i A_i$、$M=\bigoplus_i Ae_i$，其中非零因子有无限多个。对偶把该直和化为 $\prod_i\operatorname{Hom}_A(Ae_i,A)$，而在 $e_i$ 上取值识别各分量为右模 $e_iA$。所以 $M^*\simeq\prod_i e_iA\simeq A$，故它生成，$M$ 却不生成。

---
