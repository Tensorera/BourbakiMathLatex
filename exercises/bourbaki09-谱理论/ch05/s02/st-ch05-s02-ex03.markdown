## 题面

在本节习题中，除非另有说明，G 表示赋有左哈尔测度的局部紧拓扑群，该测度记为 $\mu$。

令 G = R，令 H 为赋予离散拓扑并配备计数测度的群 R；该测度是哈尔测度。

**a)** 对每个 $t \in G$ 及每个 $f \in L^{2}(H)$，映射 $\varrho(t)f: x \mapsto f(x + t)$ 属于 $L^{2}(H)$；映射 $\varrho(t)$ 是 $L^{2}(H)$ 上的酉映射。b) 对所有 $f,g \in L^{2}(H)$，由 $t \mapsto \langle f | \varrho(t)g \rangle$ 定义的从 G 到 C 的映射是可测的。

**b)** 令 $f$ 和 $g$ 属于 $\mathrm{L}^2(\mathrm{H})$。若存在 $t \in \mathbf{R}$ 使得 $\langle f | \varrho(t)g \rangle$ 非零，则映射 $t \mapsto \langle f | \varrho(t)g \rangle$ 从 $\mathbf{G}$ 到 $\mathbf{C}$ 不连续。（特别地，E 可数生成这一假设不能从 INT, VIII, 第 171 页第 4 节第 7 号推论 2 中省略。）

$d)$ 存在 $f \in \mathrm{L}^2(\mathrm{H})$，使得 $\mathrm{L}^2(\mathrm{H})$ 中由元素 $\varrho(t)f$（其中 $t \in \mathbf{R}$）生成的子空间在 $\mathrm{L}^2(\mathrm{H})$ 中稠密。

## 解答

**(a)** 对计数测度而言，$x\mapsto x+t$ 置换指标，所以保持平方和，且逆平移为 $-t$。故 $\varrho(t)$ 酉。

**(b)** 任一可平方和族的非零支撑可数，因为对每个正整数 $m$，模长至少为 $1/m$ 的项只有有限个。若 $f,g$ 的支撑分别为 $A,B$，则 $\langle f,\varrho(t)g\rangle=0$，除非 $t\in B-A$。该差集可数，因而系数函数在其外为零，在其上可任取复值，仍然是 Borel 可测。

**(c)** 若某个 $t_0$ 处系数非零，任一 $t_0$ 的开邻域都含有 $B-A$ 外的点，故系数在 $t_0$ 不连续。特别地，这个弱可测酉作用不是连续表示。

**(d)** 取 $f$ 为零点的单位坐标向量。其平移遍历所有单位坐标向量，有限线性组合在计数测度的 $L^2$ 中稠密。因而即使有循环向量，也不能从本例的弱可测性推出连续性。

---
