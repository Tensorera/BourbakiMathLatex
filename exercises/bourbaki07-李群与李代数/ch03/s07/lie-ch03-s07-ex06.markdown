## 题面

**第 6 题** ¶

本练习中, l 表示一个 $\neq2$ 的素数. 若 a 是一个 $\neq0$ 的整数, 令 $v_{l}(a)$ 表示 a 的 l 进赋值, 即满足 $a\equiv0\pmod{l^{e}}$ 的最大整数 e.

**(a)** 令 $m$ 为一个 $\geqslant 1$ 的整数. 记

$$
\begin{array}{l l} \varepsilon (l, m) = 0 & \text { if } m \neq 0 (\mathrm{mod} (l - 1)) \\ \varepsilon (l, m) = v _ {l} \left(\frac {m}{l - 1}\right) + 1 & \text { if } m \equiv 0 (\mathrm{mod} (l - 1)). \end{array}
$$

证明若 x 是与 l 互素的整数, 则$x$$l$

$$
v _ {l} (x ^ {m} - 1) \geqslant \varepsilon (l, m)
$$

并且若 x 在循环群 $x$$(\mathbf{Z} / l^2\mathbf{Z})^*$ 中的像是该群的生成元, 则等号成立.

**(b)** 令 $n$ 为一个 $\geqslant 1$ 的整数. 记

$$
r (l, n) = \sum_ {m = 1} ^ {n} \varepsilon (l, m).
$$

证明

$$
r (l, n) = \left[ \frac {n}{l - 1} \right] + \left[ \frac {n}{l (l - 1)} \right] + \left[ \frac {n}{l ^ {2} (l - 1)} \right] + \dots
$$

其中符号 $[\alpha]$ 表示实数 $\alpha$ 的整数部分. 证明若 x 是与 l 互素的整数, 则

$$
v _ {l} ((x ^ {n} - 1) (x ^ {n - 1} - 1) \dots (x - 1)) \geqslant r (l, n)
$$

并且若 x 在 $x$$(\mathbf{Z} / l^2\mathbf{Z})^*$ 中的像是该群的生成元, 则等号成立.

**(c)** 在练习 5 (c) 的记号下, 证明 $l^{r(l,n)}$ 是当 p 为 $l$ 的素数时整除所有 $a_{n}(p)$ 的 l 的最大幂 (或者对所有充分大的 p, 这两种说法等价). (对 $p$$\neq 1$$p$$x = p$ 应用 (b); 然后选取 p, 使它在 $p$$(\mathbf{Z}/l^2\mathbf{Z})^*$ 中的像是该群的生成元; 根据算术级数定理这是可能的.†)

**(d)** 令 $\bar{\Gamma}$ 为 $\mathbf{GL}(n, \mathbf{Q})$ 的有限子群, 令 $l^e$ 为整除 $l$$\Gamma$ 的阶的最大 l 幂. 证明 $e \leqslant r(l, n)$. (利用练习 5 证明 $l^e$ 整除所有 $a_n(p)$, 然后应用上面的 (c).)

**(e)** 反之, 证明存在 $l$ 的有限 l-子群 $\Gamma_{i,n}$, 其阶为 $\mathbf{GL}(n,\mathbf{Q})$$l^{d,l,n}$. (将其归约为 n 形如 $n$$l^a (l - 1)$ 且 $a\geqslant 0$ 的情形. 将 $\mathbf{Q}^{\mathrm{n}}$ 分解为 $l^a$ 个 $\mathbf{Q}^{j - 1}$ 的副本之和, 并利用这一分解在 $\mathbf{Q}^{\mathrm{n}}$ 上定义对称群 $\mathrm{H}_{l,n}$$\mathfrak{S}_{la}$ 与群 $(\mathbf{Z} / l\mathbf{Z})^{a}$ 的半直积  的作用. 令 $\Gamma_{l,n}$ 为 $l$$\mathrm{H}_{l,n}$ 的一个 Sylow l-子群.)

证明若 n 为偶数, 则 $n$$\Gamma_{l,n}$ 包含于 $\mathbf{Sp}(n,\mathbf{Z})$ 的某个共轭子群中.

**(f)** *令 $\Gamma$ 为 $\mathbf{GL}(n, \mathbf{Q})$ 的有限子群, 且是一个 l-群. 证明 $l$$\Gamma$ 共轭于 $\Gamma_{l,n}$ 的某个子群. (首先利用适当的模 p 约化, 证明 $p$$\Gamma$ 的约化是 $\Gamma_{l,n}$ 的某个共轭子群的约化的有限子群; 然后使用 $\Gamma$ 在 $\mathbf{Q}^{n}$ 上的表示的特征标.) 特别地, $\mathbf{GL}(n, \mathbf{Q})$ 中阶为 $l^{(l,n)}$ 的每个子群都共轭于 $\Gamma_{l,n*}$.

## 解答

约定 $v_l(0)=+\infty$。这涵盖 $x=\pm1$ 可能出现的零差。

**(a)** 若 $l-1\nmid m$，下界为零；若 $x$ 模 $l^2$ 是生成元，则模 $l$ 的阶为 $l-1$，此时确为零。若 $m=(l-1)b$，费马小定理给出 $u=x^{l-1}\equiv1\pmod l$。对非零差，奇素数情形的二项估计给 $v_l(u^b-1)=v_l(u-1)+v_l(b)$：若 $l$ 不除指数，则首项赋值不变；取 $l$ 次幂时，$l(u-1)$ 是赋值严格最低的项，故加一，分解指数即可。若 $x$ 模 $l^2$ 生成，则 $v_l(u-1)=1$。由此得统一下界及等号。

**(b)** 令 $q=\lfloor n/(l-1)\rfloor$。只有 $m=(l-1)b$（$1\le b\le q$）贡献，故
$$
r(l,n)=q+\sum_{b=1}^q v_l(b)=q+v_l(q!)
=\sum_{j\ge0}\left\lfloor\frac{n}{l^j(l-1)}\right\rfloor.
$$
对乘积取赋值并逐项使用 (a)，立即得下界，且模 $l^2$ 生成的情形在每项都取等。

**(c)** 这里取素数 $p\ne l$。第 5 题的 $a_n(p)$ 除去一个 $p$ 的幂后，是 $\prod_{j=1}^n(p^j-1)$（$p=2$ 的额外因子也只是 $2$ 的幂）。所以 (b) 给出统一 $l$-赋值下界。选模 $l^2$ 乘法群的生成元所对应的素数同余类。Dirichlet 算术级数定理给出其中任意大的素数，故确实取到下界，且即使只取充分大的素数仍一样。

**(d)** $\Gamma$ 可视为 $\mathrm{GL}(n,\mathbb Q_p)$ 的有限子群，故其阶整除 $a_n(p)$。对所有 $p\ne l$ 用 (c)，得 $e\le r(l,n)$。

**(e)** 可直接按 $q=\lfloor n/(l-1)\rfloor$ 同时构造。令 $M=\mathbb Z^l/\mathbb Z(e_0+\cdots+e_{l-1})$，秩为 $l-1$，循环置换 $e_i\mapsto e_{i+1}$ 诱导 $C_l$ 的忠实表示。取 $q$ 个其有理化的副本，外加 $n-q(l-1)$ 维平凡空间，令 $(C_l)^q$ 分别作用，$\mathfrak S_q$ 置换副本。这个半直积的表示忠实，故取其 Sylow $l$-子群 $\Gamma_{l,n}$。其阶为 $l^{q+v_l(q!)}=l^{r(l,n)}$（题面所示按 $l^a$ 分块时，同样是每个副本各有一个循环因子）。

当 $n$ 偶，在 $\mathbb Z^l$ 上取交错型 $B(e_i,e_{i+1})=1$、$B(e_i,e_{i-1})=-1$（指标模 $l$），其他配对为零。各行和为零，故它通过 $M$，且循环置换保持它。以 $e_0,\ldots,e_{l-2}$ 的像为基，矩阵的唯一非零条目在相邻位置，为上下两条对角上的 $1,-1$；按第一行列展开递推，其偶数阶行列式为 $1$。所以这是整幺模交错型。对各副本取正交和，剩余维数偶，再加标准整辛格。块置换也保持整个型。整幺模交错型可取整辛基：先取一原始向量，因幺模性找一个与之配对为 $1$ 的向量，分出这个秩二直因子再归纳。因此换成该基后，整个所构造的群都落入 $\mathrm{Sp}(n,\mathbb Z)$，得所需共轭结论。

**(f)** 有限的有理矩阵群可取不变整格：把任一格在群作用下的有限多个像求和。因此先分别将 $\Gamma$ 与 $\Gamma_{l,n}$ 整数化。选 $p>2n$ 的充分大奇素数，使其模 $l^2$ 为生成元（由 (c)）。两群模 $p$ 约化均为单射，而 $\mathrm{GL}(n,\mathbb F_p)$ 的 $l$ 部分恰为 $l^{r(l,n)}$，故 $\Gamma_{l,n}$ 的约化为 Sylow $l$-子群。由 Sylow 定理，存在一个从 $\Gamma$ 到 $\Gamma_{l,n}$ 的单射 $\iota$，使两表示模 $p$ 共轭。对每个 $\gamma$，两边有理特征标同余模 $p$：相应迹均为整数（代数整数且有理），且其绝对值至多 $n$（特征值为单位根），因 $p>2n$，故实际相等。由有限群的复特征标理论，两有理表示在复化后同构。互换表示的矩阵条件为一组有理线性方程，故复解空间是有理解空间的复化；其行列式多项式在复解空间不恒零，因此也在某个有理解上非零。于是两表示已在 $\mathbb Q$ 上等价，即 $\Gamma$ 共轭于 $\iota(\Gamma)$。若阶等于上界，注入的像就是全体 $\Gamma_{l,n}$。

---
