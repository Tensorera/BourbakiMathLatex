## 题面

**第 14 题**

设基域 $k$ 的特征为零。

除非另有明确说明，李代数均假定为有限维的。

\*令 $\mathfrak{a}$ 为半单李代数，令 $Z(\mathfrak{a})$ 为 $U(\mathfrak{a})$ 的中心。证明 $U(\mathfrak{a})$ 是自由的 $Z(\mathfrak{a})$-模。（注意 $grU(\mathfrak{a})$ 同构于 $S(\mathfrak{a})$ 和 $S(\mathfrak{a}^*)$，并使用第3节的注2。）*

## 解答

赋予中心和包络代数 PBW 滤过。由对称化与伴随作用相容，$\operatorname{gr}Z(\mathfrak a)=S(\mathfrak a)^{\mathfrak a}$。Killing 型将它与不变多项式识别，故由正文的 Kostant 分离定理，$\operatorname{gr}U=S(\mathfrak a)$ 在该不变子代数上有齐次自由基。选各基元在 $U$ 的提升。消去任意元的最高滤过项再降阶，证明提升张成；若有有限线性关系，取其最高总次数，分次自由性排除首项关系。故提升为中心上的自由基。

---
