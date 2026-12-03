## 题面

（指数型序列的代数）给定两个整数 $p, q \in \mathbf{N}$ ，我们用 $((p, q))$ 表示二项式系数 $\frac{(p + q)!}{p!q!}$ 。设 $k$ 为一个交换环， $B$ 为一个结合的交换含幺 $k$ -代数。所谓 $B$ 中元素的指数型序列，我们指的是这样的序列 $a = (a_p)_{p \in \mathbf{N}}$ ：$a_0 = 1_B$ 且 $a_p a_q = ((p, q)) a_{p + q}$ 对任意 $p, q \in \mathbf{N}$ 成立。 $B$ 的所有指数型序列的集合记作 $\mathcal{E}(B)$ 。 $a)$ 验证在 $\mathcal{E}(B)$ 上存在唯一的 $k$ -代数结构，使得对任意序列

$$
\begin{array}{c} (a + b) _ {p} = \sum_ {r + s = p} a _ {r} b _ {s}, \\ (a b) _ {p} = p! a _ {p} b _ {p}, \\ (\lambda a) _ {p} = \lambda^ {p} a _ {p}, \end{array}
$$

对任意序列 $a, b \in \mathcal{E}(\mathbf{B})$ 以及 $p \in \mathbf{N}, \lambda \in k$ 成立。映射 $a \mapsto a_1$ 是代数 $\mathcal{E}(\mathbf{B})$ 到 $\mathbf{B}$ 中的同态。

b) 假设 $k$ 包含一个同构于 $\mathbf{Q}$ 的子环。证明对每个 $x \in B$，序列 $f(x)$ （由 $f(x)_p = \frac{1}{p!} x^p$ 定义）是指数型的。证明 $f$ 是 $B$ 到 $\mathcal{E}(B)$ 上的一个同构。

c) 设 $\mathbf{B}'$ 是一个结合交换含幺 $k$ -代数，并设 $h$ 是 $\mathbf{B}$ 到 $\mathbf{B}'$ 中的一个同态。对每个 $a \in \mathcal{E}(\mathbf{B})$，序列 $a'$ （由 $a_p' = h(a_p)$ 对任意 $p \in \mathbf{N}$ 定义）属于 $\mathcal{E}(\mathbf{B}')$ 。证明映射 $\mathcal{E}(h): a \mapsto a'$ 是 $\mathcal{E}(\mathbf{B})$ 到 $\mathcal{E}(\mathbf{B}')$ 中的同态。验证 $\mathcal{E}(g \circ h) = \mathcal{E}(g) \circ \mathcal{E}(h)$ ，其中 $g$ 和 $h$ 是可复合的 $k$ -代数同态。

d) 设 E 是一个 $k$ -模，并且 $\mathbf{TS}(\mathbf{E})$ 是 E 上对称张量的代数。证明对每个 $x \in \mathbf{E}$ ， $(\gamma_p(x))$ 是代数 $\mathbf{TS}(\mathbf{E})$ 中的指数型序列（IV，第 45 页）。

## 解答

**(a)** 可用一个整系数模型检验所有运算，避免在 $B$ 中除以阶乘。对变量 $t$，写 $t^{[p]}=t^p/p!$，令 $D\subset\mathbf Q[t]$ 为以所有 $t^{[p]}$ 为 $\mathbf Z$ 基的子模。因为

$$
t^{[p]}t^{[q]}=\binom{p+q}{p}t^{[p+q]},
$$

$D$ 是含幺子环。给定任一指数型序列 $a$，公式 $t^{[p]}\mapsto a_p$ 给出唯一的含幺环同态 $D\to B$。若有有限多个待检验的序列，用不同变量 $t_1,\ldots,t_s$ 以及这些子环的张量积来表示。这个张量积嵌入 $\mathbf Q[t_1,\ldots,t_s]$，因为相应的标准基送到不同单项式的非零有理数倍。若涉及基环的标量，可再添独立的整系数标量变量，最后一同代入。

在这个有理数多项式环中，运算公式把由 $t$ 和 $u$ 给出的序列分别变成由 $t+u$、$tu$、$\lambda t$ 给出的序列，因为

$$
\frac{(t+u)^p}{p!}=\sum_{r+s=p}\frac{t^r}{r!}\frac{u^s}{s!},
\qquad
\frac{(tu)^p}{p!}=p!\frac{t^p}{p!}\frac{u^p}{p!}.
$$

这些坐标按右边整系数公式属于所构造的子环。因此指数型关系、加法与标量乘法公理、乘法的结合和交换律以及分配律，都从有理多项式环中的对应等式下降到此子环，再代入 $B$ 后得到。加法零元为 $(1,0,0,\ldots)$，负元的第 $p$ 坐标为 $(-1)^pa_p$。所以给定公式确立 $k$-代数结构，且唯一。第 $1$ 坐标处的公式表明 $a\mapsto a_1$ 保持加法、标量和乘法。这里不要求所得代数有乘法单位。例如 $B=k=\mathbf F_2[\epsilon]/(\epsilon^2)$ 时，序列 $(1,\epsilon,0,\ldots)$ 是指数型的，每个指数型序列的一次坐标都平方为零，因此任何序列乘这个序列的一次坐标都是零，不能有乘法单位。

**(b)** 若基环含有与之共单位的 $\mathbf Q$，则所有阶乘可逆。序列 $f(x)_p=x^p/p!$ 满足指数型关系，且由上面的公式，$f$ 保持三种运算。反过来，在任一指数型序列中，递推 $a_1a_{p-1}=p a_p$ 给出 $a_1^p=p!a_p$，所以每项都由 $a_1$ 唯一确定，且为 $f(a_1)_p$。因此 $f$ 的逆是一次坐标映射。

**(c)** 因 $h$ 保持单位及乘法，逐坐标的像仍满足指数型关系。又三种运算都由有限整系数公式定义，$h$ 是 $k$-代数同态，所以逐坐标映射保持它们。对复合同态逐坐标计算，立即有 $\mathcal E(g\circ h)=\mathcal E(g)\circ\mathcal E(h)$。

**(d)** 对称张量代数中 $\gamma_p(x)=x^{\otimes p}$，$\gamma_0(x)=1$。其乘积是对两个有序块作洗牌的和。块中所有因子均为 $x$ 时，每个洗牌贡献同一个 $x^{\otimes(p+q)}$，而洗牌数为 $\binom{p+q}{p}$。故满足指数型关系。

---
