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

---
