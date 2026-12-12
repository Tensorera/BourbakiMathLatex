## 题面

**第 14 题**

设基域 $k$ 的特征为零。

除非另有明确说明，李代数均假定为有限维的。

假设 $\mathfrak{g}$ 是半单的。令 $\mathfrak{p}$ 为 $\mathfrak{g}$ 的抛物子代数，并令 $f_{1}$、$f_{2}$ 为从 $\mathfrak{g}$ 到某个有限维李代数的两个同态。证明 $f_{1}|\mathfrak{p} = f_{2}|\mathfrak{p}$ 蕴含 $f_{1} = f_{2}$。（化归到 $\mathfrak{g}$ 分裂的情形，再化归到 $\mathfrak{g} = \mathfrak{sl}(2,k)$ 的情形，并使用第1节的引理1。）

## 解答

扩到代数闭包，选 $\mathfrak p$ 中的 Borel 及其分裂 Cartan，取每个简单根的三元组 $(x_\alpha,h_\alpha,y_\alpha)$，其中 $x_\alpha,h_\alpha$ 在该 Borel 中。两个同态在这些 $x_\alpha,h_\alpha$ 上的像相同。若这两个像为零，则两种 $y_\alpha$ 的像也为零，因为它们满足与 $h_\alpha$ 的权 $-2$ 关系。否则它们给定目标中的两个三元组，具有相同的前两分量，由本节引理 1 知第三分量唯一。于是两同态在正、负简单根生成元上都相同，而它们生成 $\mathfrak g$。从扩域下降即得结论。

---
