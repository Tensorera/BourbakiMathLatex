## 题面

设 X 为拓扑空间，$\mathcal{F}$ 为 X 上的一个阿贝尔群层。

**a)** 设 $s \in \mathcal{F}(X)$ 。证明存在最小的闭子集 $F \subset X$ 使得 $s \mid (X - F) = 0$ 。它记作 supp(s)，称为 s 的支集。

**b)** 设 G 为 X 上的一个阿贝尔群层，$u: F \to G$ 为阿贝尔群层的态射。证明对每个截面 $s \in \mathcal{F}(X)$ ，有 supp( $u_{\mathrm{X}}(s)$ ) ⊂ supp(s)。

**c)** 反之，设 $v\colon\mathcal{F}(\mathrm{X})\to\mathcal{G}(\mathrm{X})$ 为阿贝尔群的态射，使得 $\operatorname{supp}(v(s))\subset\operatorname{supp}(s)$ （对所有 $s\in\mathcal{F}(\mathrm{X})$ ）。若层 F 是细的，证明存在唯一的层的态射 $u\colon\mathcal{F}\to\mathcal{G}$ 使得 $v=u_{X}$ 。

## 解答

**a)** 在芽的意义下有
$$
\operatorname{supp}(s)=\{x:s_x\ne0\}.
$$
因 $s_x=0$ 等价于在某邻域上为零，右边闭，并且是满足要求的最小闭集。

**b)** $u$ 与限制交换，故零芽经 $u$ 仍为零芽，得到包含关系。

**c)** 对 $F$ 在 $x$ 的任一芽，以邻域 $U$ 上的截面 $s$ 表示。细性给一个自同态，在 $x$ 附近为恒等、在 $X\setminus U$ 附近为零；用它乘 $s$ 并粘合零截面，得到同芽的全局截面 $\widetilde s$。定义 $u_x(s_x)=v(\widetilde s)_x$。若两种选择同芽，其差在 $x$ 附近为零；支集条件使 $v$ 的差亦如此，所以定义良好且加性。对任何局部截面，在每一点附近都可用一次这样的全局延拓，所定义的输出芽在那里由 $v(\widetilde s)$ 表示。因此它们粘合为局部截面，构成层态射。全局时用 $s$ 自身作延拓，即 $u_X=v$。每个芽都可如此全局表示，故唯一。

---
