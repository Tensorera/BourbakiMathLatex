## 题面

**第 11 题**

设基域 $k$ 的特征为零。

除非另有明确说明，李代数均假定为有限维的。

设 $\mathrm{R}$ 是秩为 $l$ 的根系，$\varPhi_{\mathrm{R}}$ 是相应的典则双线性型（第 VI 章，§1，第 12 节）。矩阵 $\varPhi = (\varPhi_{\mathrm{R}}(\alpha, \beta))_{\alpha, \beta \in \mathrm{R}}$ 的秩为 $l$，且 $\varPhi^2 = \varPhi$。推出公式 $\sum_{\alpha \in \mathrm{R}} \varPhi_{\mathrm{R}}(\alpha, \alpha) = \operatorname{Tr} \varPhi = l$。

## 解答

令 $V$ 为根张成的空间，$A:V\to\mathbf R^R$ 令 $x\mapsto(\Phi_R(\alpha,x))_\alpha$，令 $B:\mathbf R^R\to V$ 将坐标基元送到相应的根。典则型的重构恒等式（第 VI 章 §1 公式 (16)）为 $BA=1_V$：与任意 $y$ 配对，右边的内积等于 $\sum_\alpha\Phi_R(\alpha,x)\Phi_R(\alpha,y)$。所以所给矩阵 $\Phi=AB$ 满足 $\Phi^2=ABAB=AB$，秩为 $\dim V=l$。幂等矩阵的特征值为 $0,1$，迹等于其秩，迹的逐对角表达就是所求和式。

---
