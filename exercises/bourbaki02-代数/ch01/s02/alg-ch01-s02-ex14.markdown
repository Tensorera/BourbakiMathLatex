## 题面

¶ 对于有限集合 E 上的一个结合律，存在形如 aE 的极小子集（即按包含序排列的、具有这种形式的 E 的子集族中的极小元素）。

(a) 若 M = aE 是极小的，则对所有 $x \in M$ 有 xM = xE = M；在由 E 上的律诱导的律下，M 是一个左半群（习题 11），其中每个左平移都是双射的（参见习题 13）。

(b) 若 $\mathbf{M} = a\mathbf{E}$ 与 $\mathbf{M}' = a'\mathbf{E}$ 是极小的且互不相同，则 $\mathbf{M} \cap \mathbf{M}' = \varnothing$ ；对所有 $b \in \mathbf{M}$ ，映射 $x' \mapsto bx'$ （从 $\mathbf{M}'$ 到 $\mathbf{M}$ 中）是 $\mathbf{M}'$ 到 $\mathbf{M}$ 上的一个双射映射。由此推出，存在幂等元 $u' \in \mathbf{M}'$ 使得 $bu' = b$ ，以及幂等元 $u \in \mathbf{M}$ 使得 $uu' = u$ （取 $u$ 为满足 $bu = b$ 的幂等元）。证明 $u'u = u'$ （考察 $uu'u$ ），且每个 $y' \in \mathbf{M}'$ 若满足 $y'u = y'$ 便属于 $\mathbf{M}'u'$ 。

(c) 证明映射 $x' \mapsto ux'$ （从 $M'u'$ 到 $M$ 中）是 $M'u'$ 到 $Mu$ 上的一个同构；由此推出 $M$ 与 $M'$ 是同构的左半群。

(d) 设 $M_{i}$ ( $1 \leqslant i \leqslant r$ ) 是形如 aE 的各不相同的极小子集：由 (b) 推出，每个左半群 $M_{i}$ 的幂等元可以排成一个序列 $(u_{ij})$ ( $1 \leqslant j \leqslant s$ )，使得对所有 i、j、k 有 $u_{ij}u_{kj} = u_{ij}$ 。若 K 是诸 $M_{i}$ 的并集，证明 $Eu_{ij} \subset K$ （注意，对所有 $x \in E$ ， $xu_{ij}E$ 是形如 aE 的极小子集）；由此推出 $Eu_{ij}$ 是诸 $u_{kj}Eu_{kj}$ （ $1 \leqslant k \leqslant r$ ）的并集（证明 $(\mathrm{Eu}_{ij}) \cap \mathbf{M}_{k} = u_{kj}\mathrm{Eu}_{kj}$ ），且 $Eu_{ij}E = K$ 。最后证明，形如 Eb 的每个极小子集都与这 s 个集合 $Eu_{ij}$ 之一相同（注意，利用 (a)， $Ebu_{ij}b = Eb$ ，并由此推出 $Eb \subset K$ ）。

## 解答

这里假设 $E$ 非空，因而有限集合族 $\{aE:a\in E\}$ 非空，有按包含关系极小的元素。每个 $aE$ 都是右理想，即 $(aE)E\subseteq aE$。

**(a)** 若 $M=aE$ 极小且 $x\in M$，则 $xE\subseteq M$、$xM=(xa)E\subseteq M$。两者均为所考察的非空主右理想，所以等于 $M$。因此 $M$ 稳定，且 $x$ 在 $M$ 上的左平移满射。因 $M$ 有限，左平移双射，故 $M$ 是题给意义下的左半群。

**(b)** 若 $x\in M\cap M'$，则 $xE=M=M'$，故不同的极小主右理想互不相交。对 $b\in M$，有 $bM'=(ba')E\subseteq M$，由极小性得 $bM'=M$。交换 $M,M'$ 可得到反向满射，故两者大小相同，$x'\mapsto bx'$ 为双射。

令 $u'\in M'$ 为唯一满足 $bu'=b$ 的元素，则 $bu'^2=b$ 说明 $u'^2=u'$。同理令 $u\in M$ 为唯一满足 $bu=b$ 的元素，$u$ 也幂等。因 $uu'\in M$ 且 $b(uu')=b$，有 $uu'=u$。又 $u'u\in M'$ 且 $b(u'u)=b$，故 $u'u=u'$。若 $y'u=y'$，则 $y'u'=(y'u)u'=y'(uu')=y'u=y'$。因此 $y'$ 属于 $M'u'$。

**(c)** 对 $x'\in M'u'$，有 $x'u=x'(u'u)=x'$，所以 $(ux')u=ux'$，像落在 $Mu$。反之对 $x\in Mu$，有 $xu'=x$，故 $(u'x)u'=u'x$。映射 $x\mapsto u'x$ 与 $x'\mapsto ux'$ 互逆，因为 $uu'=u$、$u'u=u'$，而 $u,u'$ 分别在 $M,M'$ 上是左单位元。并且

$$
(ux')(uy')=u(x'u)y'=ux'y',
$$

故这是同构。

由 (a) 和习题 13，$M$ 是各个群 $Mv$ 的不交并，其中 $v$ 遍历 $M$ 的幂等元。固定 $G=Mu$。每个 $x\in Mv$ 唯一写成 $gv$，其中 $g=xu\in G$，因为 $(xu)v=x(uv)=xv=x$。又 $(gv)u=g$。于是 $M$ 可写成 $G\times I$，其中 $I$ 是幂等元集合，乘法为 $(g,v)(h,w)=(gh,w)$，这由 $vh=h$ 得到。同理 $M'$ 可由 $M'u'$ 和其幂等元集合描述。同一理想中的每个群 $Mv$ 由习题 11(b) 都与 $G$ 同构，故 $|I|=|M|/|G|$。$M'$ 同理。由 (b) 的等势及刚证明的群同构，两边幂等元集合大小相同，从而 $M$ 与 $M'$ 同构。

**(d)** 在 $K$ 的幂等元中令 $v$ 与 $w$ 对应，若 $vw=v$。这在同一 $M_i$ 中仅在 $v=w$ 时成立。在不同的行中，由 (b) 可知给定 $v$ 与目标行 $M_k$，存在唯一这样的 $w\in M_k$，且 $wv=w$。又若 $vw=v$、$wz=w$，则 $vz=(vw)z=v(wz)=v$。故这是等价关系，每个等价类在每个 $M_i$ 中恰有一个代表。用 $j$ 枚举这些等价类，就得到所需的 $u_{ij}$。

固定 $u=u_{ij}$。对任意 $x\in E$，$(xu)E=xM_i$。若 $y=xz\in xM_i$ 且 $z\in M_i$，则 $yE=x(zE)=xM_i$。这说明 $(xu)E$ 是极小主右理想。又 $(xu)u=xu$，所以 $xu\in (xu)E$，从而 $Eu\subseteq K$。令 $v=u_{kj}$，则 $uv=u$、$vu=v$，故对 $y\in M_k$，$yu=y$ 当且仅当 $yv=y$。这表明

$$
(Eu)\cap M_k=M_kv=vEv.
$$

因此 $Eu$ 正是这些 $vEv$ 的并。$K$ 为右理想，故 $EuE\subseteq K$。反过来，每个 $v$ 满足 $vu=v$，于是 $M_k=vE\subseteq EuE$，得 $EuE=K$。

最后，设 $Eb$ 是极小主左理想。$E(bub)\subseteq Eb$，因 $bu\in K$ 且 $K$ 是右理想，$bub\in K$。$K$ 也是左理想，因为对每个 $x\in E$ 和每个 $M_i=u_{ij}E$，上面已证明 $xM_i$ 是极小主右理想。所以 $E(bub)\subseteq K$。由极小性 $Eb=E(bub)\subseteq K$。取 $y\in Eb$，则 $y$ 落在某个 $M_k$，且属于该行的一个群 $M_kv$，其中 $v=u_{kj}$。令 $y'$ 为其在该群中的逆，有 $yv=y$ 和 $y'y=v$，故 $Ey=Ev$。再用 $Eb$ 极小得 $Eb=Ev$。

对固定的 $j$，各行的 $Eu_{ij}$ 相等，因为 $u_{ij}u_{kj}=u_{ij}$ 且 $u_{kj}u_{ij}=u_{kj}$ 给出两个包含关系。它们本身也都是极小主左理想。若 $y\in Eu_{ij}$，由交集公式知 $y$ 属于某个 $M_k u_{kj}$，仍有 $Ey=Eu_{kj}=Eu_{ij}$。不同的 $j$ 给出的集合不同，因为它们与任何固定 $M_k$ 的交分别是互不相交的非空群。

---
