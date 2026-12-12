## 题面

**第 1 题**

证明在命题 2 的陈述中，条件 (a) 可代之以：

$(a^{\prime})\operatorname{Tor}_{1}^{\mathbb{R}}(\rho_{*}(\mathbf{E}),\mathbf{F}) = 0$ ，对每个单生成右 S-模 E。

（为证明 (a') 蕴含 (a)，先考虑 E 由 n 个元素生成的情形，并对 n 用归纳法论证。）

## 解答

题面中的底环按命题 2 应为映射 $\rho:R\to S$ 的源 $R$。把 $\operatorname{Tor}_1^R(\rho_* E,F)=0$ 对所有右 $S$ 模 $E$ 的条件记作 (a)。显然 (a) 蕴含 (a′)。反之，若 $E$ 有 $n$ 个生成元，令 $E'$ 为前 $n-1$ 个所生成的子模，则 $E/E'$ 单生成。限制标量不改变短正合性；Tor 的长正合列包含
$$
\operatorname{Tor}_1^R(\rho_*E',F)\longrightarrow
\operatorname{Tor}_1^R(\rho_*E,F)\longrightarrow
\operatorname{Tor}_1^R(\rho_*(E/E'),F).
$$
两端分别由归纳和 (a′) 为零，故中项为零。一般的 $E$ 是其有限生成子模的过滤直极限。取 $F$ 的投射解消，张量积及过滤直极限的正合性说明 $\operatorname{Tor}_1^R(-,F)$ 与过滤直极限交换，限制标量也如此。因此 (a) 对所有 $E$ 成立。

---
