## 题面

除另有说明外，在本节的各习题中，E 表示一个复希尔伯特空间。

设 $\mathrm{A} \subset \mathcal{L}(\mathrm{E})$ 是 $\mathcal{L}(\mathrm{E})$ 的含单位元的自伴子代数。我们用 $\mathrm{A}''$ 表示 A 的双交换子。我们用 $\mathcal{L}(\mathrm{E})_s$ 表示赋有逐点收敛拓扑的空间 $\mathcal{L}(\mathrm{E})$ 。

**a)** 空间 $A''$ 是 $\mathcal{L}(\mathrm{E})$ 的含单位元的自伴子代数，并且它在 $\mathcal{L}(\mathrm{E})_s$ 中是闭的。

**b)** 设 $v \in A''$ 且 $x \in E$。向量 $v(x)$ 属于诸 $u(x)$ （$u \in A$）所成之集在 E 中的闭包。（设 F 是该闭包；注意 E 的以 F 为像的正交投影算子属于 $A'$。）

**c)** 代数 $A''$ 与 A 在 $\mathcal{L}(\mathrm{E})_s$ 中的闭包重合。（对 E 的元素的每个有限族 $(x_i)_{i \in \mathrm{I}}$ ，把上一问题应用于空间 $\mathrm{E}^{\mathrm{I}}$ 、像 $\widetilde{\mathrm{A}}$ （即 A 在含单位元对合态射 $f: \mathcal{L}(\mathrm{E}) \to \mathcal{L}(\mathrm{E}^{\mathrm{I}})$ （其中 $f(u)(y_i) = (u(y_i))_{i \in \mathrm{I}}$ ）下的像），以及元素 $(x_i)$ （它属于 $\mathrm{E}^{\mathrm{I}}$ ）。）

$A''$ 与 A 在 $\mathcal{L}(\mathrm{E})_s$ 中闭包的相等就是冯·诺伊曼双交换子定理。

## 解答

a) 交换子的运算封闭性给出含幺代数。因 $A$ 自伴，$A'$ 和 $A''$ 均自伴。固定 $b\in A'$，左、右乘 $b$ 在强拓扑连续，故与它交换的算子集强闭，取交得 $A''$ 强闭。

b) $F=\overline{Ax}$ 在 $A$ 及其伴随下不变，所以 $P_F\in A'$。因 $x\in F$，$v x=vP_Fx=P_Fvx\in F$。

c) 对有限族 $x_1,\ldots,x_n$，$A$ 在 $E^n$ 上的对角表示的交换子正是各块属于 $A'$ 的矩阵。因此 $\operatorname{diag}(v,\ldots,v)$ 在其双交换子中。由 b) 可选同一个 $u\in A$，使 $ux_i$ 对所有 $i$ 同时逼近 $vx_i$；这正是强拓扑的邻域。故 $A''\subset\overline A^{\,s}$，反向由 a)。

---
