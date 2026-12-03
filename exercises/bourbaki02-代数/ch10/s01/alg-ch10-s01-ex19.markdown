## 题面

设 A 和 B 是两个环， $\varphi : A \to B$ 为一个同态，M 是一个 B-模。我们赋予 $B \otimes_{A} M$ 与 $\operatorname{Hom}_{A}(B, M)$ 由 B 的 B-模结构诱导的左 B-模结构。称 M 相对于 A 是投射的，或 $\varphi$ -投射的，如果典范满射 $B \otimes_{A} M \to M$ 具有 B-线性截面；称 M 相对于 A 是内射的，或 $\varphi$ -内射的，如果典范单射

$$
\mathbf {M} \rightarrow \operatorname{Hom} _ {\mathbf {A}} (\mathbf {B}, \mathbf {M})
$$

有一个 B-线性收缩。

a) 如果 M 作为 A-模是投射的（相应地，内射的）且是 $\varphi$ -投射的（相应地， $\varphi$ -内射的），则 M 是投射的（相应地，内射的）B-模。

b) 对于每个 A-模 N，B-模 $B \otimes_{A} N$ （相应地， $\operatorname{Hom}_{A}(B, N)$ ）是 $\varphi$ -投射的（相应地， $\varphi$ -内射的）。

c) 我们假设 $\varphi(A)$ 包含在 B 的中心中。设 N 是一个 A-模，P 是一个 $\varphi$ -投射的 B-模。证明 B-模 $P \otimes_{A} N$ （相应地，右 B-模 $\operatorname{Hom}_{A}(P, N)$ ）是 $\varphi$ -投射的（相应地， $\varphi$ -内射的）。

## 解答

诱导 $B\otimes_A-$ 与限制标量是左伴随，共诱导 $\operatorname{Hom}_A(B,-)$ 与限制是右伴随。左模共诱导的作用为 $(b\cdot f)(x)=f(xb)$。

a) 限制标量正合，故诱导保投射、共诱导保内射；而相对条件恰使 $M$ 成为相应诱导或共诱导模的直因子。

b) 对 $B\otimes_A N$，相对投射的截面为 $b\otimes n\mapsto b\otimes(1\otimes n)$，平衡性由 $a\otimes n=1\otimes an$ 检查。对 $M=\operatorname{Hom}_A(B,N)$，共诱导的典范嵌入 $j_M$ 为 $j_M(m)(b)=b\cdot m$。定义收缩 $r(F)(x)=F(x)(1)$，直接由作用公式得 $r$ 为 $B$-线性且 $rj_M=1$。

c) $P$ 是 $B\otimes_A P$ 的 $B$-直因子。中央性允许对该分解张量 $N$，得到 $P\otimes_A N$ 是 $B\otimes_A(P\otimes_A N)$ 的直因子，后者为诱导模，故相对投射。取 $\operatorname{Hom}_A(-,N)$，得 $\operatorname{Hom}_A(P,N)$ 是
$$
\operatorname{Hom}_A(B\otimes_A P,N)
\simeq\operatorname{Hom}_{A^{\mathrm{op}}}(B,\operatorname{Hom}_A(P,N))
$$
的右 $B$-直因子，右式按右模约定为共诱导，伴随同构是 $f\mapsto(b\mapsto[p\mapsto f(b\otimes p)])$。中央性赋予内层 Hom 所需右 $A$-作用（在 $P$ 上预合成标量）。由 b) 的右模版本得相对内射。

---
