## 题面

**第 2 题** ¶

设 A 为完备 Noether 局部环，M 为一个 Λ-模。证明下列条件等价：

**(i)** 典范同态 $\alpha_{\mathrm{M}}: \mathrm{M} \to \mathrm{D}(\mathrm{D}(\mathrm{M}))$ 是双射的；

**(ii)** 存在正合列 $0 \to M' \to M \to M'' \to 0$，其中 $M'$ 是有限型的而 $M''$ 是 Artin 的。

（若 M 满足 (i)，证明其底座在 $\kappa_{A}$ 上是有限维的，且 M 的每个商亦然；构造 M 的一个有限生成子模 N，使 M/mN 是其底座的本性扩张，并利用习题 1）。

## 解答

$D$ 正合反变且能检出非零模，因为剩余域的内射包是内射余生成元。因此所有求值映射 $L\to D^2(L)$ 都单射。对短正合列用 $D^2$ 并比较，若中项的求值为同构，则两端也同构（蛇引理）；反之两端同构也给中项同构。因此 (i) 使 $M$ 的每个商及其 socle 都 Matlis 自反。在 $k$-向量空间上，该对偶是普通代数对偶。无限维向量空间的代数双对偶求值不满，例如先在可数无限维子空间上取一个对偶泛函消掉有限支撑序列但不为零，再延拓。所以各商的 socle 都有限维。

若某有限生成 $N\subset M$ 使 $M/\mathfrak mN$ 是其 socle 的本性扩张，习题 1 使它 Artin，$M/N$ 也是。否则递归构造 $N_i$。在 $M/\mathfrak mN_i$ 中取一个与 socle 无交的非零循环子模，设其生成元来自 $x_i$。令 $N_{i+1}=N_i+A x_i$。因为 $N_i/\mathfrak mN_i$ 在 socle 内，$A x_i\cap N_i\subseteq\mathfrak m N_i$，且 $x_i\notin N_i$。故 $N_i/\mathfrak mN_i$ 注入 $N_{i+1}/\mathfrak mN_{i+1}$，后者还多一个独立生成元（对非零循环商用 Nakayama）。并 $N_\infty$ 的模极大理想之商便无限维，却嵌在 $M/\mathfrak mN_\infty$ 的 socle 中，矛盾。故有限生成的所需 $N$ 存在。

反向，对完备 Noether 局部环，Matlis 对偶给有限生成模与 Artin 模的反变互逆，两类模上的求值均同构。由正合列和前述比较，(ii) 给 (i)。

---
