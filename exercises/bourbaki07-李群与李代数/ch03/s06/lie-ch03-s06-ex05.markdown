## 题面

**第 5 题**

在 § 1 练习 9 的记号下, 证明 $\mathbf{H}'$ 是 H 的积分子群. 推出在单连通群 $\mathbf{SU}(2,\mathbf{C})\times \mathbf{SU}(2,\mathbf{C})$ (§ 3, 练习 7 (c)) 中存在不是闭的单参数子群.

## 解答

§1 第 9 题的 $H'$ 为 $\ell(\mathbb R)$，其中 $\ell(t)=(t,\sqrt2t)\bmod\mathbb Z^2$。此一参数同态单射：若两坐标均为整数，参数本身为整数，且其 $\sqrt2$ 倍为整数只可能参数为零。赋像以由 $\mathbb R$ 传递的李群结构，则包含是解析浸入，李代数为 $\mathbb R(1,\sqrt2)$，且整群由这条直线的指数邻域生成，因而是相应积分子群。它在 $H$ 稠密但不闭。

把每个圆用 $z\mapsto\operatorname{diag}(z,\bar z)$ 嵌入 $\mathrm{SU}(2)$，得到 $\mathrm{SU}(2)\times\mathrm{SU}(2)$ 中的闭二维环面。在此环面内的上述一参数子群在整个大群中同样不闭，因为其闭包包含整个环面。而两个 $\mathrm{SU}(2)$ 均单连通，故得到所求例子。

---
