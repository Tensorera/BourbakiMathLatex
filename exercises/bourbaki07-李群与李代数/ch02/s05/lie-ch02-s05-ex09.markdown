## 题面

**第 9 题** ¶

在下列习题中，假设 §5 的假设和记号成立。F 表示自由群 $\mathrm{F}(\mathbf{X})$，g 表示从 F 到 Magnus 群 $\Gamma(\mathbf{X})$ 的唯一同态，满足 $g(x)=1+x$ 对所有 $x\in X$ 成立（参见~定理 1）。

令 X 是含两个元素 \{x, y\} 的集合。

**(a)** 证明存在一个序列 $w_{2}, w_{3}, \ldots$，其元素属于 $\mathbf{F}$，且 $w_{i} \in \mathbb{C}^{i}\mathbb{F}$ 对所有 $i$ 都成立，并且

$$
(x y) ^ {n} \equiv x ^ {n} y ^ {n} w _ {2} ^ {\binom {n} {2}} \dots w _ {i} ^ {\binom {n} {i}} \mod \mathrm{C} ^ {i + 1} \mathrm{F}
$$

对所有 $n \in \mathbf{Z}$ 和所有 $i \geqslant 1$ 均成立。（将习题 8（$d$）应用于序列 $x^{-n}(xy)^n$。）证明 $w_2 = y^{-1}(y^{-1}, x^{-1})y \equiv (x, y)^{-1} \mod \mathrm{C}^3\mathrm{F}$。

**(b)** 设 G 是类 $\leqslant c$ 的幂零群，且 x、y 属于 G。由上文推出下列公式（“Hall 公式”）：

$$
(x y) ^ {n} = x ^ {n} y ^ {n} \prod_ {i = 2} ^ {c} w _ {i} (x, y) ^ {\binom {n} {i}}.
$$

**(c)** 令 $p$ 为素数。证明存在 $u_{i} \in \mathbf{C}^{i}\mathbf{F}$（ $2 \leqslant i \leqslant p - 1$ ）以及 $w \in \mathbf{C}^{p}\mathbf{F}$，使得

$$
(x y) ^ {p} = x ^ {p} y ^ {p} u _ {2} ^ {p} \dots u _ {p - 1} ^ {p} w.
$$

（使用 (a)，注意 $\binom{p}{i}$ 被 $p$ 整除，只要 $1 < i < p$。）令 $\bar{w}$ 为 $w$ 在 $\mathrm{gr}_p(\mathsf{F}) = \mathrm{L}_{\mathbf{Z}}^p (\mathbf{X})$ 中的像，令 $\bar{w}_p$ 为 $\bar{w}$ 在 $\mathrm{L}_{\mathbf{F}_p}^p (\mathbf{X})$ 中的像。证明 $\bar{w}_p = \Lambda_p(x,y)$，参见~第一章，§ 1，习题 19。（将 F 通过同态 $g$ 延拓到 $\tilde{\mathbf{A}}(\mathbf{X})$，并比较次数为 $p$ 的 $g((xy)^p)$ 与 $g(x^p y^p u_2^p \ldots u_{p-1}^p w)$ 中的项。）前者等于 $(x + y)^p$，后者模 $p$ 同余于 $x^p + y^p + \bar{w}_p$。故结论成立。）

证明存在 $a \in \mathbf{C}^2\mathbf{F}$ 以及 $w' \in \mathbf{C}^p\mathbf{F}$，使得

$$
(x y a) ^ {p} = x ^ {p} y ^ {p} w ^ {\prime}.
$$

（使用上式计算 $(xy)^p$。）由此推出，类为 $p$ 的幂零群中，$p$ 次幂构成一个子群。

**(d)** 证明存在一个序列 $v_{3}, v_{4}, \ldots$，其元素属于 $\mathbf{F}$，且 $v_{i} \in \mathbf{C}^{i}\mathbf{F}$ 对所有 $i$ 都成立，并且

$$
(x ^ {n}, y) \equiv (x, y) ^ {n} v _ {3} ^ {\binom {n} {2}} \dots v _ {i + 1} ^ {\binom {n} {i}} \mod \mathrm{C} ^ {i + 2} \mathrm{F}
$$

对所有 $n \in \mathbf{N}$ 和所有 $i \geqslant 1$ 均成立。（将习题 8(f) 应用于 $(x^n, y)$ 的序列。）

推出，若 $p$ 为素数，则存在 $t_i \in \mathrm{C}^i\mathrm{F}$（ $3 \leqslant i \leqslant p$）以及 $z \in \mathrm{C}^{p+1}\mathrm{F}$，使得

$$
(x ^ {p}, y) = (x, y) ^ {p} t _ {3} ^ {p} \dots t _ {p} ^ {p} z.
$$

证明 $\bar{z}_p$ 是 $z$ 在 $\mathrm{L}_{\mathbf{F}_p}^{p + 1}(\mathbf{X})$ 中的像，且等于 (ad $x)^p (y)$。（方法同 $(c).)$

## 解答

**(a)** 序列 $x^{-n}(xy)^n$ 由第 8 题 (b)、(c) 为典型。用其 (d)，常数项为 $1$、第一次项为 $y$，其余正是所求的 $w_i\in C^iF$。取 $n=2$ 的精确收集，算得
$$
w_2=y^{-2}x^{-2}(xy)^2=y^{-1}(y^{-1},x^{-1})y,
$$
其中交换子为 $a^{-1}b^{-1}ab$。模 $C^3F$ 后，由二次层的双线性和交替性，这就是 $(x,y)^{-1}$。

**(b)** 经自由映射代入任意 $x,y\in G$，类至多 $c$ 时 $C^{c+1}G=1$，所以 (a) 的同余成为恰等式。这就是 Hall 公式。

**(c)** 取 $n=p$。对 $2\le i<p$，令 $u_i=w_i^{\binom pi/p}$，将剩余因素合并为 $w\in C^pF$，便得到首式。在特征 $p$ 的 Magnus 代数中，$(1+A)^p=1+A^p$。故 $g((xy)^p)$ 的 $p$ 次项为 $(x+y)^p$；右端 $g(x^p y^p)$ 给 $x^p+y^p$，各 $g(u_i^p)$ 的阶至少 $ip>p$，$w$ 给 $\bar w_p$。比较得 $\bar w_p=(x+y)^p-x^p-y^p=\Lambda_p(x,y)$。

下面逐次构造 $a\in C^2F$。从 $a=1$ 起，
$$
E=(x^p y^p)^{-1}(xy a)^p \in C^2F.
$$
若已令 $E\in C^qF$ 且 $q<p$，则其模 $p$ Magnus 阶至少为 $p$，因为它是若干 $p$ 次幂的乘积或逆。故 $E$ 的整数次数 $q$ 类在 $A^q_\mathbb Z$ 中被 $p$ 整除。$L^q_\mathbb Z$ 在 $A^q_\mathbb Z$ 中是直因子（按次数选择 Hall 基，再用 PBW 基），所以此类在 $C^q/C^{q+1}\simeq L^q_\mathbb Z$ 中也被 $p$ 整除。选择 $b\in C^qF$，使其 $p$ 倍类与该类相反。模 $C^{q+1}F$，$b$ 中心化，故用 $ab$ 替换 $a$ 会把误差乘以 $b^p$，使新误差进入 $C^{q+1}F$。迭代到 $q=p$，误差就是所需的 $w'\in C^pF$。

由此得出 $p$ 次幂组成子群的范围应是**类小于 $p$**：此时 $w'=1$，且 $p$ 次幂的逆显然仍是 $p$ 次幂。题面若指类恰为 $p$，一般不成立。取 $p=2$ 的自由二步幂零群，$w=(x,y)$ 为无限阶中心生成元。若 $(x^a y^b w^d)^2=x^2y^2$，先看交换化得 $a=b=1$；再交换中间两个因子，左边为 $x^2y^2 w^{2d-1}$，与右边不同。因此两个平方的积不一定是平方。

**(d)** 在 Magnus 表达式
$g((x^n,y))=(1+x)^{-n}(1+y)^{-1}(1+x)^n(1+y)$
中，任一含 $j$ 个 $x$ 的字的系数多项式次数至多 $j$，由二项式乘法即见。纯 $x$ 项都消失（令 $y=0$ 后结果为 $1$），所以正次数 $k$ 的系数次数至多 $k-1$。故为第 8 题 (f) 的序列，其实际推出的模 $C^{i+2}F$ 形式在这里给出所求。零次为单位，一次二项因子为 $(x,y)$，后续选出的元素 $v_j$ 在 $C^jF$。取 $n=p$ 并保留到 $C^{p+1}$，使用 $\binom pi$ 的整除性，便得 $t_i=v_i^{\binom p{i-1}/p}$（$3\le i\le p$）以及余项 $z\in C^{p+1}F$。

在模 $p$ Magnus 代数里，$g(x^p)=1+x^p$，因此 $g((x^p,y))-1$ 的 $p+1$ 次项为 $[x^p,y]$。右端的各 $p$ 次幂因子阶至少 $2p>p+1$（$p\ge2$），因此该项就是 $z$ 的像。结合代数中的恒等式 $[x^p,y]=(\operatorname{ad}x)^p(y)$ 给出所求。

---
