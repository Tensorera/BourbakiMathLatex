## 题面

**第 20 题**

设 $\mathcal{F}$ 是环 A 的左理想的一个拓扑化且幂等的集合。

**(a)** 假设 $\mathcal{F}$ 的每个理想都包含一个属于 $\mathcal{F}$ 的有限生成理想。设 M 是一个 A-模，$(\mathbf{N}_{\iota})_{\iota \in I}$ 是 M 的子模的一个右有向族，其并为 M。证明 $\mathbf{M}_{\mathcal{F}}$ 是它的子 $\mathbf{A}_{\mathcal{F}}$ -模 $(\mathbf{N}_{\iota})_{\mathcal{F}}$ 的并。特别地，对 A-模的每个族 $(\mathbf{M}_{\lambda})_{\lambda \in L}$ ，$\left( \bigoplus_{\lambda \in L} \mathbf{M}_{\lambda} \right)_{\mathcal{F}}$ 典范地同构于 $\bigoplus_{\lambda \in L} (\mathbf{M}_{\lambda})_{\mathcal{F}}$ 。

**(b)** 假设条件 (a) 成立，并且对每个满射的 A-模同态 $u \colon \mathbf{M} \to \mathbf{N}$ ，$u_{\mathcal{F}} \colon \mathbf{M}_{\mathcal{F}} \to \mathbf{N}_{\mathcal{F}}$ 是满射的。这时，典范映射 $\mathbf{A}_{\mathcal{F}} \otimes_{\mathbf{A}} \mathbf{M} \to \mathbf{M}_{\mathcal{F}}$ （由 $\mathbf{M}_{\mathcal{F}}$ 作为 $\mathbf{A}_{\mathcal{F}}$ -模的外规律所定义）是一个 $\mathbf{A}_{\mathcal{F}}$ -模同构（化为 $\mathbf{M}$ 是自由的情形）；环 $\mathbf{A}_{\mathcal{F}}$ 是平坦的左 A-模，而且左 $\mathbf{A}_{\mathcal{F}}$ -模与左 A-模 $\mathbf{M}$ ——使映射 $j_{\mathbf{M}} \colon \mathbf{M} \to \mathbf{M}_{\mathcal{F}}$ 为双射的——重合。

**(c)** 假设 A 是环的一个无穷积 $\biguplus_{i\in I}A_{i}$ ；用 $e_{i}$ 表示 $A_{i}$ 的单位元素，取 F 为 A 的包含双边理想 $a=\bigoplus_{i\in I}A_{i}$ 的左理想组成的集合（诸 $A_{i}$ 典范地等同于 A 的理想）。证明对每个左 A-模 M，$M_{F}$ 等同于积 $\prod_{i\in I}(e_{i}M)$ ，特别地 $A_{F}=A$ 。由此推出，对每个满射的 A-同态 $u: M\to N$ ，$u_{F}: M_{F}\to N_{F}$ 是满射的，但给出使 $j_{M}$ 不是双射的 A-模 M 的例子。

**(d)** 假设条件 (a) 成立并且 A 是交换的。证明若 M 是 F-可忽略的，则 $\mathbf{M}_{(\mathcal{F})}=0$ 。

## 解答

**(a)** 由练习 19(d)，$(N_\iota)_{\mathcal F}$ 嵌入 $M_{\mathcal F}$。又 $N_\iota/t(N_\iota)$ 是 $M/t(M)$ 的子模，它们的并为后者。任意 $M_{\mathcal F}$ 的类由 $\mathfrak m\to M/t(M)$ 表示。限制到 $\mathfrak m$ 中属于 $\mathcal F$ 的有限生成左理想 $\mathfrak n$，各个生成元之像同属某一 $N_\iota/t(N_\iota)$，故整个限制映射从该项取得。于是得到并的结论。对直和，用有限子直和组成的有向族，且本函子保持有限直和（由定义或加法性），即得无限直和公式。

**(b)** 令 $Q=A_{\mathcal F}$。典范映射 $\theta_M:Q\otimes_A M\to M_{\mathcal F}$ 送 $q\otimes x$ 到 $qj_M(x)$。它对 $M=A$ 是同构，因 (a) 对任意自由 $M$ 也是同构。取自由表示列 $F_1\to F_0\to M\to0$；两函子均右正合（局部化用题设与左正合性），比较余核即得 $\theta_M$ 同构。由局部化左正合，$Q\otimes_A-$ 正合，故 $Q$ 是平坦的**右** $A$-模。

非交换情形的“左 $A$-模平坦”不由此得到，且一般不成立。取后面第 22 题 (f) 的环 $A=B\oplus Bz$，$B=k[x_1,x_2,\ldots]$，$z^2=0$，$zb=\sigma(b)z$ 且 $\sigma(x_i)=x_{i+1}$，分母为 $x_i$ 的单项式。该题的 Ore 局部化满足此处两个假设，$Q=B'\oplus B'z$，$B'=k[x_i^{\pm1}:i\ge1]$。右理想 $I=zA$ 由 $A/(Bz)$ 右线性同构到 $I$（左乘 $z$）。因此 $I\otimes_A Q\simeq Q/(Bz)Q$。其中 $x_1^{-1}z$ 的类非零，因为 $(Bz)Q=k[x_1,x_i^{\pm1}:i\ge2]z$，却在 $I\otimes_A Q\to A\otimes_A Q=Q$ 下送到 $z(x_1^{-1}z)=0$，故左平坦性失败。

若 $j_M$ 双射，则通过它运输 $M_{\mathcal F}$ 的 $Q$-模结构。反之，先对 $Q$ 自身用练习 19(d) 及 $\theta_Q$ 得 $Q\otimes_A Q\simeq Q$，同构为乘法。于是对任意 $Q$-模 $M$，$Q\otimes_A M\simeq(Q\otimes_A Q)\otimes_Q M\simeq M$，乘法反同构是 $x\mapsto1\otimes x$，所以 $j_M$ 双射。

**(c)** $\mathfrak a$ 是该族的最小元素，且 $\mathfrak a^2=\mathfrak a$，故族拓扑化且幂等。$t(M)=\{x:\mathfrak a x=0\}$，所以 $e_i(M/t(M))=e_iM$。由最小开理想的存在，
$$
M_{\mathcal F}=\operatorname{Hom}_A(\mathfrak a,M/t(M))
\simeq \prod_i\operatorname{Hom}_A(Ae_i,M/t(M))
\simeq\prod_i e_iM.
$$
取 $M=A$ 时典范映射即坐标同构，故 $Q=A$。若 $M\to N$ 满射，每个 $e_iM\to e_iN$ 满射，坐标积仍满射。反例取无限多个非零环（例如同一域）的积，令 $M=A/\mathfrak a$；它非零而各 $e_iM=0$，所以 $j_M$ 不双射。

**(d)** 若 $f:\mathfrak m\to M$ 代表一类，先限制到一个有限生成的 $\mathfrak n\subseteq\mathfrak m$，$\mathfrak n\in\mathcal F$。各生成元的像有属于 $\mathcal F$ 的零化子；取有限交 $\mathfrak l$，它消去这些像。由交换性，$f(\mathfrak l\mathfrak n)=0$，而 $\mathfrak l\mathfrak n\in\mathcal F$（练习 18(b) 和幂等性），故所代表类为零。

---
