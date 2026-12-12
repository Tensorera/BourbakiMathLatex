## 题面

a) 设 $\Phi$ 是集 $X$ 上一些拓扑所成的集。试证：一点 $x \in X$ 关于 $\Phi$ 中诸拓扑的交的邻域滤子，粗于 $x$ 关于属于 $\Phi$ 的诸拓扑的邻域滤子的交。

b) 用 $\mathfrak{G}_1$ 记拓扑 $\mathfrak{G}_0(\mathbf{Q}^2)$（§ 2，习题 7），其中集 $\mathbf{Q}^2$ 按字典序是一个全序集（《集合论》，

第三章，§ 2，第 6 目）。用 $\mathcal{G}_2$ 记 $\mathbf{Q}^2$ 上把 $\mathcal{G}_1$ 借对称映射 $(\xi, \eta) \to (\eta, \xi)$ 搬运过来所得到的拓扑。试证：若 $\mathcal{G}$ 是拓扑 $\mathcal{G}_1, \mathcal{G}_2$ 的交，则 $\mathbf{Q}^2$ 的一点关于 $\mathcal{G}$ 的邻域滤子严格地粗于该点关于 $\mathcal{G}_1$ 与 $\mathcal{G}_2$ 的邻域滤子的交。

## 解答

**(a)** 在交拓扑中含 $x$ 的开集，在各拓扑中都开，故它的任意超集都是各拓扑的邻域。

**(b)** 字典序拓扑 $\mathcal G_1$ 以同一第一坐标的竖直开区间为局部基，$\mathcal G_2$ 以同一第二坐标的水平开区间为局部基。在点 $(u,v)$ 处，十字集
$$
C=(\{u\}\times\mathbb Q)\cup(\mathbb Q\times\{v\})
$$
是两个拓扑的邻域。但若交拓扑的开集 $W$ 含 $(u,v)$ 且包含在 $C$ 中，由竖直开性可取 $(u,v')\in W$ 且 $v'\ne v$，再由水平开性取 $(u',v')\in W$ 且 $u'\ne u$，违背 $W\subset C$。故 $C$ 不是交拓扑的邻域。

---
