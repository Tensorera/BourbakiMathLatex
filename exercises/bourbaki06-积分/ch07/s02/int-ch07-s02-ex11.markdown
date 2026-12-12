## 题面

设 G 为局部紧群，H 为 G 的闭子群，λ 为 G 上的左 Haar 测度；假设 G/H 上存在一个在 G 下不变的测度 μ，使得 λ = μ $^{\sharp}$ 且 μ(G/H) < +∞。令 ν 为 G/H 上满足 $\nu (\mathrm{G / H}) < +\infty$ 的非零正测度。最后，令 $h$ 为 $\mathbf{G}$ 上具有 No. 4, 命题 8 所述性质的函数。

**a)** 设 A 为 G/H 的 Borel 子集。证明

$$
\int_ {\mathrm{G}} h (s) \nu (s ^ {- 1} \mathrm{A}) d \lambda (s) = \nu (\mathrm{G/H}) \mu (\mathrm{A})
$$

（使用 No. 4 的命题 9 a)。）

**b)** 设 $A_i$（$1 \leqslant i \leqslant n$）为 $G / H$ 的 Borel 子集，并对每个 $i$ 令 $b_i = \sup_{s \in G} \nu(s^{-1} A_i)$。证明存在两个不同的指标 $i, j$，使得

$$
\int_ {\mathrm{G}} h (s) \nu (s ^ {- 1} \mathrm{A} _ {i}) \nu (s ^ {- 1} \mathrm{A} _ {j}) d \lambda (s) \geqslant \frac {\left(\nu (\mathrm{G} / \mathrm{H})\right) ^ {2}}{\mu (\mathrm{G} / \mathrm{H})} \left(\left(\sum_ {k = 1} ^ {n} \mu (\mathrm{A} _ {k})\right) ^ {2} - \frac {\mu (\mathrm{G} / \mathrm{H})}{\nu (\mathrm{G} / \mathrm{H})} \sum_ {k = 1} ^ {n} b _ {k} \mu (\mathrm{A} _ {k})\right)
$$

（仿照 §1, Exer. 28 a) 论证。）

## 解答

**(a)** 命题 9(a) 保证 $\pi_*(h\lambda)=\mu$，其中 $\pi(s)=sH$。因此题给等式对 $\nu=\delta_H$ 成立，也有 $\int_Gh\,d\lambda=\mu(G/H)$。但对一般 $\nu$，该推前式只控制基点 $H$ 的轨道分布，并不推出其任意其他点的分布，原结论不成立。

具体取有限离散群 $G=S_3$、$H=\{e,(12)\}$，$\lambda$、$H$ 上的 Haar 测度均取归一计数测度，则 $\mu$ 是三个左陪集上的均匀概率。令 $g=(13)$、$A=\{H\}$、$\nu=\delta_{gH}$。集合 $Hg^{-1}$ 的两个元素位于不同的 $G/H$ 陪集中，因为 $g$ 不正规化 $H$。在每个 $G/H$ 陪集选一个代表，且在这两个陪集中均避开 $Hg^{-1}$ 的相应元素。令 $h$ 在所选代表处取 $2$、其余取零，则连续、满足 $h^b=1$ 且满足命题 8 的支集要求。另一方面，$\nu(s^{-1}A)=1$ 恰在 $s\in Hg^{-1}$ 时成立，故左侧为零，右侧为 $1/3$，矛盾。

若 $\nu$ 为 $G$-不变测度，公式成立：$\nu(s^{-1}A)$ 恒等于 $\nu(A)$，且 $\nu$ 与 $\mu$ 成比例。若 $H$ 正规，公式亦对一般 $\nu$ 成立，因为 $G/H$ 是有限 Haar 质量的紧群，$\pi_*(h\lambda)=\mu$，而在商群中任意右平移保持 $\mu$。逐点对 $z$ 用 $\int_Gh(s)1_A(sz)\,d\lambda(s)=\mu(A)$，再对 $\nu$ 积分即可。

**(b)** 字面结论还有一个独立的缺因子问题。取 $n\ge2$ 且每个 $A_i$ 都等于 $X=G/H$。置 $M=\mu(X)>0$、$N=\nu(X)>0$。每个左侧都等于 $MN^2$，右侧却等于 $n(n-1)MN^2$，故原下界不成立。

正确的一般计数估计如下。记 $d\eta=h\,d\lambda$、$g_i(s)=\nu(s^{-1}A_i)$、$a_i=\int g_i\,d\eta$。$\eta(G)=M$，$0\le g_i\le b_i$。这些积分可由连续作用和 Borel 集的截面公式理解，对紧支连续函数先作 Fubini，再以有限 Radon 测度的正则性推广。由 Cauchy–Schwarz，
\[
\sum_{i\ne j}\int_G g_i g_j\,d\eta
=\int_G\left(\sum_i g_i\right)^2d\eta-\sum_i\int_Gg_i^2\,d\eta
\ge \frac{(\sum_i a_i)^2}{M}-\sum_i b_i a_i.
\]
故有一对的值至少为右侧再除以 $n(n-1)$。在 (a) 成立的附加条件下，$a_i=N\mu(A_i)$，代入才得到题面右侧除以 $n(n-1)$ 的修正版。

---
