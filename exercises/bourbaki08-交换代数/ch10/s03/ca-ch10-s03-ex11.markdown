## 题面

**第 11 题**

设 A 为局部环。

**a)** 设 n 为一个整数 $\geqslant 1$ ，$u : A^{n-1} \to A^n$ 为一个 A-线性映射，$\mathfrak{d}(u)$ 为由 u 的 n-1 阶子式所生成的理想（习题 8）。若 $\operatorname{prof}_{\mathrm{A}}(\mathfrak{d}(u); A) \geqslant 2$ ，证明 $\mathfrak{d}(u)$ 容许分解

$$
0 \rightarrow \mathrm{A} ^ {n - 1} \xrightarrow {u} \mathrm{A} ^ {n} \xrightarrow {v} \mathfrak {d} (u) \rightarrow 0,
$$

其中 $v$ 由同态 $\wedge^{n-1}(^t u): A^n \to A$ 诱导（应用习题 9）。

**b)** 反之，设 J 为 A 的一个投射维数为 1 的理想。证明存在 A 的一个可消去元素 a、一个整数 n 以及一个 A-线性映射 $u: A^{n-1} \to A^n$ ，使得 $\mathrm{J} = a\mathfrak{d}(u)$ ；有 $\operatorname{prof}_{\mathrm{A}}(\mathrm{J}; \mathrm{A}) = 2$ （“Hilbert-Burch 定理”：由习题 9 推出 J 的一个极小分解形如 $0 \to A^{n-1} \xrightarrow{u} \mathrm{A}^n \to J$ ，其中 $\operatorname{prof}_{\mathrm{A}}(\mathfrak{d}(u); \mathrm{A}) \geqslant 2$ ，然后应用 a) 以及 § 1 的习题 1，并注意 $\mathfrak{d}(u)$ 含有 A 的一个可消去元素）。

## 解答

**a)** 令 $v$ 的坐标为 $u$ 删去各行的带符号极大子式。Laplace 展开给 $vu=0$，且 $\operatorname{Im}v=I=\mathfrak d(u)$。深度假设使最大指定子式不全为零，因此两矩阵秩为 $n-1,1$。复形 $A^{n-1}\to A^n\to A$ 的两个秩阶子式理想均为 $I$，满足习题 9 的判据，故在正次数正合，即所求分解。$n=1$ 时是零阶子式为一的平凡分解。

**b)** 反向需有 Noether 或有限表示等假设。仅为局部环时，取赋值域的子环 $V=\bigcup_j k[[t^{1/j!}]]$，其非主极大理想 $J$ 是递增的主理想可数并。这给 $J$ 长一的自由望远镜分解。$J$ 不投射，因为在局部环投射模自由，而一个非零理想的分式域秩为一，若自由即为主理想。故 $\operatorname{pd} J=1$，但它不可能由有限个子式生成。

在 Noether 局部假设下，取 $J$ 的极小自由分解。$J$ 在相伴素点的局部化为秩零或秩一自由模（应用 Auslander–Buchsbaum，且 $J$ 是环的理想），其中至少一处秩一，因此由交替秩公式秩差为一，分解形如 $0\to A^{n-1}\xrightarrow u A^n\to J\to0$。加上 $J\hookrightarrow A$，习题 9 给 $\operatorname{prof}(I;A)\ge2$。由 a) 有 $\operatorname{coker}u\simeq I$，而 $J$ 的嵌入成为 $I\to A$。§1 习题 1 说明这是乘某个 $a$。既然对 $I$ 单射且 $0:_A I=0$，则 $0:_A a=0$，所以 $J=aI$。

等于二的是 $\operatorname{prof}(I;A)$：a) 给 $A/I$ 投射维数至多二，而 grade 已至少二。若 $a$ 为单位则 $J=I$；若 $a$ 为非单位，$J\subset (a)$ 使 $\operatorname{prof}(J;A)\le1$，且 $I$ 含非零因子故等于一。例如 $k[[x,y]]$ 中 $J=x(x,y)$ 的投射维数一、深度为一，反驳题末字面等式。

---
