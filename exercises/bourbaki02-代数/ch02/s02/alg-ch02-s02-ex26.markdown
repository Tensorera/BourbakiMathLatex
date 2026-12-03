## 题面

对于每个 Z-模 G 和每个整数 n > 0，令 $_{n}G$ 表示 G 的自同态 $x \mapsto nx$ 的核。若 $0 \to G' \to G \to G'' \to 0$ 是正合序列，定义典范同态 $d:_{n}G'' \to G'/nG'$ 使得序列

$$
0 \longrightarrow_ {n} G ^ {\prime} \longrightarrow_ {n} G ^ {\prime \prime} \stackrel {d} {\longrightarrow} G ^ {\prime} / n G ^ {\prime} \longrightarrow G / n G \longrightarrow G ^ {\prime \prime} / n G ^ {\prime \prime} \longrightarrow 0
$$

正合。若 $_n\mathrm{G}$ 和 $\mathrm{G} / n\mathrm{G}$ 是有限的，我们记

$$
h _ {n} (\mathrm{G}) = \operatorname{Card} (\mathrm{G} / n \mathrm{G}) - \operatorname{Card} (_ {n} \mathrm{G});
$$

则证明 $_{n}G'$ , $_{n}G''$ , $G'/nG'$ , $G''/nG''$ 是有限的，并且

$$
h _ {n} (\mathrm{G}) = h _ {n} \left(\mathrm{G} ^ {\prime}\right) + h _ {n} \left(\mathrm{G} ^ {\prime \prime}\right).
$$

## 解答

记 $T(H)$ 为 $H$ 的乘 $n$ 核，$C(H)=H/nH$。把 $G'$ 视为 $G$ 的子群。对 $y\in T(G'')$，选其在 $G$ 中的代表 $x$，则 $nx\in G'$。定义 $d(y)=nx+nG'$。改变代表只会加上 $nG'$ 中的元素，故此式良定义且为同态。题面前半段漏了 $T(G)$。例如 $G'=0$、$G=G''=\mathbb Z/n\mathbb Z$（$n>1$）时，题面中 $d$ 的前一项为零，而 $\ker d$ 为全群。

正确的正合序列是
$$
0\to T(G')\to T(G)\to T(G'')\xrightarrow{d}
C(G')\to C(G)\to C(G'')\to0.
$$
在 $T(G'')$ 处，$d(y)=0$ 等价于可从代表中减去某个 $x'\in G'$，使新的代表被 $n$ 消去。在 $C(G')$ 处，落入核的类由 $G'\cap nG$ 的元素给出，正是 $d$ 的像。在 $C(G)$ 处，若 $x$ 的像在 $nG''$ 中，减去某个提升的 $n$ 倍即可进入 $G'$。其余各处的正合性由原短正合列直接给出。

所断言的有限性也不成立。对 $n>1$ 取
$$
0\longrightarrow\mathbb Z^{(\mathbb N)}
\longrightarrow\mathbb Q^{(\mathbb N)}
\longrightarrow(\mathbb Q/\mathbb Z)^{(\mathbb N)}
\longrightarrow0.
$$
$T(G),C(G)$ 都为零，但 $C(G')$ 与 $T(G'')$ 都无限。即使六群皆有限，基数之差也不可加。例如在分裂序列中取 $G=\mathbb Z^2$、$G'=G''=\mathbb Z$ 及 $n=2$，三项差值分别为 $3,1,1$。六群皆有限时，由上述正合列逐项计算像和核的阶，得到正确的乘法恒等式
$$
\frac{|C(G)|}{|T(G)|}
=\frac{|C(G')|}{|T(G')|}\,\frac{|C(G'')|}{|T(G'')|}.
$$
对这三个比值取对数即可得可加公式。

---
