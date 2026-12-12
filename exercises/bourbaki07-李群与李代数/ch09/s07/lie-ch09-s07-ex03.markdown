## 题面

**第 3 题**

设 $\mathrm{G} = \mathbf{SO}(2l, \mathbf{R})$，其中 $l \geq 2$；我们使用 §4 习题 2 的记号。用 $\sigma$ 表示 G 在 $C^{2l}$ 上由恒等表示通过标量扩张得到的表示。

**a)** $\mathbf{Z}$-模 $\mathrm{X(T)}$ 有基 $\varepsilon_1, \ldots, \varepsilon_l$。

**b)** 用 $\eta_i$ 表示元素 $e^{\varepsilon_i} + e^{-\varepsilon_i}$（属于 $\mathbf{Z}[\mathrm{X(T)}]$），用 $\delta$ 表示元素 $\prod_{i=1}^{l}(e^{\varepsilon_i} - e^{-\varepsilon_i})$。证明 $\mathbf{Z}[\mathrm{X(T)}]^{\mathrm{W}}$ 的每个元素都可写成 $\mathrm{P}(\eta_1, \ldots, \eta_l) + \mathrm{Q}(\eta_1, \ldots, \eta_l)\delta$，其中 $\mathrm{P}$ 与 $\mathrm{Q}$ 是 $l$ 个变量的、系数在 $\frac{1}{2}\mathbf{Z}$ 中的对称多项式。

**c)** 证明表示 $\Lambda^{r}\sigma$ 当 $r\neq l$ 时都是不可约的；表示 $\Lambda^{l}\sigma$ 是两个子表示 $\tau^{+}$ 与 $\tau^{-}$ 的直和，其最高权分别为 $2\varpi_{l}$ 与 $2\varpi_{l-1}$（见第 VIII 章，§13，习题 10）。

$d$ ) 证明当 $r \leq l$ 时，元素 $\operatorname{Ch}(\Lambda^r \sigma)$ 由习题 2 $c$) 中的公式给出，且

$$
\mathrm{Ch} (\tau^ {+}) = \frac {1}{2} (\delta + \mathrm{Ch} (\Lambda ^ {l} \sigma)) \qquad \mathrm{Ch} (\tau^ {-}) = \frac {1}{2} (- \delta + \mathrm{Ch} (\Lambda ^ {l} \sigma)).
$$

**e)** 证明同态 $u : Z[X_{1}, \ldots, X_{l}; Y] \to R(G)$（满足 $u(X_{i}) = [\Lambda^{i} \sigma]$ 与 $u(Y) = [\tau^{+}]$）是满射，且其核由 $Y^{2} - YX_{l} + A$ 生成，其中 $A \in Z[X_{1}, \ldots, X_{l}]$。

## 解答

**a)** 逐旋转平面计算字符，得到基 $\varepsilon_i$。

**b)** 记 $\iota$ 为一个坐标的反演，$F$ 为 $W(D_l)$ 不变量。$F+\iota F$ 在全有符号置换下不变；$F-\iota F$ 在每个单坐标反演下取负。一个整数 Laurent 多项式在 $z_i\mapsto z_i^{-1}$ 下反对称，可整除 $z_i-z_i^{-1}$ 且商在该反演下不变（逐项用 $z_i^j-z_i^{-j}$ 的比值）。依次除掉各因子，得到 $(F-\iota F)/\delta$ 为 $\eta_i$ 的整对称多项式。因此把 $F$ 写为两半之和即得题述。

**c)** 对 $r<l$，最高权为 $\varepsilon_1+\cdots+\varepsilon_r$。Weyl 维数从 $r-1$ 到 $r$ 的比值为 $(2l-r+1)/r$：如第 VIII 章 §13 习题 6 展开两坐标和与差，用 $t_i=l-i$ 并去掉单坐标因子。故该单模的维数为 $\binom{2l}r$，即全外幂。$r>l$ 用对偶转回。中次外幂按第 VIII 章 §13 习题 10 分成两个最高权题定的单因子（这也覆盖 $D_2$ 的两个简单直因子情形）。

**d)** 标准权恰为 $\pm\varepsilon_i$，其外幂生成函数为 $\prod_i(1+\eta_i t+t^2)$，故用上题摆脱奇维额外零权后的 $F_r$。中次外幂上用第 VIII 章 §13 习题 10 的星算子。它把一个外幂基单项式送到“先取配对基、再取补集”的基单项式的倍数，并保持权。只有每对 $(e_i,e_{-i})$ 恰取一个的单项式是固定基线；取 $e_{-i}$ 的个数为 $q$ 时特征号为 $(-1)^q$。其余成对交换，带权迹为零。所以两个星本征空间的角色之差为 $\prod_i(z_i-z_i^{-1})=\delta$，其和为 $F_l$，得两个半和。

**e)** $F_i$ 对 $s_i$ 是整三角换元。置 $Y=\operatorname{Ch}\tau^+$，则 $Y-\iota Y=\delta$。由 b) 的整除步骤，任一 $F$ 可减去 $Y(F-\iota F)/\delta$，使余项在全有符号群下不变，故所给映射满射。$Y(F_l-Y)$ 是全有符号群的不变量，可写成 $A\in\mathbf Z[F_1,\ldots,F_l]$。对关系 $Y^2-F_lY+A$ 作首一除法，余式为 $B+CY$。若其角色为零，减去单反演后有 $C\delta=0$，故 $C=0,B=0$。这给出整个核。

---
