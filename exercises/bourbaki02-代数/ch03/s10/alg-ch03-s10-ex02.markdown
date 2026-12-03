## 题面

设 K 是一个特征 $\neq2$ 的交换域，A 和 B 为两个 K-代数，且 $\alpha$ 为从 A 到 B 中的一个 K-线性映射；A 到 B 中的一个 $\alpha$ -导子是指从 A 到 B 中的一个 K-线性映射 d，它满足关系式

$$
d (x y) = (d x) \alpha (y) + \alpha (x) (d y) \quad \text { for } \quad x, y \quad \text { in } \quad A,
$$

换言之，即定义 1 意义下的一个导子，其中 $\mathbf{A} = \mathbf{A}' = \mathbf{A}''$ , $\mathbf{B} = \mathbf{B}' = \mathbf{B}''$ , $d = d' = d''$ , $\mu$ 是 $\mathbf{A}$ 中的乘法， $\lambda_1$ 是映射 $(z,x) \mapsto z\alpha(x)$ （从 $\mathbf{B} \times \mathbf{A}$ 到 $\mathbf{B}$ 中），而 $\lambda_2$ 是映射 $(x,z) \mapsto \alpha(x)z$ （从 $\mathbf{A} \times \mathbf{B}$ 到 $\mathbf{B}$ 中）。

证明：若 B 是交换域、K 的一个扩域，且 $d \neq 0$ ，则存在 B 中的 $b \neq 0$ ，使得

$$
\alpha (x y) = \alpha (x) \alpha (y) + b (d x) (d y) \quad \text { for } \quad x, y \quad \text { in } \quad A.
$$

若 $b = c^2$ ，其中 $c \in \mathbf{B}$ , $c \neq 0$ ，则存在两个同态 $f, g$ （从 $\mathbf{A}$ 到 $\mathbf{B}$ 中），使得 $\alpha(x) = (f(x) + g(x)) / 2$ , $dx = (f(x) - g(x)) / 2c$ 。否则，存在一个二次代数（§ 2，第 3 号） $\mathbf{B}'$ （在 $\mathbf{B}$ 上），一个 $\mu \in \mathbf{B}'$ ，使得 $\mu^2 = c$ ，以及一个同态 $f$ （从 $\mathbf{A}$ 到 $\mathbf{B}'$ 中），使得 $\alpha(x) = (f(x) + \overline{f(x)}) / 2$ , $dx = (f(x) - \overline{f(x)}) / 2$ 。

## 解答

先在 $A$ 为结合代数的条件下证明正确的公式。令
$\Delta(x,y)=\alpha(xy)-\alpha(x)\alpha(y)$。比较 $d((xy)z)$ 与 $d(x(yz))$ 的展开，得
$$
\Delta(x,y)d(z)=d(x)\Delta(y,z).
$$
选 $z_0$ 使 $d(z_0)\ne0$，则 $\Delta(x,y)=d(x)\Delta(y,z_0)/d(z_0)$。再把上一式取 $z=z_0$，将刚得的公式用于 $\Delta(y,z_0)$，得到
$$
\Delta(x,y)=b\,d(x)d(y),\qquad
b=\Delta(z_0,z_0)/d(z_0)^2.
$$
这里不能断定 $b\ne0$。例如 $A=B=K(t)$、$\alpha=\mathrm{id}$、$d=d/dt$，则 $d\ne0$ 而 $\Delta=0$，所以只能取 $b=0$。结合性也是这一推导所需的条件。若一般代数允许非结合，取有单位基 $1,u,v$、$u^2=uv=vu=0,v^2=1$ 的交换非结合代数，令 $\alpha$ 取 $1$ 的系数，$d$ 取 $u$ 的系数。对基向量逐对验证，$d$ 满足题给规则，而 $\Delta(v,v)=1$、$d(v)=0$，故公式本身失效。

若 $b=c^2\ne0$，令 $f=\alpha+cd,\ g=\alpha-cd$，用两个乘法公式展开可见 $f,g$ 都保持乘法，且可由和差恢复题给的 $\alpha,d$。若 $b$ 非平方，则取 $B'=B[\mu]/(\mu^2-b)$，共轭取 $\mu\mapsto-\mu$，令 $f=\alpha+\mu d$。同样的展开给出乘法性，而
$$
\alpha(x)=\frac{f(x)+\overline{f(x)}}2,\qquad
d(x)=\frac{f(x)-\overline{f(x)}}{2\mu}.
$$
因而题面此处的 $\mu^2=c$ 和最后一个分母都需相应修正。若 $b=0$，公式表明 $\alpha$ 保持乘法，此时 $d$ 是普通的 $\alpha$-导子。

---
