## 题面

**第 8 题**

设 A 为环，并设 $u: \mathrm{A}^p \to \mathrm{A}^q$ 为一个 A-线性映射。我们称 $u$ 的秩——并用 $\text{rg}(u)$ 表示——为最大的整数 $r$ ，它使 $\wedge^r u \neq 0$ 。用 $\mathfrak{d}(u)$ 表示由 $\text{rg}(u)$ 阶子式（属于 $u$ 的矩阵）所生成的 A 的理想。

**a)** 证明为使 $\mathfrak{d}(u)$ 等于 A，必要且充分的是 $u$ 的余核是秩为 $q - \mathrm{rg}(u)$ 的投射模（化为 $\mathrm{A}$ 是局部的情形，并在一个适当的基中写出 $u$ 的矩阵）。

**b)** 设 $v: \mathbf{A}^q \to \mathrm{A}^s$ 为一个 A-线性映射；我们假设有 $\mathfrak{d}(u) = \mathfrak{d}(v) = \mathbf{A}$ 为使 $\operatorname{Ker} v = \operatorname{Im} u$ ，必要且充分的是有 $\operatorname{rg}(u) + \operatorname{rg}(v) = q$ （同样的方法）。

**c)** 若 $\operatorname{rg}(u) = q$ ，证明 $\mathfrak{d}(u)$ 零化 $u$ 的余核（通过化为 $p = q$ 的情形）。

## 解答

**a)** 若秩阶子式理想为单位，任一局部化可选一个可逆的 $r$ 阶子式。行列初等操作把矩阵写成 $I_r$ 与剩余块的直和。剩余块每项都是某个 $r+1$ 阶子式（正规形后），故为零。余核于是恒秩 $q-r$ 局部自由，且有限表示，故投射。反向若余核有该秩且投射，局部短正合分裂，像自由秩 $r$，再分裂到定义域，得到相同矩阵正规形，所以子式理想在每个极大点为单位。

**b)** 充分性还要求 $vu=0$。否则在域上取 $u$ 为第一坐标的包含、$v$ 为第一坐标投影，两秩之和为二但像不在核。若有 $vu=0$，在局部用 a) 同时知道 $\operatorname{Im}u$ 和 $\ker v$ 都是目标的直因子，且前者在后者内。投到前者的分裂映射限制到后者，说明两者的商仍自由，秩为 $q-\operatorname{rk}v-\operatorname{rk}u$。故商为零恰当秩之和为 $q$。逐局部化即可。

**c)** 任选 $q$ 列组成方阵 $T$。伴随矩阵恒等式 $T\operatorname{adj}T=(\det T)I_q$ 表明这一子式使 $A^q$ 落入 $\operatorname{Im}u$，所以生成的理想杀掉整个余核。

---
