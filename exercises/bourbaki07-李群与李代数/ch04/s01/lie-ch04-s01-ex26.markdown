## 题面

**第 26 题**

设 $(W, S)$ 为 Coxeter 系统，且 S 有限。对 W 的任意子集 H，以 $\mathrm{H}(t)$ 表示由下式定义的整系数形式幂级数

$$
\mathrm{H} (t) = \sum_ {w \in \mathrm{H}} t ^ {l (w)}.
$$

**a)** 假设 $\operatorname{Card}(S) = 2$。证明

$$
\mathrm{W} (t) = \left(1 + t - t ^ {m} - t ^ {m + 1}\right) / (1 - t) \quad \text { if   } \mathrm{W} \text {   is   of   finite   order   } 2 m,
$$

$$
\mathrm{W} (t) = (1 + t) / (1 - t) \quad \text { if   } \mathrm{W} \text {   is   infinite. }
$$

**b)** 假设 W 是有限的。令 $w_0$ 为 W 中长度最大的元素（习题 22），并令 $m = l(w_0)$。证明

$$
\mathrm{W} (t) = t ^ {m} \mathrm{W} (t ^ {- 1})
$$

（使用习题 22）。

**c)** 设 X 是 S 的一个子集。以 $A_{X}$ 表示 W 的 $(X,\varnothing)$ -约化元素的集合（习题 3），以 $W_{X}$ 表示由 X 生成的 W 的子群。我们知道（习题 3），元素 $w \in W$ 属于 $A_{X}$，当且仅当 $l(xw) = l(w) + 1$ 对所有 $x \in X$ 成立；W 的每个元素 $w \in W$ 都能唯一地写成 w = uv 的形式，其中 $u \in W_{X}$、$v \in A_{X}$，且此时 $l(w) = l(u) + l(v)$。推出公式

$$
\mathrm{W} (t) = \mathrm{W} _ {\mathrm{X}} (t). \mathrm{A} _ {\mathrm{X}} (t).
$$

$d$）沿用上述记号，以 $B_{X}$ 表示这样的 $w\in A_X$，使得 $l(sw) = l(w) - 1$ 对所有 $s\in S - X$ 成立。证明

$$
A _ {X} (t) = \sum_ {X \subset Y \subset S} B _ {Y} (t).
$$

推出

$$
\mathrm{B} _ {\mathrm{X}} (t) = \sum_ {\mathrm{X} \subset \mathrm{Y} \subset \mathrm{S}} \varepsilon (\mathrm{Y} - \mathrm{X}) \mathrm{A} _ {\mathrm{Y}} (t) \quad \text { with } \quad \varepsilon (\mathrm{Z}) = (- 1) ^ {\operatorname{Card} (\mathrm{Z})}
$$

（使用习题 25）。

**e)** 假设 W 是有限的，并按 b) 定义 m 和 $w_{0}$。证明 $B_{\varnothing} = \{w_{0}\}$，且

$$
t ^ {m} = \sum_ {\mathrm{Y} \subset \mathrm{S}} \varepsilon (\mathrm{Y}) \frac {\mathrm{W} (t)}{\mathrm{W} _ {\mathrm{Y}} (t)}
$$

（使用 c) 和 d)）。

**f)** 假设 W 是无限的。证明 $B_{\varnothing} = \varnothing$，且

$$
0 = \sum_ {Y \subset S} \frac {\varepsilon (Y)}{W _ {Y} (t)}.
$$

$g$）证明形式幂级数 $W(t)$ 是 $t$ 的有理函数（使用 $f$）并对 $\operatorname{Card}(\mathbf{S})$ 作归纳。证明此有理函数在 $t$ 为单位根时恒为零，并且 $1 / W(\infty)$ 是整数。证明 $\frac{1}{W(t^{-1})} \in \mathbf{Z}[[t]]$。

## 解答

**a)** 秩二的非平凡元以两种交替词表示；有限 $2m$ 阶时，各长度 $1,\ldots,m-1$ 有两元，长度 $m$ 有一元；无限时每个正长度有两元。等比求和即得两式。

**b)** 右乘 $w_0$ 为双射，并将长度 $k$ 送到 $m-k$，故多项式互反。

**c)** 抛物陪集的唯一长度可加分解给 $W(t)=W_X(t)A_X(t)$，逐系数成立。

**d)** 每个 $w$ 有唯一增长度指标集 $Y=\{s:\ell(sw)>\ell(w)\}$。$w\in A_X$ 等价于 $X\subset Y$，且此时 $w\in B_Y$。按 $Y$ 分拆再用习题 25 的布尔反演即得两式。

**e)、f)** $B_\varnothing$ 的元素恰有所有简单左降阶元。由习题 22(b)，有限时仅为 $w_0$，无限时没有。将 $X=\varnothing$ 代入 d) 并用 c)，得到这两式。

**g)** 无限时 f) 的 $Y=S$ 项系数为 $\pm1$，按秩归纳即可由真子群的有理增长函数得 $W(t)$ 有理。进一步对每个 $Y\subset S$ 将 e)、f) 写为
$$
\sum_{Z\subset Y}(-1)^{|Z|}/W_Z(t)
=\begin{cases}1/W_Y(t^{-1}),&W_Y\text{ 有限},\\0,&W_Y\text{ 无限}.\end{cases}
$$
乘 $(-1)^{|Y|}$ 后对 $Y$ 求和，交换求和并用布尔抵消，得到
$$
\frac1{W_S(t^{-1})}=\sum_{Y:\,W_Y\text{ 有限}}\frac{(-1)^{|Y|}}{W_Y(t)}.
$$
每个有限增长多项式常数项为 $1$，故右侧属于 $\mathbf Z[[t]]$，其常数项即 $1/W_S(\infty)$，是整数。有限 Coxeter 群增长多项式为各因子 $1+t+\cdots+t^{d_i-1}$ 的乘积（有限反射群的度数公式，见下一章 §6 的不变量与长度公式）。因此在 $t$ 及 $t^{-1}$ 中代入后，右侧有限极点只可能为单位根。由互反式，$W_S$ 的有限零点只可能为单位根；$t=0$ 不是零点。原题“当 $t$ 为单位根时恒为零”方向颠倒，例如 $A_1$ 的 $W(1)=2$。

---
