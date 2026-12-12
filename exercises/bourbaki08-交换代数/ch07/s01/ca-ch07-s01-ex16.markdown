## 题面

**第 16 题**

设 $A = \bigoplus_{n \in Z} A_n$ 为分次 Krull 整环。令 $\mathrm{D}_g(\mathrm{A})$（分别为 $\mathrm{F}_g(\mathrm{A})$）表示由分次整除性理想的除子（分别由除子 $\operatorname{div}(a)$，其中 a 是 A 中的齐次元）生成的群；记 $\mathrm{C}_g(\mathrm{A}) = \mathrm{D}_g(\mathrm{A}) / \mathrm{F}_g(\mathrm{A})$ 。令 S 为 A 中的齐次元 $\neq 0$ 组成的乘性子集。

**(a)** 证明 A 中每个与 S 相交的高度为 1 的素理想都是分次的（使用第三章 § 1 第 4 节命题 5）。

**(b)** 令 $\mathbf{B} = \mathbf{S}^{-1}\mathbf{A}$ ，这是一个分次环（第二章 § 2 第 9 节）；写成 $\mathbf{B} = \bigoplus_{n\in \mathbf{Z}}\mathbf{B}_n$ ；证明 $\mathbf{B}_0$ 是域，并且若 $\mathbf{A}\neq \mathbf{A}_0$ ，则 $\mathbf{B}$ 同构于环 $\mathbf{B}_0[\mathbf{X},\mathbf{X}^{-1}]$ ，其元素为 $\mathrm{P}(\mathbf{X}) / \mathbf{X}^k$ 形式的有理函数，其中 $\mathrm{P}(\mathbf{X})\in \mathrm{B}_0[\mathbf{X}]$ 。

**(c)** 证明 $C_{g}(A)$ 与 $C(A)$ 典范同构（使用 (a)、(b) 以及第 10 节的公式 (5)）。

## 解答

**(a)** 设高度一素理想 $\mathfrak p$ 含一个非零齐次元 $a$。令 $\mathfrak p_{\mathrm h}$ 由 $\mathfrak p$ 的所有齐次元生成。它为素理想：在商分次环中，非零齐次元的积不为零（由 $\mathfrak p$ 的素性），于是任意两个非零元的最低非零次数分量的积也不为零。因此 $0\ne(a)\subseteq\mathfrak p_{\mathrm h}\subseteq\mathfrak p$，由高度一知 $\mathfrak p_{\mathrm h}=\mathfrak p$。反向地，任何非零分次素理想当然遇到 $S$。

**(b)** $B$ 的非零齐次元全可逆，所以 $B_0$ 为域，每个非零次数分量在 $B_0$ 上为一维，且出现的次数组成 $\mathbb Z$ 的一个子群。若 $A\ne A_0$，该子群为 $q\mathbb Z$、$q>0$。取 $0\ne x\in B_q$，则 $x^n$ 张成 $B_{nq}$。不同 $n$ 对应不同次数，故这些幂线性无关，得到
$B=B_0[x,x^{-1}]\simeq B_0[X,X^{-1}]$。若分次平凡，则 $B=B_0=\operatorname{Frac}A$。

**(c)** 若非零分次整除性理想含 $s\in S$，它在所有与 $S$ 不交的高度一处均为单位理想，故其除子的支集只由与 $S$ 相交的高度一素理想组成。由 (a)，这些素理想自身都分次、除性，因而 $\mathrm D_g(A)$ 正是它们生成的自由群。由 (b)，$B$ 为唯一分解整环。局部化类群定理于是给出 $\mathrm D_g(A)\to C(A)$ 满射。其核是支集限于这些素理想的主除子 $\operatorname{div}(f)$，等价于 $f$ 在 $B$ 中可逆。$B$ 的单位都是齐次的（在 Laurent 多项式环中是常数乘单项式，平凡情形也成立）；任一齐次元在 $B$ 中可写为两个 $A$ 的非零齐次元之商。因此这些主除子恰为 $\mathrm F_g(A)$，由此得到典则同构。

---
