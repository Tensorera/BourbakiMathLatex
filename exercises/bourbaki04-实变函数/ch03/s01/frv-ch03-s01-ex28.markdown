## 题面

\* a) 设 $\mathrm{F} \subset \mathrm{M}(\Delta)$ 是一个微分域。称域 $\mathrm{F}' \supset \mathrm{F}$ 为 $\mathrm{F}$ 的初等扩张，如果存在有限序列

$$
\mathrm{F} = \mathrm{F} _ {0} \subset \mathrm{F} _ {1} \subset \mathrm{F} _ {2} \subset \dots \subset \mathrm{F} _ {n - 1} \subset \mathrm{F} _ {n} = \mathrm{F} ^ {\prime}\tag{1}
$$

使得对每个 $j \leqslant n - 1$ 有 $\mathrm{F}_{j + 1} = \mathrm{F}_j(t_j)$ ，其中或者有 $t_j' = a_j' / a_j$ （对某个 $a_j \neq 0$ ，它属于 $\mathrm{F}_j$ ；从而可写 $t_j = \log a_j$ ），或者有 $t_j' / t_j = a_j'$ （对某个 $a_j \in \mathrm{F}_j$ ；从而 $t_j = \exp(a_j)$ ）。初等函数是属于 $\mathbf{C}(z)$ 的某个初等扩张的函数（即 $\mathbf{C}$ 上的有理函数域）。

例如，函数

$$
\operatorname{Arc} \sin z, \quad (\log z) ^ {\log z}, \quad \left(1 - \exp \left(\frac {1}{\exp \left(\frac {1}{z}\right) - 1}\right)\right) ^ {\alpha} \quad (\alpha \in \mathbf {C})
$$

都是初等函数。

b) 设 $a \in \mathbf{F}$ ，使得存在元素 $u_{j}$ （ $1 \leqslant j \leqslant m$ ）与 $v$ （ $\mathrm{F}'$ 是 $\mathrm{F}$ 的一个初等扩张），以及常数 $\gamma_{j} \in \mathbf{C}$ （ $1 \leqslant j \leqslant m$ ），满足

$$
a = \sum_ {j = 1} ^ {m} \gamma_ {j} \frac {u _ {j} ^ {\prime}}{u _ {j}} + v ^ {\prime}.\tag{*}
$$

试证：这时存在元素 $f_{j}$ （ $1 \leqslant j \leqslant p$ ）与 $g$ （在 $F$ 中），以及常数 $\beta_{j} \in \mathbf{C}$ （ $1 \leqslant j \leqslant p$ ），使得

$$
a = \sum_ {j = 1} ^ {p} \beta_ {j} \frac {f _ {j} ^ {\prime}}{f _ {j}} + g ^ {\prime}.\tag{**}
$$

（对序列 (1) 的长度 $n$ 作归纳，化归到 $\mathrm{F}' = \mathrm{F}(t)$ 的情形。先修改 $u_{j}$ ，证明可设诸 $\gamma_{j}$ 在 $\mathbf{Q}$ 上线性无关。当 $t$ 在 $\mathrm{F}$ 上超越时，利用习题 27：若 $t' = s'/s$ （ $s \in \mathrm{F}$ ），则必有 $u_{j} \in \mathrm{F}$ 且 $c \in \mathrm{F}[t]$ ；利用 (*) 并用反证法证明必有 $v = \alpha t + b$ （ $\alpha \in \mathbf{C}$ ， $b \in \mathrm{F}$ ）。若 $t'/t = r'$ （ $r \in \mathrm{F}$ ），试证：把 $v$ 换成 $v + k.r$ （对适当的整数 $k \in \mathbf{Z}$ ）后，可设 $u_{j} \in \mathrm{F}$ ， $v \in \mathrm{F}[t]$ ；用反证法证明 $v$ 的次数为 0 ，故 $v \in \mathrm{F}$ 。最后，若 $t$ 在 $\mathrm{F}$ 上代数，则把 $\mathrm{F}'$ 嵌入某个伽罗瓦扩张 $\mathrm{K}$ （ $\mathrm{F}$ 的），并考虑 (*) 经 $\mathrm{K}$ 在 $\mathrm{F}.)$ 上的伽罗瓦群作用得到的变换。）*

## 解答

a) 这些表示在避开分母的零点并固定分支的小圆盘上理解。$\operatorname{Arc}\sin z=-i\log(iz+\sqrt{1-z^2})$，平方根可写作 $\exp(\frac12\log(1-z^2))$。第二个例子为 $\exp((\log z)\log(\log z))$。第三个例子依式中顺序取倒数、指数、对数和最后的指数 $\exp(\alpha\log(\,\cdot\,))$。这些运算都可在所述初等塔内依次进行。

b) 以下沿用第 27 题的条件 $\mathbb C\subset F$，并逐步将等式从扩张塔顶部降到底部。若 $F$ 不含复常数，题面原断言确实可能失败。取 $F=\mathbb Q(z)$，可用 $\log(-1)$ 的一支及其半值的指数添加 $i$，随后 $\operatorname{Arc}\tan z$ 由两个对数表示，所以 $a=1/(1+z^2)$ 满足 (*)。然而，每个 $\mathbb Q(z)$ 中的有理函数的对数导数在 $i,-i$ 的留数相等，因为两点为共轭代数根，重数相同；有理函数的导数在有限极点处无留数。$a$ 在这两点的留数互为相反数且非零，故不可能有 (**)，即使允许系数 $\beta_j$ 为任意复数。

现在将一步扩张写为 $F(t)/F$。先取 $\gamma_j$ 的有理线性包的一组基，清除系数的有理分母，并将 $u_j$ 的整次幂相乘。由乘积的对数导数法则，这把 (*) 化为 $\gamma_j$ 在 $\mathbb Q$ 上线性无关的情形。

若 $t$ 代数，取包含它的有限伽罗瓦扩张 $K/F$。对 (*) 求所有共轭之和并除以 $N=[K:F]$。各对数导数的和是相应范数的对数导数，而导数项的和是迹的导数。故可取 $f_j=\operatorname{Nm}(u_j)$、$\beta_j=\gamma_j/N$、$g=\operatorname{Tr}(v)/N$，全在所要求的域中。

若 $t$ 超越且 $t'=s'/s$，第 27 题给出 $u_j\in F$、$v\in F[t]$。此时 $v'\in F$。若 $v=\sum_{\ell=0}^d b_\ell t^\ell$ 且 $d\ge2$，$t^d$ 的系数给出 $b_d'=0$，故 $b_d\in\mathbb C^*$。$t^{d-1}$ 的系数则给出 $b_{d-1}'+d b_d t'=0$，所以 $t+b_{d-1}/(d b_d)$ 为常数，这与超越性矛盾。因此 $v=b_0+\alpha t$，其中 $\alpha\in\mathbb C$。将 $\alpha t'$ 改写为 $\alpha s'/s$ 就降到了 $F$。

若 $t$ 超越且 $t'/t=r'$，第 27 题给出 $u_j=f_j t^{m_j}$、$v\in F[t]$。把 $(\sum_j\gamma_jm_j)r$ 加到 $v$，并用 $f_j$ 替换 $u_j$，保持 (*) 不变。这里的系数是复数，一般不是整数。于是 $v'\in F$。对每个正幂 $t^\ell$，它的系数 $b_\ell$ 若非零，则 $(b_\ell t^\ell)'\ne0$（第 26 题 b)），且不能同不同幂次的导数抵消。因而 $v\in F$。逐步使用这三种下降，便得到 (**)。

---
