## 题面

**第 15 题**

在 § 2 的习题中，$p$ 是一个固定的素数。若 $a$ 是环 A 的理想，则用 $a^p$ 表示由元素 $a^p$（其中 $a$ 取遍 $a$）所生成的理想。

保留前一习题的假设与记号。

**a)** 设 $\alpha \in \mathbf{W}(k)$，$\overline{\alpha} \in \mathbf{W}(\overline{k})$ 满足 $p(\overline{\alpha}) = \alpha$（参见第 45 页习题 19）。则元素 $\zeta^{p^{n\overline{\alpha}}}$（第 72 页习题 12）作为 $\widehat{\mathbf{K}}$（$\overline{\mathbf{K}}$ 的完备化）的元素只依赖于 $\alpha$，属于 $\mathbf{K}$，并且我们有

$$
v \left(\zeta^ {p ^ {n} \bar {\alpha}} - 1\right) \geqslant e p / (p - 1) \quad (\text { with } e = v (p)).
$$

（可以证明等式

$$
\log \left(\zeta^ {p ^ {n} \overline {{{\alpha}}}}\right) = - p ^ {n} \sum_ {j = 1} ^ {\infty} \sum_ {\sigma = 0} ^ {j - 1} \left(\mathrm{F} ^ {\sigma} \alpha\right) \frac {\pi^ {p ^ {j}}}{p ^ {j}}
$$

$\text{其中 }\pi = \delta^{-1}(\zeta)$（出处同上），其中 F 表示 $\mathbf{W}(k)$ 的 Frobenius 自同构。）

**b)** 对 $\alpha \in \mathbf{W}(k)$，用 $\mathrm{E}^{**}(\alpha)$ 表示 $\mathrm{K}^* / \mathrm{K}^{*p^n}$ 中 $\zeta^{p^n\overline{\alpha}}$ 的类。则 $\mathrm{E}^{**}(\alpha)$ 等于 1（若 $\alpha \in p\mathbf{W}(k)$ 或 $\alpha \in p^n\mathbf{W}(k)$）。从 $\mathrm{W}_n(k)/\wp\mathrm{W}_n(k)$ 到 $\mathrm{K}^* / \mathrm{K}^{*p^n}$ 中的、把 $\alpha \in \mathbf{W}(k)$ 的类映为元素 $\mathrm{E}^{**}(\alpha)$ 的映射取值在 $\mathrm{H}_n / (\mathrm{K}^*)^{p^n}$ 中，且满足习题 14 b) 的条件。

## 解答

法文原版中 a) 的方程为 $\wp(\bar\alpha)=\alpha$，b) 中第一条件为 $\alpha\in\wp W(k)$，其中 $\wp=F-1$，而 $\zeta$ 的指数为 $p^n\bar\alpha$。以下用这些符号。

**a)** 记 $N=p^n$，$L$ 为 $K_{\bar k}$ 的完备化。$W(\bar k)$ 通过各有限 Witt 环的相容嵌入及完备化嵌入 $L$ 的赋值环。$\wp$ 在 $W(\bar k)$ 上满射：逐个截断，由 $x^p-x$ 在 $\bar k$ 上满射来提升解；相邻两层的核增量也由同一方程处理。其核为 $W(\mathbb F_p)=\mathbb Z_p$。第 12 题的运算对参数相加给出乘法，且在 $\mathbb Z_p$ 上为通常幂。故若改变所选的 $\bar\alpha$，$\zeta^{N\bar\alpha}$ 仅乘以 $\zeta^{Na}=1$（$a\in\mathbb Z_p$），所以独立于所选的解。

任一 $\sigma\in\operatorname{Gal}(K_{\bar k}/K)$ 连续作用于 $L$，且 $\sigma\bar\alpha-\bar\alpha\in\mathbb Z_p$。对定义幂的级数逐系数作用，因 $\sigma$ 与 $F$ 交换，知 $\zeta^{N\bar\alpha}$ 固定。$L$ 的赋值仍为离散赋值，有 $K$ 的同一个单值化元、剩余域 $\bar k$。一个 Galois 不变的整元素，其剩余类在 $k$ 中，减去在 $A$ 中的提升并除以单值化元后仍 Galois 不变。重复此步骤并用 $K$ 的完备性，知固定域为 $K$。对固定子群 $\operatorname{Gal}(\bar k/l)$，用对应的 $K_l$ 同样论证，且在 $l/k$ 有限时固定域为 $K_l$。

写 $\pi=\delta^{-1}(\zeta)$。由一次项有 $v(\pi)=v(\zeta-1)= e/(p^{n-1}(p-1))$。最后一个等式可由 $\prod_{1\le a\le N,\ (a,p)=1}(1-\zeta^a)=p$ 得到，因各比值 $(1-\zeta^a)/(1-\zeta)$ 为单位。$w=\zeta^{\bar\alpha}$ 满足 $v(w-1)\ge v(\pi)$，因为定义级数的系数整且常数项为 $1$。每次取 $p$ 次幂把此赋值下界 $r$ 提高为 $\min(pr,e+r)$，迭代 $n$ 次得到 $v(w^N-1)\ge ep/(p-1)$。

最后，$\log\zeta=0$，且 $F^j\bar\alpha=\bar\alpha+\sum_{\sigma=0}^{j-1}F^\sigma\alpha$。代入 $E_F$ 的形式对数即得题示级数。这个对数恒等式在 $\pi$ 处可求值：$E_F-1$ 整且常数项为零，取对数后按次数重排的第 $d$ 次项有下界 $d v(\pi)-e\log_p d$，趋于无穷。

**b)** 若 $\alpha=\wp\beta$，$\beta\in W(k)$，可取 $\bar\alpha=\beta$，此时 $\zeta^\beta\in K$。若 $\alpha=N\gamma$，取 $\bar\alpha=N\bar\gamma$，则 $\zeta^{N\bar\alpha}=(\zeta^{N\bar\gamma})^N$，底数由 a) 属于 $K$。因此所述类只依赖于 $\alpha$ 在 $W_n(k)/\wp$ 中的类。又
$$
\frac{\sigma(w)}w=\zeta^{\sigma\bar\alpha-\bar\alpha}.
$$
取 $l/k$ 为包含 $\bar\alpha\bmod p^n$ 的各坐标的有限 Galois 扩张；当 $\sigma$ 固定 $l$ 时，右边为 $1$。由 a) 的固定域论证，$w\in K_l$。故 $w^N\in H_n$。右边的指数模 $p^n$ 正是 Artin–Schreier–Witt 配对，左边是 $w^N$ 所给的 Kummer 配对。这证明第 14 题 b) 的相容等式。

---
