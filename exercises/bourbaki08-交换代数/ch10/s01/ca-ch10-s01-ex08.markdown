## 题面

**第 8 题**

设 A 为 Noether 环，并设 M 为一个有限生成 A-模。我们称 M 满足性质 $(S_{k})$ ，如果对 A 的每个素理想 p 有 $\operatorname{prof}_{A_{\mathfrak{p}}}(M_{\mathfrak{p}}) \geqslant \inf(k, \dim_{A_{\mathfrak{p}}}(M_{\mathfrak{p}}))$ 。

**a)** 每个模都满足 $(\mathrm{S}_{k})$ （对 $k \leqslant 0$ ）；说一个模满足 $(\mathrm{S}_{1})$ ，意味着它没有嵌入的相伴素理想。

**b)** 设 $0 \to M' \to M \to M'' \to 0$ 为有限生成 A-模的一个短正合列，并设 $k$ 为整数。我们假设 $M$ 满足 $(S_k)$ ，$M''$ 满足 $(S_{k-1})$ ，且当 $k \geqslant 2$ 时有 $\operatorname{Ass}(M'') \subset \operatorname{Ass}(M)$ 。证明 $M'$ 满足 $(S_k)$ （利用第 7 节的推论 2）。

**c)** c) 设 $(L,p)$ 为 M 的一个由有限生成自由 A-模组成的分解。若 A 满足性质 $(S_{k})$ ，则 A-模 $B_{i}(L)$ （对 $i \geqslant 0$ ）满足 $(S_{h})$ ，其中 $h = \inf(k,i+1)$ 。 d) 若 A 满足 $(S_{2})$ ，则每个有限生成 A-模的对偶都满足 $(S_{2})$ （应用 c）。 e) 设 J 为 A 的一个理想，由一个 M-正则序列 $(x_{1},\ldots,x_{r})$ 生成。若 M 满足 $(S_{k})$ ，则 A-模 M/JM 满足 $(S_{k-r})$ 。

$f)$ 设 B 为 Noether A-代数，N 为一个有限生成 B-模且是忠实平坦的 A-模，并设 $k$ 为整数。若 B-模 $\mathrm{M} \otimes_{\mathrm{A}} \mathrm{N}$ 满足性质 $(\mathrm{S}_k)$ ，则 A-模 M 亦满足。若 M 满足 $(\mathrm{S}_k)$ ，且 $(\kappa(\mathfrak{p}) \otimes_{\mathrm{A}} \mathrm{B})$ -模 $\kappa(\mathfrak{p}) \otimes_{\mathrm{A}} \mathrm{N}$ 满足 $(\mathrm{S}_k)$ （对每个 $\mathfrak{p} \in \operatorname{Supp}(\mathrm{M})$ ），则 B-模 $\mathrm{M} \otimes_{\mathrm{A}} \mathrm{N}$ 满足 $(\mathrm{S}_k)$ 。

## 解答

**a)** 非负深度给第一句。局部模深度零恰是该局部极大理想相伴；局部维数零则恰表示对应素点在支撑中极小。故 $(S_1)$ 等价于无嵌入相伴素理想。

**b)** 在任意 $\mathfrak p$ 局部化，置 $d'=\dim M'_\mathfrak p$。因为支撑包含，$\operatorname{prof}M_\mathfrak p\ge\min(k,d')$。$k\le1$ 时深度引理直接给结论。$k\ge2$ 且 $M''_\mathfrak p\ne0$ 时，从其相伴素理想中取 $\mathfrak q$，它也是 $M_\mathfrak p$ 的相伴素点。深度局部化不等式给
$\dim M''_\mathfrak p\ge\dim(A_\mathfrak p/\mathfrak q)\ge\operatorname{prof}M_\mathfrak p$。
由 $(S_{k-1})$ 得 $\operatorname{prof}M''_\mathfrak p+1\ge\min(k,d')$，再用深度引理即可。若 $M''_\mathfrak p=0$，则 $M'$ 在该点等于 $M$。

**c)** 局部化后逐次用 $0\to B_i\to L_i\to B_{i-1}\to0$，其中 $B_0$ 为第一 syzygy，$B_{-1}$ 指增广的 $M$。深度引理给 $\operatorname{prof}B_i\ge\min(\operatorname{prof}A,i+1)$。又 $\dim B_i\le\dim A$，用 $(S_k)$ 即得 $(S_h)$。

**d)** 对有限自由表示 $F_1\to F_0\to M\to0$ 取对偶，得 $0\to M^*\to F_0^*\to F_1^*\to\operatorname{coker}\to0$。故 $M^*$ 是第二 syzygy，用 c)。

**e)** 在 $V(J)\cap\operatorname{Supp}M$ 的每点，这个正则序列局部化后逐次将深度和维数各减一。深度由正则元公式，维数由有限局部模的正则元割维公式。故局部不等式变为 $\min(k-r,\dim(M/JM)_\mathfrak p)$。其余点的商为零。

**f)** 对 $\mathfrak q$ 位于 $\mathfrak p$ 上方且在张量支撑内，局部平坦模的深度公式与维数公式分别给基 $M_\mathfrak p$ 的数加纤维 $(N\otimes\kappa(\mathfrak p))_\mathfrak q$ 的数。两者满足 $(S_k)$ 时，用 $\min(k,a)+\min(k,b)\ge\min(k,a+b)$ 即得上升。反之忠实平坦使每个这样的 $\mathfrak p$ 的纤维非零；选纤维支撑的一个极小点，使局部纤维维数、深度均零。该处两公式把张量的条件直接降给 $M_\mathfrak p$。

---
