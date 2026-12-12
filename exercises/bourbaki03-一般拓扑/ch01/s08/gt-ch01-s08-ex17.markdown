## 题面

证明拓扑 $\mathcal{C}_0(\mathbf{X})$、$\mathcal{C}_+(\mathbf{X})$ 和 $\mathcal{C}_{-}(\mathbf{X})$（§ 2，习题 5）在线性序集 $\mathbf{X}$ 上都是正则的。

## 解答

三种拓扑都比全序的序拓扑细，而序拓扑 Hausdorff：有中间点时以两条不交开射线分离；若 $x<y$ 无中间点，则 $(-\infty,y)$ 与 $(x,\infty)$ 不交。

对 $\mathcal C_0$，在 $x\in(a,b)$ 处分别缩小左右约束。若有 $a<u<x$，用闭射线 $[u,\infty)$ 作左约束；若没有这样的 $u$，用既开又闭的 $(a,\infty)=[x,\infty)$。右端对偶；无界一端不需约束。两闭射线的交是包含于原区间的闭邻域。故序拓扑正则。

对 $\mathcal C_+$，基本区间 $[a,b)$ 的补为 $(-\infty,a)\cup[b,\infty)$，两项均开，射线的情况也一样。因此有开闭基。反转序给 $\mathcal C_-$，两者都是正则的。

---
