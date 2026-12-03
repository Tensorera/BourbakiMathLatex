## 题面

设 a 是 A 的一个双边理想。设 M 是一个 A-模，使得 $\operatorname{Tor}_1^A (\mathbf{A} / \mathfrak{a},\mathbf{M}) = 0$ 并且该 $(\mathbf{A} / \mathfrak{a})$ -模 $\mathbf{M} / \mathfrak{a}\mathbf{M}$ 是投射的。

a) 假设 M 是有限表示的，且 a 包含在 A 的根中，或者 a 是幂零的。证明 M 是投射的（使用 VIII，§ 8，n° 3，推论 3）。

b) 假设 M 是有限生成的，且有 $\bigcap \mathfrak{a}^n = 0$，并且 (A/a)-模 M/aM 是自由的。证明

A-模 M 是自由的。

c) 给出一个局部环 A、其极大理想 m，以及一个有限生成的 A-模 M 的例子，使得 M 不是平坦的，且满足 $\operatorname{Tor}_{1}^{A}(A/m, M) = 0$ 。

## 解答

记 $\bar U=U/IU$，其中 $I=\mathfrak a$。若 $0\to R\to F\to M\to0$ 且 $F$ 投射，则题设的 Tor 消失给出正合列 $0\to\bar R\to\bar F\to\bar M\to0$，它由 $\bar M$ 的投射性而分裂。

**(a) 幂零情形。** 取自由满射 $F\to M$。在 $\bar F$ 上取投射到 $\bar M$ 的幂等元。$\operatorname{End}_A(F)\to\operatorname{End}_{A/I}(\bar F)$ 满射，因为可以逐个提升自由基的像，其核由像落在 $IF$ 的映射组成。核的 $n$ 次幂的像落在 $I^nF$，故核幂零。模幂零理想的幂等元可提升，得到 $F$ 的投射直因子 $Q$，且 $\bar Q\simeq\bar M$。复合 $Q\to F\to M$ 的余核 $D$ 满足 $D=ID$，由幂零性为零。其核 $K$ 满足 $\bar K=0$（对该满射使用题设的 Tor 消失及 $\bar Q\simeq\bar M$），同理 $K=0$。于是 $M\simeq Q$。

若 $I\subseteq\operatorname{Jac}(A)$ 且 $M$ 有限表示，当 $A$ 交换或左诺特时，取有限自由 $F$、有限生成的 $R$。把约化后裂开的收缩提升为 $h:F\to R$。设 $i:R\to F$ 为包含，则 $hi$ 模 $I$ 是恒等，由 Nakayama 引理是满射。交换环上的有限生成模（由行列式技巧），或诺特模（考察迭代核的增链）的满射自同态是同构。故 $(hi)^{-1}h$ 是 $i$ 的收缩。

原题一般非交换 Jacobson 根基的表述有反例。Gerasimov–Sakhaev 构造了带有限生成非投射平坦模的半局部环；该模约化到半单的 $A/J$ 后当然投射。Mohammed–Sandomierski 的定理 4.1 中，条件 (2) 正是「有限生成模的短正合列 $0\to R\to F\to M\to0$，若 $F$ 投射且模 $J$ 后分裂正合，则 $M$ 投射」。该定理的 $(2)\Rightarrow(5)$ 与证明 $(5)\Rightarrow(1)$ 中的论证一起推出，若此条件成立，每个模 $J$ 后投射的有限生成平坦模都是投射。因此上述半局部环存在违反 (2) 的这样的列。这里 $F$ 有限生成投射且 $R$ 有限生成，故 $M$ 有限表示；模 $J$ 后左端仍单射恰给出 $\operatorname{Tor}_1^A(A/J,M)=0$。取 $I=J$ 即反驳未经限制的结论。[Gerasimov–Sakhaev 的构造](https://www.mathnet.ru/eng/smj6925)；[Mohammed–Sandomierski，定理 4.1](https://doi.org/10.1016/0021-8693(89)90284-6)。

**(b)** 按题面，取 $A=\mathbb Z$、$I=2\mathbb Z$、$M=\mathbb Z\oplus\mathbb Z/3\mathbb Z$。乘以 $2$ 在 $M$ 上是单射，故所要求的 Tor 为零。又 $\bigcap_n 2^n\mathbb Z=0$，且 $\bar M$ 自由秩一，而 $M$ 含挠元。若另加 $I\subseteq\operatorname{Jac}(A)$，提升 $\bar M$ 的有限基，得到有限自由模 $F\to M$，由 Nakayama 引理是满射。其核 $R$ 满足 $R/IR=0$，因为模 $I$ 的映射是同构且 Tor 为零。于是 $R\subseteq\bigcap_n I^nF=0$，这时结论成立。

**(c)** 取域 $k$，在半群环 $k[t^q:q\in\mathbb Q_{\ge0}]$ 的极大理想 $(t^q:q>0)$ 处局部化为 $A$，记其极大理想为 $\mathfrak m$。每个正幂生成元 $t^q$ 都是 $t^{q/2}$ 的平方，故 $\mathfrak m^2=\mathfrak m$。取循环模 $M=A/\mathfrak m$，则 $\operatorname{Tor}_1^A(M,M)=\mathfrak m/\mathfrak m^2=0$。但在整环 $A$ 上乘以 $t$ 是单射，张量 $M$ 后成为 $M$ 上的零映射，因此 $M$ 非平坦。

---
