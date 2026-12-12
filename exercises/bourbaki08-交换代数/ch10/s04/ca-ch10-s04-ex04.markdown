## 题面

**第 4 题**

设 A 为维数 $\leqslant 2$ 的 Noether 环。证明：为使 A 正则，必须且只需每个有限生成 A-模的对偶都是投射的（即设 $\mathfrak{p}$ 取遍 $\Lambda$ 的素理想；若第二个条件满足，先证明 $\mathrm{A}_{\mathfrak{p}}$ 在 $\operatorname{prof}(A_{\mathfrak{p}}) \leqslant 1$ 时是正则的，再证明 $\mathrm{dp}_{\mathrm{A}_{\mathfrak{p}}}(\kappa(\mathfrak{p})) = 2$ 在 $\operatorname{prof}(A_{\mathfrak{p}}) = 2$ 时成立）。

## 解答

给任一有限生成模一个开始为 $F_1\xrightarrow u F_0\to M\to0$ 的有限自由表示。其第二 syzygy $\ker u$ 自然等于 $\operatorname{coker}(u^*)$ 的对偶。若所有有限模的对偶都投射，则所有有限模的投射维数至多二。逐素点局部化（局部有限表示可清分母来自原环），特别对剩余域应用，得到局部正则性。反过来，维数至多二的 Noether 正则环上所有有限模投射维数至多二。由有限自由表示取对偶，$M^*$ 是某个有限模的第二 syzygy，故投射。这里用的是有限表示模的投射性可在各极大点检验。

---
