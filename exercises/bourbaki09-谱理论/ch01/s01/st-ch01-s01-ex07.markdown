## 题面

设 A 为交换域 K 上的交换代数，$x \in A$ ，$\alpha \in K$ 。这样的 $\chi \in \mathsf{X}(\mathsf{A})$ 所成的集合：$(\mathcal{G}x)(\chi) = \alpha$ ，它在 Jacobson 拓扑下是闭的。（先归结为 A 有单位元的情形，再归结为 $\alpha = 0$ 的情形。）

## 解答

在含幺情形，所求集是包含理想 $(x-\alpha1)$ 的特征的闭包络（Jacobson 拓扑中的闭集）。一般情形，对每个 $u\in A$ 取 $ux-\alpha u\in A$。对任意非零特征 $\chi$，这些元素全被消去，当且仅当 $\chi(x)=\alpha$，因为至少有一项 $\chi(u)\ne0$。所以所求集是这些元素生成的理想的闭包络。

---
