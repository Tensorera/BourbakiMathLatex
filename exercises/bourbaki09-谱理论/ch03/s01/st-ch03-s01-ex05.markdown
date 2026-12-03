## 题面

仅在习题 1 至 5 中，K 表示一个完备的非阿基米德、非离散的赋值域，其赋值记为 $x \mapsto |x|$ 。我们还用 $\mathrm{G} \subset \mathbf{R}_{+}^{*}$ 表示 $\mathrm{K}^{*}$ 在映射 $x \mapsto |x|$ 下的像。所考虑的巴拿赫空间都是 $\mathrm{K}$ 上的巴拿赫空间。

我们保留上一习题的记号。设 $v \in \mathcal{L}^{\mathrm{c}}(\mathrm{E})$ 。

**a)** 形式幂级数 $\det(1 - tv)\sum_{k\geqslant 0}t^{k}v^{k}$（$\mathcal{L}(\mathrm{E})[[t]]$ 中的）的收敛半径为无穷大。

**b)** 设 $\lambda \in \mathrm{K}$ 。E 的自同态 $1_{\mathrm{E}} - \lambda v$ 可逆，当且仅当 $\det(1 - \lambda v) \neq 0$ 。

**c)** 设 $\lambda \in K$ 满足 $\det(1 - \lambda v) = 0$ 。存在 E 的唯一的闭子空间 $I_{\lambda}$ 和 $N_{\lambda}$，它们在 $v$ 下稳定，使得

**(i)** 空间 E 是 $I_{\lambda}$ 与 $N_{\lambda}$ 的拓扑直和；

**(ii)** $I_{\lambda}$ 的由 $1_{E} - \lambda v$ 通过过渡到子空间得到的自同态是可逆的；

**(iii)** $N_{\lambda}$ 的由 $1_{E} - \lambda v$ 通过过渡到子空间得到的自同态是幂零的。

$d)$ 设 $h \geqslant 1$ 是 det(1 - tv) 的零点 $\lambda$ 的阶。我们有 $\dim(N_{\lambda}) = h$ 。

应将本习题的结果与 III, p. 77 的 no. 5 中关于 R 或 C 上巴拿赫空间的结果相比较。

在下文中，K 表示域 R 或 C，且所有拓扑向量空间都是 K 上的。

## 解答

令 $d(t)=\det(1-tv)=\sum_n a_nt^n$，并写
$$
D(t)=d(t)\sum_{k\ge0}t^kv^k=\sum_{n\ge0}D_nt^n .
$$

**a)** 用习题 4 的记号，有 $\|D_n\|\le M_n(v)$。先证有限输出行时的界。对任意 $i,j$，令 $E_{ji}$ 为把第 $i$ 输入坐标送到第 $j$ 输出坐标的矩阵单位。在一个含输出行及 $i,j$ 的有限坐标空间中，用行列式的一次变分公式，
$$
[s]\det(1-t(v+sE_{ji}))=-t(D(t))_{ij}.
$$
这里 $[s]$ 取 $s$ 的一次系数；该公式由余子式展开得到，故在任意特征中成立。从主子式公式看 $[t^{n+1}s]$，每项有一行来自矩阵单位，其余 $n$ 个不同行来自 $v$，所以绝对值至多 $M_n(v)$。任意 $i,j$ 都可这样测试，算子范数等于矩阵元绝对值的上确界，故成立。对一般 $v$ 取有限输出行截断，习题 4(b) 及表达式 $D_n=\sum_{k=0}^n a_{n-k}v^k$ 给出逐系数的范数极限，同一估计保持。由习题 4(a) 中 $M_n(v)$ 的衰减，$D(t)$ 的收敛半径为无穷。

**b)** 形式恒等式 $(1-tv)D(t)=D(t)(1-tv)=d(t)1$ 可代入任意 $\lambda\in K$。若 $d(\lambda)\ne0$，给出逆 $D(\lambda)/d(\lambda)$。反之，若 $B_\lambda=1-\lambda v$ 可逆，则其逆是 $1+w$，其中 $w=\lambda v B_\lambda^{-1}$ 完全连续。由习题 4(c)，$\det(B_\lambda)\det(B_\lambda^{-1})=1$，故 $d(\lambda)\ne0$。

**c)** 设 $d(\lambda)=0$，因 $d(0)=1$ 有 $\lambda\ne0$。在 $\lambda$ 附近，$d$ 的幂级数可平移展开且有有限零阶。平移后的整系数级数仍处处收敛；如果 Taylor 系数全零，则原级数在平移后也为零，与 $d(0)=1$ 矛盾。其非零因子在足够小的圆盘内可逆。因此 $D(t)/d(t)$ 在 $\lambda$ 有有限极部。令 $\mu=\lambda^{-1}$，置 $B=\mu-v$。以 $z=\mu+s$、$t=z^{-1}$ 代入，得到 $R(s)=(B+s)^{-1}$ 的收敛 Laurent 展开 $\sum_{k=-m}^\infty C_k s^k$，满足 $(B+s)R(s)=1$。其中各 $C_k$ 都在 $v$ 生成的闭交换代数内，所以彼此及与 $B$ 交换。比较系数得
$$
BC_k+C_{k-1}=\delta_{k0}1 .
$$
令 $P=C_{-1}$；负次递推给出 $B^mP=0$。零次递推给出 $1-P=BC_0$，正次递推给出 $C_0=(-B)^mC_m$，故 $C_0P=0$，从而 $P(1-P)=0$，即 $P$ 是投影。取 $I_\lambda=\ker P$、$N_\lambda=\operatorname{ran}P$。它们是闭的 $v$-不变拓扑直和分量；$B$ 在 $I_\lambda$ 上以 $C_0$ 为逆，在 $N_\lambda$ 上幂零。而 $1-\lambda v=\lambda B$，故满足要求。

任一这样的分解都有 $N_\lambda=\ker B^r$、$I_\lambda=\operatorname{ran}B^r$ 对所有充分大的 $r$ 成立，故唯一。且 $v|_{N_\lambda}$ 为 $\mu$ 减幂零算子，因 $\mu\ne0$ 而可逆。限制和投影有限秩近似可知 $v|_{N_\lambda}$ 完全连续，于是该空间的恒等也完全连续。无限维空间的恒等与任何有限秩算子的范数距离都至少为 $1$（取后者核中的非零向量），所以 $N_\lambda$ 必为有限维。

**d)** 写 $v_I=v(1-P)$、$v_N=vP$，两者互乘为零。由习题 4(c) 对每个标量 $t$，$d(t)=\det(1-tv_I)\det(1-tv_N)$；也可从该恒等式在 $0$ 附近的收敛级数唯一性知它作为整幂级数成立。$1-\lambda v_I$ 在全空间可逆，故第一因子在 $\lambda$ 不为零。第二因子是 $N_\lambda$ 中的有限维行列式：将 $v_N$ 分解为 $E\to N_\lambda\to E$ 并使用习题 4(d)（有限维 $N_\lambda$ 可线性拓扑识别为有限坐标空间），另一复合就是 $v|_{N_\lambda}$。该算子是 $\mu$ 加幂零算子，故第二因子为 $(1-\mu t)^{\dim N_\lambda}$。于是 $d(t)$ 在 $\lambda$ 的零阶恰为 $\dim N_\lambda$。

---
