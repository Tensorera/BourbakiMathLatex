## 题面

¶ 设p为一个素数，G为一个p-群，M为一个Z $^{(G)}$ -模。我们设 A = F $_{p}^{(G)}$ .

a) 我们假设 $pM = 0$ 。证明以下条件是等价的：

α) 存在一个有理整数 q 使得 $\hat{\mathrm{H}}^{q}(\mathrm{G},\mathrm{M})=0$ .

β) M 在上同调意义下是平凡的（练习 18）。

$\gamma)$ M 是一个诱导 $\mathbf{Z}^{(G)}$ -模。

δ) A-模 M 是自由的。

（为了证明 $\alpha$ ）蕴含 $\delta$ )，归结到 $q = -2$ ；证明此时有

$$
\operatorname{Tor} _ {1} ^ {\mathbf {A}} \left(\mathbf {F} _ {p}, \mathbf {M}\right) = 0,
$$

并以第185页的练习4以及VIII章第8节的练习22得出结论。

b) 我们假设乘以 $p$ 在 M 中是单射。证明以下条件是等价的：

α) 存在整数 q 使得群 $\hat{\mathrm{H}}^{q}(\mathrm{G},\mathrm{M})$ 和 $\hat{\mathrm{H}}^{q+1}(\mathrm{G},\mathrm{M})$ 为零。

β) M 是上同调平凡的。

γ) A-模 M/pM 是自由的。

## 解答

令 $k=\mathbb F_p$。第 16 题证明 $A=k[G]$ 的增广理想 $\mathfrak m$ 幂零，且 $A/\mathfrak m=k$。我们会用以下判据，即使模无限生成也适用：
$$
\operatorname{Tor}_1^A(k,U)=0\ \Longrightarrow\ U\text{ 自由}.
$$
选 $U/\mathfrak mU$ 的基并提升得到 $F\to U$。因 $\mathfrak m$ 幂零，余核由 $D=\mathfrak mD$ 得 $D=0$。其核 $K$ 的约化由 Tor 消失嵌入 $F/\mathfrak mF$，而到 $U/\mathfrak mU$ 的映射是同构，故 $K/\mathfrak mK=0$。再用幂零性得 $K=0$。特别地，任何投射 $A$-模都自由。

**(a)** 当 $pM=0$ 时，诱导和余诱导构造都可在 $k$ 上做，并给出 $0\to K\to F\to M\to0$ 与 $0\to M\to F'\to D\to0$，其中 $F,F'$ 为自由 $A$-模。它们的所有 Tate 群为零，长列分别给出 $\hat H^j(G,M)\simeq\hat H^{j+1}(G,K)$ 与 $\hat H^j(G,M)\simeq\hat H^{j-1}(G,D)$。因而从 $\alpha$ 可逐步换模到 $j=-2$。此次数是 $H_1(G,U)=\operatorname{Tor}_1^A(k,U)$，等式可用分别在 $\mathbb Z[G]$ 与 $k[G]$ 上的标准分解计算。由上述判据，换得的模自由。每一步可以反推自由性：在所用短列中，若商项自由则投射性使它分裂；若子项自由则第 12 题的相对内射性使它分裂，因为该列在 $k$ 上分裂、从而也在 $\mathbb Z$ 上分裂。于是另一项是自由模的投射直因子，仍自由。这证明 $\alpha\Rightarrow\delta$。

自由 $A$-模是从阿贝尔群 $k^{(I)}$ 诱导的，故 $\delta\Rightarrow\gamma$。诱导模在各子群上仍诱导，第 18 题给出 $\gamma\Rightarrow\beta$，而 $\beta\Rightarrow\alpha$ 立即成立。

**(b)** 用 $0\to M\xrightarrow{p}M\to M/pM\to0$ 的 Tate 长列，$\alpha$ 给出 $\hat H^q(G,M/pM)=0$，故由 (a) 有 $\gamma$。反之，若 $M/pM$ 自由，限制到任一子群仍自由；其 Tate 群全零。因此乘以 $p$ 在该子群的 $M$ 的各 Tate 群上是同构。它们又被该群的阶（一 $p$ 的幂）零化，所以全零，即 $\beta$；$\beta$ 显然给出 $\alpha$。

---
