## 题面

设 E 是一个有序集，并设 $\mathbf{R}_{0}(\mathbf{E}) = \mathbf{R}(\mathbf{E}) - \{\phi\}$ （练习 22）。对每个 $x \in E$ ，让 $r(x)$ 表示其中区间 $[x, \rightarrow[$ （这是一个开集）是共尾的唯一正则开集。如此定义的映射 r 称为 E 到 $\mathbf{R}_{0}(\mathbf{E})$ 的典范映射。赋予 $\mathbf{R}_{0}(\mathbf{E})$ 与包含关系相反的序关系。

(a) 证明映射 $r$ 是递增的，并且 $r(\mathbf{E})$ 在 $\mathbf{R}_0(\mathbf{E})$ 中是共尾的。

(b) 一个有序集 E 被称为反定向的，如果典范映射 $r: \mathbf{E} \to \mathbb{R}_{0}(\mathbf{E})$ 是单射。为此，必要且充分的条件是以下两个条件成立：

(I) 如果 $x$ 和 $y$ 是 $\mathbf{E}$ 中满足 $x < y$ 的两个元素，则存在 $z \in \mathbf{E}$ 使得 $x < z$ ，并且使得区间 $[y, \rightarrow[$ 和 $[z, \rightarrow[$ 不相交。

(II) 如果 $x$ 和 $y$ 是 $\mathbf{E}$ 的两个不可比较元素，则要么存在 $x' \geqslant x$ 使得区间 $[x', \rightarrow[$ 和 $[y, \rightarrow[$ 不相交，要么存在 $y' \geqslant y$ 使得区间 $[x, \rightarrow[$ 和 $[y', \rightarrow[$ 不相交。

(c) 证明：对于每个有序集 E， $R_{0}(E)$ 是反定向的，并且从 $R_{0}(E)$ 到 $R_{0}(R_{0}(E))$ 中的典范映射是双射（使用练习 22 (a)）。

## 解答

延用习题 22 的正则化记号 $r(U)$，题中的 $r(x)=r(\uparrow x)$。等价地，$z\in r(x)$ 当且仅当每个 $z'\ge z$ 都与 $x$ 有共同上界。

**(a)** 若 $x\le y$，则 $\uparrow y\subseteq\uparrow x$，故 $r(y)\subseteq r(x)$，即在反包含序下映射递增。任一非空正则开集 $U$ 取 $x\in U$，有 $\uparrow x\subseteq U$，于是 $r(x)\subseteq U$。这说明像共尾。

**(b)** $r(x)\subseteq r(y)$ 等价于 $x\in r(y)$：正向因为 $x\in r(x)$；反向因为 $r(y)$ 正则且上闭，包含 $\uparrow x$，故包含其正则化。因此 $r(x)\not\subseteq r(y)$ 当且仅当存在 $x'\ge x$，使 $x',y$ 无共同上界。若 $x<y$，已经有 $r(y)\subseteq r(x)$，所以二者不同等价于存在这类 $x'$，且 $x'\ne x$ 因为 $x,y$ 自身有共同上界。得到 (I)。若 $x,y$ 不可比，二者的像不同即至少有一个方向的包含失败，得到 (II)。这两类穷尽不同的元素对，故等价于单射。

**(c)** 令 $\mathcal B=R(E)$，按通常包含序为完备 Boolean 格。$R_0(E)$ 是 $\mathcal B$ 去掉零元后取反序。它的上集 $U$ 作为 $\mathcal B\setminus\{0\}$ 的子集是向下闭的。设 $s=\bigvee U$，则其正则化恰为
$$
\{b\in\mathcal B:0<b\le s\}.
$$
若 $0<c\le b\le s$，由完备 Boolean 格的无限分配律，$c=\bigvee_{u\in U}(c\wedge u)$，所以某个 $c\wedge u$ 非零，且属于 $U$，在反序下位于 $c$ 上方。若 $b\nleq s$，则 $c=b\wedge s^*>0$，$c$ 之下没有 $U$ 的元素，故 $b$ 不在正则化。于是每个非空正则开集恰是某个 $s>0$ 的主上集（反序），且由其最大 Boolean 元唯一确定。题中的典范映射因此就是 $s\mapsto\{0<b\le s\}$，为双射，特别地 $R_0(E)$ 反有向。$E$ 为空时两边均为空，也成立。

---
