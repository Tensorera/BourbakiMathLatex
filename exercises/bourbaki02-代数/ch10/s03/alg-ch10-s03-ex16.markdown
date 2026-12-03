## 题面

a) 设 $0 \to \mathbf{M}' \to \mathbf{M} \to \mathbf{M}'' \to 0$ 为 A-模的一个正合列， $(\mathbf{P}', p')$ （相应地， $(\mathbf{P}'', p'')$ ）为 $\mathbf{M}'$ （相应地， $\mathbf{M}''$ ）的一个投射分解。证明存在一个投射分解 $(\mathbf{P}, p)$ （ $\mathbf{M}$ 的）以及一个交换图：

$$
\begin{array}{c} 0 \to \mathrm{P} ^ {\prime} \to \mathrm{P} \to \mathrm{P} ^ {\prime \prime} \to 0 \\ \downarrow^ {p ^ {\prime}} \quad \downarrow^ {p} \quad \downarrow^ {p ^ {\prime \prime}} \\ 0 \to \mathrm{M} ^ {\prime} \to \mathrm{M} \to \mathrm{M} ^ {\prime \prime} \to 0 \end{array}
$$

其中水平行是正合的。

b) 设 $0 \to \mathbf{N}' \to \mathbf{N} \to \mathbf{N}'' \to 0$ 为 A-模的第二个正合列， $(\mathbf{Q}, q)$ （相应地， $(\mathbf{Q}', q')$ ，相应地， $(\mathbf{Q}'', q'')$ ）为 $\mathbf{N}$ （相应地， $\mathbf{N}'$ ，相应地， $\mathbf{N}''$ ）的一个投射分解，从而存在一个具有正合行的交换图：

$$
\begin{array}{c}0 \rightarrow Q ^ {\prime} \rightarrow Q \rightarrow Q ^ {\prime \prime} \rightarrow 0\\\downarrow^ {q ^ {\prime}} \quad \downarrow^ {q} \quad \downarrow^ {q ^ {\prime \prime}}\\0 \rightarrow N ^ {\prime} \rightarrow N \rightarrow N ^ {\prime \prime} \rightarrow 0\end{array}
$$

另一方面，设：

$$
\begin{array}{c} 0 \to \mathrm{M} ^ {\prime} \to \mathrm{M} \to \mathrm{M} ^ {\prime \prime} \to 0 \\ \downarrow^ {u ^ {\prime}} \quad \downarrow^ {u} \quad \downarrow^ {u ^ {\prime \prime}} \\ 0 \to \mathrm{N} ^ {\prime} \to \mathrm{N} \to \mathrm{N} ^ {\prime \prime} \to 0. \end{array}
$$

它是正合列的一个交换图；设 $\tilde{u}':\mathbf{P}'\to\mathbf{Q}'$ 与 $\tilde{u}'':\mathbf{P}''\to\mathbf{Q}''$ 为复形的态射，使得 $u'\circ p'=q'\circ\tilde{u}'$ 与 $u''\circ p''=q''\circ\tilde{u}'$ 。证明存在一个态射 $\tilde{u}:\mathbf{P}\to\mathbf{Q}$ ，使得 $u\circ p=q\circ\tilde{u}$ ，并且下图：

$$
0 \rightarrow \mathrm{P} ^ {\prime} \rightarrow \mathrm{P} \rightarrow \mathrm{P} ^ {\prime \prime} \rightarrow 0\tag{*}
$$

$$
0 \rightarrow Q ^ {\prime} \rightarrow Q \rightarrow Q ^ {\prime \prime} \rightarrow 0
$$

是交换的。

c) 设 $\tilde{u}_{1}^{\prime}: \mathrm{P}^{\prime} \to \mathrm{Q}^{\prime}, \tilde{u}_{1}: \mathrm{P} \to \mathrm{Q}$ 与 $\tilde{u}_{1}^{\prime\prime}: \mathrm{P}^{\prime\prime} \to \mathrm{Q}^{\prime\prime}$ 为三个复形的态射，使得

$$
u ^ {\prime} \circ p ^ {\prime} = q ^ {\prime} \circ \tilde {u} _ {1} ^ {\prime}, u \circ p = q \circ \tilde {u} _ {1}, u ^ {\prime \prime} \circ p ^ {\prime \prime} = q ^ {\prime \prime} \circ \tilde {u} _ {1} ^ {\prime \prime}
$$

使图 (\*) 交换；设 $s'$ （相应地， $s''$ ）为连接 $\tilde{u}'$ 与 $\tilde{u}_{1}'$ （相应地， $\tilde{u}''$ 与 $\tilde{u}_{1}'$ ）的一个同伦。证明存在一个同伦 $s$ 连接 $\tilde{u}$ 与 $\tilde{u}_{1}$ ，使得该图：

$$
\begin{array}{c}0 \rightarrow \mathrm{P} ^ {\prime} \rightarrow \mathrm{P} \rightarrow \mathrm{P} ^ {\prime \prime} \rightarrow 0\\\downarrow s ^ {\prime} \quad \downarrow s \quad \downarrow s ^ {\prime \prime}\\0 \rightarrow \mathrm{Q} ^ {\prime} \rightarrow \mathrm{Q} \rightarrow \mathrm{Q} ^ {\prime \prime} \rightarrow 0\end{array}
$$

是交换的。

d) 陈述并证明关于内射分解的与 a)、b)、c) 相对应的结果。

## 解答

a) 逐次数用马蹄构造。把 $P''_0\to M''$ 提升到 $M$，与 $P'_0\to M'\to M$ 合为 $P'_0\oplus P''_0\to M$。三个满射的核仍构成短正合列，由蛇形引理。下一次把 $P''_1$ 到右核的满射提升到中核，与 $P'_1$ 的满射合并。反复操作，便得到所需正合图及 $P_n=P'_n\oplus P''_n$。

b) 各次数的复形短正合列可裂开，因为两套商项均投射。零次先任选与两端规定一致的矩阵，然后其增广偏差在 $N'$ 内，并在 $P'_0$ 上为零，故降到 $P''_0$。沿 $Q'_0\to N'$ 提升此偏差，减去它。一般地，已构造过低次部分后，在 $n$ 次先任选与两端一致的矩阵，其链条件的偏差降为 $P''_n\to Z_{n-1}(Q')$（在最低次用增广核）。沿 $d:Q'_n\to Z_{n-1}(Q')$ 提升偏差并修正。这就逐次构出 $\tilde u$。

c) 因逐项分裂，可先取一个次数 $+1$ 的分次映射 $t$，其中两端为给定同伦。则 $\tilde u_1-\tilde u-(dt+td)$ 是链映射，杀掉 $P'$，且取值于 $Q'$，因此降为 $P''\to Q'$。它在增广模上为零，所以由投射分解比较定理存在零同伦。将此同伦经 $P\to P''$ 和 $Q'\to Q$ 合成，加到 $t$，即为所求。

d) 对右分解，取 $I^n=I'^n\oplus I''^n$。把到 $I'^0$ 的首个包含从 $M'$ 延拓到 $M$，与 $M\to M''\to I''^0$ 合并成单射，再用蛇形引理在三个余核上重复。任意所给两端链映射可延拓到中间，使短正合图及原模上的图交换；逐次分裂后，将偏差分解为从源商项到目标首项的映射，利用目标首项的内射性，从源边界延拓到源的下一整项。给定两端的同伦亦可延拓到中间：先任取分次扩展，剩余差降为源商复形到目标首复形的零增广映射，再用内射分解的比较定理补上零同伦。这些正是 a)、b)、c) 的箭头反向构造。

---
