## 题面

不利用定理 1 证明：映射 $z \to z / \overline{z}$ 是拓扑群 $\mathbf{C}^*$ 到拓扑群 $\mathbf{U}$ 上的一个严格态射。由此推出：映射 $t \to (\mathrm{i} + it) / (\mathrm{i} - it) \left[ (\mathrm{i} + it) / (\mathrm{i} - it) = -\mathrm{i} \right.$ （若 $t = \infty$ ）是拓扑群 $\tilde{\mathbf{R}}$ （第 6 号）到拓扑群 $\mathbf{U}$ 上的一个同构，从而给出定理 1 的另一个证明。

## 解答

以极坐标分解 $\mathbf C^*\simeq \mathbf R_{>0}\times\mathbf U$，$(r,w)$ 处的 $z/\bar z$ 等于 $w^2$。平方映射在圆周上满而开，因为每一点附近的小开弧由倍角同胚到开弧。配合乘积投影开，原映射是连续开满同态，因而是严格态射。其核是 $\mathbf R^*$。

在商 $\mathbf C^*/\mathbf R^*$ 中选实射影直线的斜率坐标：有限 $t$ 用 $1+it$ 代表，无穷点用 $i$。该商等同于 $\widetilde{\mathbf R}$，有限处的乘法斜率由
\[
(1+is)(1+it)=(1-st)+i(s+t)
\]
给出，分母为零或某个斜率无穷时按齐次坐标解释。严格态射诱导商的同构，公式恰为 $t\mapsto(1+it)/(1-it)$，在无穷点处为 $-1$。它也直接给出紧的一点紧化到 Hausdorff 圆周的连续双射，故与题中拓扑群结构相容。题面将实常数 $1$ 写得近似字母 $i$ 的地方，按此公式理解。

---
