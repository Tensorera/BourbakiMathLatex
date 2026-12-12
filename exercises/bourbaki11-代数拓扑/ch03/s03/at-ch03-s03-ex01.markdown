## 题面

设 X 是拓扑空间，令 $\sigma: \mathrm{X} \times \mathbf{I} \to \mathrm{X}$ 为一个起点和终点都等于 X 的恒等映射的同伦。令 $x \in \mathrm{X}$，令 $\delta \in \pi_1(\mathrm{X}, x)$ 为圈 $t \mapsto \sigma(x, t)$ 在 $x$ 处的同伦类。证明 $\delta$ 属于群 $\pi_1(\mathrm{X}, x)$ 的中心。

## 解答

任取以 $x$ 为基点的圈 $\ell$。映射 $(s,t)\mapsto\sigma(\ell(s),t)$ 定义在方块上。沿方块的边界，从 $(0,0)$ 顺次经过底、右、顶、左边，所得圈是 $\ell\,\delta\,\overline\ell\,\overline\delta$ 的一个代表，其中把 $\delta$ 取为题述轨迹。方块自身收缩到角点，所以该边界圈在 $x$ 严格零同伦。故 $[\ell]$ 与 $\delta$ 交换；$\ell$ 任意即得中心结论。

---
