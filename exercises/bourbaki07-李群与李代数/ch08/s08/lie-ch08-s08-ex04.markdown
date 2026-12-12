## 题面

**第 4 题**

设基域 $k$ 的特征为零。

除非另有明确说明，李代数均假定为有限维的。

证明在命题2的推论2和定理1 (ii) 中，可以只考虑权为根权的表示 $\rho$（注意，当 $k[\mathrm{P}]^{\mathrm{W}}$ 被 $k[\mathrm{Q}]^{\mathrm{W}}$ 替代时，命题1仍然成立，其中 $\mathrm{Q}$ 是根权群）。

## 解答

把角色格改为 $Q$ 后，仍有 $\mathrm{ch}(R_Q(\mathfrak g))=\mathbf Z[Q]^W$（§7 习题 10）。群代数 $k[Q]$ 在单位元处的增广滤过的伴随分次是 $S(k\otimes Q)=S(\mathfrak h^*)$，因为根格张成 $\mathfrak h^*$。$e^\alpha\mapsto\exp(\alpha)$ 与此识别相容：$e^\alpha-1$ 的首项为 $\alpha$。在每个次数取 $W$ 平均，故任一齐次 $W$-不变量都可从 $k[Q]^W$ 的对应滤过次数中提升。用根格权角色写出提升，取指数展开的相应次数得到这些角色的迹幂线性组合。最后用 Chevalley 限制的同构把结论提到 $\mathfrak g$。

---
