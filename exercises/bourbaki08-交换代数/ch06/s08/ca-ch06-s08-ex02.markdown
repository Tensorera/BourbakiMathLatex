## 题面

**第 2 题**

设  为向 2-进域 $K_{0}$ 添加所有多项式 $Q_{2}$ 的根所得的域；令 v 为 K＿0 上延拓 2-进赋值的唯一赋值，并令 K 为 K＿0 关于 v 的完备化。证明多项式 $X^{2^{n}} - 2$ 在 K$K_{0}$$K_{0}$$X^{2} - 3$[X] 中不可约；令  为该多项式的根域，令 $K'$ 为 v 到 $v'$ 的延拓；则$K'$ 的延拓；则

$$
n = \left[ \mathrm{K} ^ {\prime}: \mathrm{K} \right] = 2, \quad e (v ^ {\prime} / v) = f (v ^ {\prime} / v) = 1.
$$

## 解答

英文印本说添入每个 $X^{2^n}-2$ 的**全部**根。在这个读法下，$X^2-3$ 的确不可约，且 $e=1$，但 $f=2$。若每个 $n$ 只添入一个相容选取的根，则结题中的 $e=f=1$。下面分别证明。

固定 $\alpha_n$ 满足 $\alpha_n^{2^n}=2$、$\alpha_{n+1}^2=\alpha_n$，令 $C=\mathbb Q_2(\mu_{2^\infty})$。全根域为 $K_0=\bigcup_n C(\alpha_n)$。$C$ 包含 $\sqrt2$；它的 Galois 群是 $\mathbb Z_2^\times\simeq C_2\times\mathbb Z_2$，故三个二次子域为由 $\sqrt{-1},\sqrt2,\sqrt{-2}$ 生成的三个域，均不同于 $\mathbb Q_2(\sqrt3)$（用 $\mathbb Q_2$ 奇单位的平方同余模 $8$ 判别）。

$\sqrt2$ 和 $3\sqrt2$ 都不在 $C$ 中成为平方。若 $\beta^2=d\sqrt2$、$d=1$ 或 $3$，则 $X^4-2d^2$ Eisenstein，$\mathbb Q_2(\beta)$ 是四次扩张。若包含于 $C$，它应为 Galois，因而含 $i=\sqrt{-1}$，只可能等于 $\mathbb Q_2(\sqrt2,i)$。在 $F=\mathbb Q_2(\sqrt2)$ 上写 $\beta=a+bi$；由 $\beta^2\in F$ 得 $ab=0$，进而要求 $\pm d\sqrt2$ 在 $F$ 中是平方，与其奇数离散赋值矛盾。因 $C$ 含所有二幂次单位根且 $\sqrt2$ 非平方，$C(\alpha_n)/C$ 是 $2^{n-1}$ 次循环扩张：其 Galois 群嵌入 $\mu_{2^{n-1}}$，若是一个真子群，$\alpha_n^{2^{n-2}}$ 或更高的相应幂即给出 $\sqrt2$ 在 $C$ 中的平方根。故塔中唯一二次扩张为 $C(\alpha_2)$。若 $\sqrt3$ 在其中，则 $3/\sqrt2$ 在 $C$ 中为平方，等价于 $3\sqrt2$ 为平方。已知这不可能，故 $\sqrt3\notin K_0$。

若 $\sqrt3$ 在完备化 $K$ 中，可用 $K_0$ 的元充分逼近它；该元属于某个有限的完备扩张 $F_0/\mathbb Q_2$，Hensel 引理用于 $X^2-3$（可取 $v(P(x))>2v(P'(x))$）给出 $F_0$ 中的根，矛盾。每个全根有限层是二幂次数的 Galois 扩张，非平凡的剩余扩张将使该层含唯一的不分歧二次域 $\mathbb Q_2(\sqrt{-3})$。但 $i\in K_0$ 而 $\sqrt3\notin K_0$，故不可能。$K_0$ 与其完备化的剩余域均为 $\mathbb F_2$。然而 $K(\sqrt3)=K(\sqrt{-3})$ 的剩余域含 $\mathbb F_4$（用 $X^2+X+1$），从而 $f=2,e=1$。

若改为只添入 $\alpha_n$，记 $D_n=\mathbb Q_2(\alpha_n)$。由 Eisenstein，$D_n$ 完全分歧且次数 $2^n$。因 $[CD_n:C]=2^{n-1}$，得到 $D_n\cap C=\mathbb Q_2(\sqrt2)$；特别地 $i\notin D_n$。$D_n(\sqrt3)$ 仍完全分歧：否则它含 $\sqrt{-3}$，进而含 $i$，使 $D_n(\sqrt3)=D_n(i)\subset K_0$，矛盾。两条并塔 $\bigcup D_n$ 和 $\bigcup D_n(\sqrt3)$ 都有剩余域 $\mathbb F_2$、值群 $\mathbb Z[1/2]$，归一化为 $v(2)=1$。完备化不改变这两者；以 $1,\sqrt3$ 为基逐系数逼近，也表明后者的完备化是前者完备化添入 $\sqrt3$。因此在此读法下 $e=f=1$。

---
