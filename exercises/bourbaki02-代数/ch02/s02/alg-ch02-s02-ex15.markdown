## 题面

¶ 一个 A-模同态 $u: \mathbf{E} \to \mathbf{F}$ 称为本性的，如果它是单射的，并且对于每个子模 $\mathbf{P} \neq \{0\}$ （ $\mathbf{F}$ 的）， $u^{-1}(\mathbf{P}) \neq \{0\}$ ；只需该条件对每个单生成子模 $\mathbf{P} \neq \{0\}$ （ $\mathbf{F}$ 的）成立即可。若 $\mathbf{E}$ 是 $\mathbf{F}$ 的子模，则称 $\mathbf{F}$ 为 $\mathbf{E}$ 的本性扩张，如果典范单射 $\mathbf{E} \to \mathbf{F}$ 是本性的。

(a) 设 $u: \mathbf{E} \to \mathbf{F}$ , $v: \mathbf{F} \to \mathbf{G}$ 是两个 A-模的 A-同态。如果 $u$ 和 $v$ 都是本性的，则 $v \circ u$ 也是本性的。反之，若 $v \circ u$ 是本性的且 $v$ 是单射，则 $u$ 和 $v$ 都是本性的。

(b) 设 E 是 A-模 F 的一个子模，并设 $(\mathbf{F}_{\lambda})_{\lambda \in L}$ 是 F 的一族子模，包含 E 且其并集为 F。证明：若每个 $F_{\lambda}$ 都是 E 的本性扩张，则 F 也是。

(c) 设 $(u_{\lambda})_{\lambda \in L}$ 是一族本性同态 $u_{\lambda} \colon \mathbf{E}_{\lambda} \to \mathbf{F}_{\lambda}$ 。证明同态 $\bigoplus_{\lambda \in L} u_{\lambda} \colon \bigoplus_{\lambda \in L} \mathbf{E}_{\lambda} \to \bigoplus_{\lambda \in L} \mathbf{F}_{\lambda}$ 是本性的。（先就 $L$ 只有两个元素的情形证明，然后使用 (b)。）

(d) $\mathbf{Z}$ -模 $\mathbf{Q}$ 是 $\mathbf{Z}$ 的一个本性扩张，但乘积 $\mathbf{Q}^{\mathrm{N}}$ 不是 $\mathbf{Z}^{\mathrm{N}}$ 的本性扩张。

(e) 设 E 是模 F 的一个子模。证明存在一个子模

F 的一个子模 Q，使得 $Q \cap E = \{0\}$ ，并且典范同态 $F \to F/Q$ 在 E 上的限制是本性的。

## 解答

只需检验非零循环子模，因为每个非零子模都含有这样的子模。以下将本性单射视为包含。

**(a)** 若 $E\subseteq F\subseteq G$ 的两个包含都本性，则任一非零子模 $P$ 的交 $P\cap F$ 非零，进而 $P\cap E$ 非零。反向若 $E$ 在 $G$ 中本性，则任何非零子模都与 $E$ 相交，故也与 $F$ 相交。特别对 $F$ 的非零子模亦成立。

**(b)** 任取 $0\ne x\in F$，取一个含 $x$ 的 $F_\lambda$。其中的循环子模 $Ax$ 非零，必与 $E$ 非零相交。

**(c)** 对两个分量，给定非零 $(x,y)$。若 $x=0$，直接用 $E_2$ 的本性。否则先乘 $a$ 使 $ax\in E_1$ 非零。若 $ay\in E_2$ 已完成，否则再乘 $b$ 使 $bay\in E_2$ 非零，此时 $bax$ 仍属于 $E_1$。归纳得有限直和的结论。任意直和中的元素只有有限支撑，故一般情形也成立。

**(d)** 每个非零有理数有非零整数倍属于 $\mathbb Z$。但 $(2^{-n})_{n\ge1}$ 生成的非零子模与 $\mathbb Z^{\mathbb N}$ 交零，因为任何非零整数倍总有非整数坐标。

**(e)** 由 Zorn 引理取与 $E$ 交为零的极大子模 $Q$，链并仍满足条件。商映射在 $E$ 上单射。如果 $F/Q$ 有非零子模与 $E$ 的像交零，逆像便严格包含 $Q$ 且仍与 $E$ 交零，矛盾。

---
