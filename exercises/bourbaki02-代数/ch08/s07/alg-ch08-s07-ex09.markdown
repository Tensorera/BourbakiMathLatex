## 题面

¶ 设 D 是一个体，V 是 D 上的一个右向量空间，A 是环 $\operatorname{End}_{\mathrm{D}}(\mathrm{V})$ 的一个稠密子环（习题 3）。

a) 子环 A 包含一个非零的有限秩自同态，当且仅当 A 的底座 s 非零（利用习题 4, a) 与 7, b) 证明 A 的极小理想由一个幂等元生成，再证明该幂等元的秩为 1）。此时 A 的底座只有单个足（习题 4, a)）。

b) 从现在起设 $s \neq 0$。设 a 是 A 的一个极小左理想。证明存在一个元素 $\ell$（V 的对偶 $V^{*}$ 的），使得 a 由诸自同态 $z \mapsto v \ell(z)$（$v \in V$）组成。设 $V'$ 是由线性型 $\ell \in V^{*}$ 组成的集，这些线性型使得自同态 $z \mapsto v \ell(z)$ 对每个 $v \in V$ 都属于 A。证明 $V'$ 是 $V^{*}$ 的一个 (D, A)-子双模，且 s 是 V 的这样的有限秩自同态组成的集：其核可写成 $\operatorname{Ker} \ell_{1} \cap \cdots \cap \operatorname{Ker} \ell_{n}$，其中 $\ell_{1}, \ldots, \ell_{n}$ 属于 $V'$。仅当向量空间 V 是有限维且 $A = \operatorname{End}_{\mathrm{D}}(\mathrm{V})$ 时，才能有 s = A。

c) 设 $\mathfrak{b}$ 是 A 的一个极小右理想。证明存在向量 $v \in V$，使得 $\mathfrak{b}$ 由诸自同态 $z \mapsto v\ell(z)$（$\ell \in V'$）组成。由此推出 A 的右底座等于其左底座 $\mathfrak{s}$。

$d$ ) 证明 $\mathfrak{s}$ 还是 A 的最小非零双边理想。

e) 由 b) 推出，一个具有非零底座的（左或右）诺特本原环是单的（通过考虑含于 s 中的理想证明 V 必为有限维）。

$f$ ) 设 M 是 V 的一个有限维子空间。证明 $\mathfrak{s}$ 包含 V 的一个以 M 为像的投影算子 $e_{\mathrm{M}}$。（设 $\mathrm{N}^{\prime}\subset \mathrm{V}^{\prime}$ 是 M 的正交的一个补子空间。证明存在 M 的基 $(v_{j})_{1\leqslant j\leqslant k}$ 与 $(\ell_i)_{1\leqslant i\leqslant k}$（$\mathrm{N}'$ 的基），使得 $\ell_i(v_j) = \delta_{ij}$，并考虑自同态 $x\mapsto \sum_{i}v_{i}\ell_{i}(x).)$ 设 N 是 $e_{\mathrm{M}}$ 的核。证明 V 的每个自同态 $u$（满足 $u(\mathrm{M})\subset \mathrm{M}$ 且 $u(\mathrm{N}) = 0$）都属于 $\mathfrak{s}$。

$g)$ 设 $J$ 是 $A$ 的一个有限子集。证明存在一个分解 $V = M \oplus N$，其中 $M$ 是一个有限维子空间，$N$ 是 $V'$ 的一个有限子集的正交，使得自同态 $u$（$V$ 的）（满足 $u(M) \subset M$ 且 $u(N) = 0$）组成的环含于 $A$ 且包含 $J$。（设 $M_1 = \sum_{u \in J} \operatorname{Im} u$ 与 $N_1 = \cap_{u \in J} \operatorname{Ker} u$，把 $f$ ) 应用于子空间 $M$（包含 $M_1$ 且使 $M + N_1 = V$），然后取 $N$（含于 $N_1$ 中）。）

## 解答

**a)** 若 $u\in A$ 是非零有限秩算子，在其像的一组基上用稠密性选 $a$，使 $au$ 秩为一。写 $au(z)=v\ell(z)$。由稠密性，左主理想由所有 $w\ell$ 构成，与单模 $V$ 同构，故底座非零。反过来，非零极小左理想的平方非零（习题 4 b)），所以由习题 7 a) 形如 $Ae$，其中 $e$ 为幂等元。角环 $eAe$ 由 Schur 引理是体，又稠密作用于 $eV$；若 $\dim_D(eV)\ge2$，可插值出一个非零且有核的元素，矛盾。所以 $e$ 秩为一。所有这样的左理想均同构于 $V$，故只有一个足。

**b)** 秩一幂等元写为 $v\ell$ 后，$Ae=\{w\ell:w\in V\}$。因此 $V'$ 非零；加法、左乘 $d\in D$ 和右侧与 $A$ 的算子预合成都保持定义条件，例如 $v(d\ell)=(vd)\ell$，故 $V'$ 为子双模。底座是所有 $v\ell$（$\ell\in V'$）的有限和。写出该和的像空间的一组基，可把坐标线性型取为原线性型的左线性组合，核即这些坐标线性型的公共核。反之，若一个有限秩算子的核是 $\ell_1,\ldots,\ell_n$ 的公共核，则它通过 $V\to D^n$、$z\mapsto(\ell_i(z))$ 的像分解。把该像上的映射延拓到 $D^n$，即写成 $\sum_i v_i\ell_i$。若 $\mathfrak s=A$，则恒等算子有限秩，故 $V$ 有限维，稠密性在全基上给出 $A=\operatorname{End}_D(V)$。反向也由秩一算子生成全矩阵环得到。

**c)** 对任意 $v\ne0$，$vV'$ 是右理想，且简单：给定 $0\ne\ell\in V'$ 及 $\ell'\in V'$，取 $w$ 使 $\ell(w)=1$，则 $(v\ell)(w\ell')=v\ell'$。任一非零右理想取其中 $u\ne0$，再选 $w$ 使 $u(w)\ne0$ 及 $0\ne\ell\in V'$，则 $u(w\ell)=u(w)\ell$ 为该理想中的秩一元。因此所有极小右理想都如上所述，其和与左底座相同。

**d)** 同样任一非零双边理想含一个秩一元 $v\ell$。右乘 $w\ell'$（$\ell(w)=1$）得 $v\ell'$，再左乘 $A$ 得到所有 $u\ell'$，所以含整个底座。这证明最小性。

**e)** $V'$ 分离 $V$ 的各点：固定一个非零 $\ell\in V'$，对非零 $v$，用稠密性取 $a$ 使 $\ell(av)\ne0$，而 $\ell a\in V'$。因此在任一有限维子空间上，$V'$ 的限制等于其全对偶（否则在该子空间有公共非零核）。若 $V$ 无限维，由此 $V'$ 也无限维。选无穷多个左线性无关的 $\ell_i\in V'$，对应的左理想 $V\ell_i$ 之和为直和：任意有限组独立线性型可在 $V$ 中找到对偶测试向量。故得到严格上升的左理想链。选无穷多个右线性无关的 $v_i\in V$ 同理用 $v_iV'$ 得右理想链。因此任一侧诺特都迫使 $V$ 有限维，由 b) 得 $A$ 单。

**f)** $V'|_M=M^*$。取 $M$ 的基 $v_i$，在 $V'$ 中提升其对偶基为 $\ell_i$，则 $e_M(z)=\sum_i v_i\ell_i(z)$ 是在 $M$ 上恒等且像为 $M$ 的投影，属于底座。若 $u$ 杀死其核且将 $M$ 映入 $M$，则 $u=ue_M=\sum_i u(v_i)\ell_i$，亦属于底座。

**g)** 这里须取 $J\subset\mathfrak s$，即 $J$ 中各元素有限秩。题面若允许 $J\subset A$ 任意，$V$ 无限维时 $J=\{1\}$ 即为反例。在正确条件下，置 $M_1=\sum_{u\in J}\operatorname{im}u$、$N_1=\bigcap_{u\in J}\ker u$，选有限维 $M\supset M_1$ 使 $M+N_1=V$。由 b) 可将 $N_1$ 表示为有限个 $V'$ 中线性型的公共核。它们的线性包在 $M$ 上的限制是单射，因为 $M+N_1=V$。取该包的一组基，将其限制扩充为 $M^*$ 的一组基，并用 $V'$ 提升其余线性型。于是这组 $V'$ 线性型的公共核 $N$ 包含于 $N_1$，且 $V=M\oplus N$。所有保持 $M$ 并杀死 $N$ 的算子均由 f) 的表达式落在底座中，且包含 $J$。

---
