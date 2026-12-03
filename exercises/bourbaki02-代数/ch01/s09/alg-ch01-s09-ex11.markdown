## 题面

设 P 为素数集合，A 为域 $\mathbf{Z} / p\mathbf{Z}$ , $p \in \mathbb{P}$ 的乘积环。设 $a$ 为 A 的由元素 $(a_p)_{p \in \mathbb{P}}$ （满足 $a_p \neq 0$ 仅对有限多个指标 $p$ 成立）组成的子集。

(a) a 是 A 的一个理想。

(b) 设 $\mathbf{B} = \mathbf{A} / a$ 。对每个整数 $n > 0$ 与每个元素 $b \neq 0$ （在 $\mathbf{B}$ 中），存在且仅存在一个元素 $b'$ （属于 $\mathbf{B}$），使得 $nb' = b$ （注意，若 $p \in \mathbb{P}$ 不整除 $n$ ，则用 $n$ 乘在 $\mathbf{Z} / p\mathbf{Z}$ 中是双射）。由此推出 $\mathbf{B}$ 包含一个同构于 $\mathbf{Q}$ 的子域。

## 解答

**(a)** 有限支撑的元素对加减封闭，因为和的支撑包含在两支撑的并内。逐坐标乘法下，乘积的支撑包含在任一个因子的支撑内，故 $a$ 为理想。

**(b)** 给定 $n>0$ 和代表元 $(b_p)$，在 $p\nmid n$ 时取 $b'_p=n^{-1}b_p\in\mathbb F_p$，在 $p\mid n$ 时取 $b'_p=0$。于是差 $(nb'_p-b_p)$ 只可能在有限个 $p\mid n$ 上非零，故在商环中 $nb'=b$。若 $nd=0$，取 $d$ 的代表元 $(d_p)$，则除有限多个 $p$ 及 $p\mid n$ 外有 $nd_p=0$ 和 $d_p=0$，故 $d=0$。这也证明了唯一性。

素数无限，故恒等于 $1$ 的族无有限支撑，$B$ 非零。将上述结论应用于 $b=1$，知每个 $n\cdot1$（$n>0$）在 $B$ 中可逆。因而 $\mathbb Z\to B$ 的核为零，且

$$
\frac mn\longmapsto (m\cdot1)(n\cdot1)^{-1}
$$

给出 $\mathbb Q$ 到 $B$ 的保单位元嵌入。

---
