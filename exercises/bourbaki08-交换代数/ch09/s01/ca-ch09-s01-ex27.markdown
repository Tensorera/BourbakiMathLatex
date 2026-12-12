## 题面

**第 27 题**

在习题 1 至 27 中，p 表示一个固定的素数。若 A 是一个环，则维特向量环 W(A) 指的是依附于素数 p 的那个维特向量环。

设 $r_{1}, r_{2}, n$ 是满足

$$
1 \leqslant r _ {1} \leqslant r _ {2} \leqslant n.
$$

的整数。设 $T_{1}, \ldots, T_{n}$ 为未定元。用与前一习题类似的论证，描述下列环上的维特向量环

$$
k \left[ \mathrm{T} _ {1}, \dots , \mathrm{T} _ {r _ {1}}, \mathrm{T} _ {1} ^ {- 1}, \dots , \mathrm{T} _ {r _ {1}} ^ {- 1}, \mathrm{T} _ {r _ {1} + 1}, \dots , \mathrm{T} _ {r _ {2}} \right] \left[ \left[ \mathrm{T} _ {r _ {2} + 1}, \dots , \mathrm{T} _ {n} \right] \right].
$$

## 解答

沿用上一题的完满域 $k$、$R=W(k)$ 及系数 Frobenius。写 $A$ 为题给混合环，令
$$
D_i=R[T_1^{\pm1/p^i},\ldots,T_{r_1}^{\pm1/p^i},
T_{r_1+1}^{1/p^i},\ldots,T_{r_2}^{1/p^i}]
[[T_{r_2+1}^{1/p^i},\ldots,T_n^{1/p^i}]]
\quad(i\ge0).
$$
每个形式变量幂的系数在前块确为有限支撑 Laurent 多项式。置 $D_\infty=\bigcup_iD_i$。把 $F$ 定义为系数 Frobenius 加上指数乘 $p$，这是 $D_\infty$ 的自同构，模 $p$ 是 Frobenius。令 $V=pF^{-1}$，在 $D_\infty$ 中取 $E=\sum_{i\ge0}V^iD_0$（有限和）。若 $T^\alpha$ 的指数首次出现于格点 $p^{-d(\alpha)}\mathbf Z^n$，则
$$
E=\{\text{$D_\infty$ 中各系数 $c_\alpha$ 满足 }v_p(c_\alpha)\ge d(\alpha)\}.
$$
确实，对 $D_i$ 中的此类级数，按 $d(\alpha)=j$ 拆成有限个级数，再除 $p^j$ 后施 $F^j$，对应级数落入 $D_0$。同理 $V^rE$ 的系数须被 $p^{\max\{r,d(\alpha)\}}$ 整除。由此 $E/VE=A$，且各次商通过移位识别为 $\varphi_*^rA$，标量扭转由 $bV^r(e)=V^r(F^r(b)e)$ 给出。

$D_\infty$ 无 $p$-挠，故习题 14 对其 Frobenius 提升给同态 $\sigma:D_\infty\to W(D_\infty/pD_\infty)$，与 $F$ 交换。目标的系数约化环完满，故也与 $V=pF^{-1}$ 交换。对 $D_0$ 的每个元素，$s_F$ 的递推用 $F^j$、环运算及除已知的 $p^j$，且这些都在 $D_0$ 内成立（$F(D_0)\subset D_0$、$D_0\cap p^jD_\infty=p^jD_0$）。故其 Witt 坐标约化后属于 $A$。从 $E=\sum V^iD_0$ 得 $\sigma(E)\subset W(A)$。第 $0$ 次商上 $\sigma$ 为约化；比较 $V$ 的各次商并用习题 13，就得 $E/V^rE\simeq W_r(A)$。因此所求环是
$$
W(A)\simeq \varprojlim_r E/V^rE.
$$

等价的系数描述是：第一块指数在 $\mathbf Z[1/p]$ 中可负，其余块在 $\mathbf Z[1/p]_{\ge0}$ 中；取任意满足 $v_p(c_\alpha)\ge d(\alpha)$ 的族，但对每个 $r\ge1$ 及每个固定的最后一块形式指数，模 $p^r$ 后第一、第二块的非零项只许有限多个。此条件让每个模 $p^r$ 的级数属于上述相应格点的 Laurent 多项式系数形式级数，因为非零指数的分母已由 $p^{r-1}$ 统一控制。反过来相容截断逐系数给这种族，因为 $R$ 完备。运算由有限格点的截断运算给出。

---
