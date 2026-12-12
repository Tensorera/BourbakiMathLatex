## 题面

¶ 设 G 是一个拟拓扑群（习题 5）。

a) 把命题 8 推广到 G （先证明 $x\overline{\mathbf{K}}x^{-1} \subset \overline{\mathbf{K}}$ 对 $x \in \mathbf{H}$ 成立）。给出一个半拓扑群的例子，它不是拟拓扑的且命题 8 对它不成立[参看 § 1，习题 2 b)]。

b) 设 H、K 是 G 的两个子群，使得 H⊃K 且 K 包含 H 的换位子群。试证 $\overline{K}$ 包含 $\overline{H}$ 的换位子群（类似的方法）。

c) 由 b) 推断：若 G 的每个由单点组成的子集都是闭的，则 G 中每个可解（相应地，交换）子群的闭包是可解的（相应地，交换的）（就所考虑子群的导出列的长度进行论证）。

## 解答

**a)** 若 $x\in H$，固定 $x$ 的共轭为同胚且保持 $K$，所以保持 $\overline K$。固定 $y\in\overline K$ 后，$x\mapsto xyx^{-1}$ 连续，其在稠密的 $H$ 上的值都在闭集 $\overline K$，故在 $G$ 上也如此。再对 $x^{-1}$ 使用同一论证得等号。因此 $\overline K$ 正规。

反例取余有限拓扑的 $G=S_3\times\mathbb Z$、$H=\langle(12)\rangle\times\mathbb Z$、$K=\langle(12)\rangle\times\{0\}$。$H$ 无限而稠密，$K$ 中心于 $H$，但 $K$ 有限闭且不正规于 $G$。元素 $((12),0)$ 的共轭轨道进入一个有限离散集且不恒定；$G$ 连通，故轨道映射不连续。

**b)** 拟拓扑群的换位子映射分别对两变量连续。先固定 $x\in H$，由 $[x,y]\in K$ 对 $y\in H$ 成立，扩张到 $y\in\overline H$ 时有 $[x,y]\in\overline K$。再固定这样的 $y$，把 $x$ 从 $H$ 扩张到其闭包。因此 $\overline H$ 的每个换位子都在子群 $\overline K$ 中，所生成的换位子群也在其中。

**c)** 对导出列迭代 b)，得到 $(\overline H)^{(i)}\subset \overline{H^{(i)}}$。若 $H$ 可解，右边最终为闭的 $\{e\}$。若 $H$ 交换，第一步就给出 $[\overline H,\overline H]=\{e\}$。

---
