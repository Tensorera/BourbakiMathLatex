## 题面

除非另有说明，以下的希尔伯特空间均假定为复空间。

设 E 为复希尔伯特空间。用 $T_{s}$ 表示 $\mathcal{L}(\mathrm{E})$ 的逐点收敛拓扑。用 H 表示虚部严格为正的复数组成的集。

设 $(u_{n})$ 为 $\mathcal{A}(\mathrm{E})$ 中的序列。我们假设

**(i)** 存在 $\lambda_{+} \in \mathbf{H}$ 使 $\mathrm{R}(u_n, \lambda_{+})$ 在 $\mathcal{L}(\mathrm{E})$ （赋有拓扑 $\mathcal{T}_s$ ）中收敛；我们用 $v_{+}$ 表示其极限；

**(ii)** 存在 $\lambda_{-} \in \overline{\mathbf{H}}$ 使 $\mathrm{R}(u_n, \lambda_{-})$ 在 $\mathcal{L}(\mathrm{E})$ （赋有拓扑 $\mathcal{T}_s$ ）中收敛；

**(iii)** 自同态 $v_{+}$ 的像 F 在 E 中稠密。

设 D 为 C 中由满足下式的 $\lambda \in H$ 组成的开圆盘

$$
| \lambda - \lambda_ {+} | <   \frac {1}{| \mathcal {I} (\lambda_ {+}) |}.
$$

**a)** 对每个 $\lambda \in D$ ，级数

$$
r _ {\lambda} = \sum_ {n = 0} ^ {\infty} (\lambda_ {+} - \lambda) v _ {+} ^ {n + 1}
$$

在 $\mathcal{L}(\mathrm{E})$ 中收敛。此外，对每个 $\lambda \in \mathrm{D}$ ，序列 $(\mathrm{R}(u_n,\lambda))_n$ 收敛于 $r_{\lambda}$ （在 $\mathcal{L}(\mathrm{E})$ 中，赋有拓扑 $\mathcal{T}_s$ ）。

**b)** 存在唯一的从 H 到 $\mathcal{L}(\mathrm{E})$ 的全纯映射，它在 D 上与映射 $\lambda\mapsto r_{\lambda}$ 重合。我们仍把它记作 $\lambda\mapsto r_{\lambda}$ 。

**c)** 存在唯一的从 $\mathbf{C} - \mathbf{R}$ 到 $\mathcal{L}(\mathrm{E})$ 的全纯映射，它在 $\mathbf{H}$ 上与映射 $\lambda \mapsto r_{\lambda}$ 重合，且满足 $r_{\lambda}^{*} = r_{\overline{\lambda}}$ （对所有 $\lambda \in \mathbf{C} - \mathbf{R}$ ）。它满足 $r_{\lambda_{-}} = v_{-}$ ，且对所有 $\lambda \in \mathbf{C} - \mathbf{R}$ ，序列 $(\mathrm{R}(u_n,\lambda))$ 收敛于 $r_{\lambda}$ （在 $\mathcal{L}(\mathrm{E})$ 中，赋有拓扑 $\mathcal{T}_s$ ）。

**d)** 对所有 $\lambda$ 与 $\mu$ （属于 $\mathbf{C} - \mathbf{R}$ ），我们有 $r_{\lambda} - r_{\mu} = (\mu - \lambda) = r_{\mu}r_{\lambda}$ 以及 $r_{\lambda}r_{\mu} = r_{\mu}r_{\lambda}$ 。

**e)** $r_{\lambda}$ 的像对所有 $\lambda \in \mathbf{C} - \mathbf{R}$ 都等于 F。

$f)$ 对每个 $\lambda\in\mathbf{C}\text{—}\mathbf{R}$ ，自同态 $r_{\lambda}$ 是单射；以 F 为定义域的部分算子 $\lambda1_{\mathrm{E}}-r_{\lambda}^{-1}$ 不依赖于 $\lambda\in\mathbf{C}\text{—}\mathbf{R}$ 的选取；我们把它记作 $u$ 。 $g)$ 部分算子 $u$ 是自伴的；对所有 $\lambda\in\mathbf{C}\text{—}\mathbf{R}$ ，我们有 R( $u,\lambda$ ) = $r_{\lambda}$ 。

**h)** 序列 $(u_{n})$ 对 $T_{s}$ -预解拓扑收敛于 u。（“加藤–特罗特定理”）

## 解答

记 $R_n(z)=(z-u_n)^{-1}$。题面 (a) 的圆盘半径应取 $|\operatorname{Im}\lambda_+|$，级数的第 $n$ 项应含 $(\lambda_+-\lambda)^n$；$\lambda_-$ 取在下半平面。原半径一般错误，例如 $u_n=0$、$\lambda_+=i/2$ 时，题面圆盘含 $3i/2$，而正规 Neumann 级数在该点发散。

**(a)** 由 $\|R_n(\lambda_+)\|\le |\operatorname{Im}\lambda_+|^{-1}$，强极限 $v_+$ 具有同一界。修正的圆盘内有
$$
R_n(\lambda)=\sum_{j=0}^\infty(\lambda_+-\lambda)^jR_n(\lambda_+)^{j+1}.
$$
各有限幂强收敛，尾项的算子范数由同一个几何级数控制。于是强极限为 $r_\lambda=\sum_{j\ge0}(\lambda_+-\lambda)^jv_+^{j+1}$，级数在算子范数下收敛。

**(b)** 在任何已得到强极限的点都可重复上述论证。连接 $\lambda_+$ 到上半平面任一给定点的线段有严格正的最小虚部，故可分成有限段，每段长度小于该最小值的一半。沿这些段逐步得到全上半平面的极限。相邻 Neumann 公式给出其局部算子范数全纯性。局部定义若相交必相同，因为均是同一预解序列的强极限；全纯延拓的唯一性也由恒等定理得到。

**(c)** 从 $\lambda_-$ 开始同样得到下半平面上的强极限。对所有 $n$，$R_n(\lambda)^*=R_n(\bar\lambda)$，故对内积取极限得 $r_\lambda^*=r_{\bar\lambda}$。这也给出上下半平面配对的唯一性，且 $r_{\lambda_-}=v_-$。

**(d)** 对每对固定参数，预解算子一致有界，故其乘积也强收敛到极限的乘积。在通常的预解恒等式取极限即得
$$
r_\lambda-r_\mu=(\mu-\lambda)r_\lambda r_\mu,\qquad
r_\lambda r_\mu=r_\mu r_\lambda .
$$

**(e)** 将恒等式改写为 $r_\lambda=r_\mu[1+(\mu-\lambda)r_\lambda]$，得 $\operatorname{im}r_\lambda\subset\operatorname{im}r_\mu$；交换参数得到相等，因此像都为 $F$。

**(f)** 由 (c,d) 各 $r_\lambda$ 正规，故核等于其伴随的核，即 $(\operatorname{im}r_{\bar\lambda})^\perp=F^\perp=0$。若 $x=r_\mu y$，则 $r_\lambda[y+(\lambda-\mu)x]=x$，所以 $(\lambda-r_\lambda^{-1})x=(\mu-r_\mu^{-1})x$。定义域 $F$ 稠密，且逆的图闭，故 $u$ 稠定且闭。

**(g, h)** $(\lambda-u)^{-1}=r_\lambda$ 由定义成立。取伴随并用 $r_\lambda^*=r_{\bar\lambda}$，得 $(\bar\lambda-u^*)^{-1}=r_{\bar\lambda}=(\bar\lambda-u)^{-1}$，故 $u=u^*$。已有的所有非实点强收敛正是强预解收敛。

---
