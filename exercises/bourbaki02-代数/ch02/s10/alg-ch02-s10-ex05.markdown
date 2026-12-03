## 题面

¶ 设 A 是一个环，L、M、N 为任意三个指标集， $U = (a_{\lambda \mu})$ 是 $\mathbf{A}^{\mathbf{L} \times \mathbf{M}}$ 中的一个矩阵， $V = (b_{\mu \nu})$ 是 $\mathbf{A}^{\mathbf{M} \times \mathbf{N}}$ 中的一个矩阵；若对每个有序对 $(\lambda, \nu) \in \mathbf{L} \times \mathbf{N}$ ，族 $(a_{\lambda \mu} b_{\mu \nu})$ （ $\mu \in \mathbf{M}$ ）有有限支撑，则元素 $c_{\lambda \nu} = \sum_{\mu} a_{\lambda \mu} b_{\mu \nu}$ 有定义，这时也称矩阵 $(c_{\lambda \nu})$ 是乘积 $UV$ —— $U$ 乘以 $V$ 的乘积。当乘积 $UV'$ 和 $UV''$ 都有定义时， $U(V' + V'')$

和 $UV' + UV'' = U(V' + V'')$ ；逆命题是否成立？给出三个无限矩阵 U、V、W 的例子，使得乘积 UV、VW、 $U(VW)$ 和 $(UV)W$ 都有定义，但 $U(VW) \neq (UV)W$ （取 U 为所有元素都等于 1 的单行矩阵，W 为其转置，V 为所有元素都是 0、1 或 -1 且每行每列只有有限个元素 $\neq 0$ 的矩阵。用归纳法确定 V 的元素，使得 UV = 0 而 VW 只有一个元素 $\neq 0$ 。）

## 解答

若 $UV'$、$UV''$ 有定义，对每对外指标，相应两族项的支撑并是有限的，故 $U(V'+V'')$ 有定义，分配律可在这个有限并上直接求和。

逆向的定义性不成立。例如令 $U$ 为全 $1$ 的无限行，$V'$ 为全 $1$ 的无限列，$V''=-V'$，在 $\mathbb Z$ 上有 $U(V'+V'')=0$，而两个分项的乘积均无定义。

仍在 $\mathbb Z$ 上，以非负整数为中间指标。取 $U=(1,1,\ldots)$，$W={}^tU$。定义 $V_{ij}=\delta_{ij}-\delta_{i,j+1}$。每列有一个 $1$ 和一个 $-1$，故 $UV=0$。第零行的行和是 $1$，其余行的行和为零，故 $VW=(1,0,\ldots)^t$。现在四个乘积均有定义，但 $U(VW)=1$，$(UV)W=0$。

---
