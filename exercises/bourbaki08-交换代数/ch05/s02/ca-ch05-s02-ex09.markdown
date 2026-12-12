## 题面

**第 9 题**

设 $k_0$ 是域，$A'$ 是无限未定元序列的多项式环 $k_0[X_n]_{n \in \mathbb{N}}$；它是一个整闭整环，其分式域为 $K' = k_0(X_n)_{n \in \mathbb{N}}$。设 $\sigma$ 是一个 $k_0$ -自同构，定义在 $A'$ 上，满足

$$
\sigma (\mathrm{X} _ {2 n}) = - \mathrm{X} _ {2 n} + \mathrm{X} _ {2 n + 1}, \quad \sigma (\mathrm{X} _ {2 n + 1}) = \mathrm{X} _ {2 n + 1}
$$

其中 $n \geqslant 0$ 任意；$\sigma$ 与恒等自同构构成 A' 的一个自同构群 G。设 A 是 G 的不变量环，K 是它的分式域；K' 是 K 的次数为 2 的可分扩张，而 A' 是 A 在 K' 中的整闭包。

**(a)** 证明 $\mathbf{A}'$ 是一个具有无限基的 A-模。（若 $k_0$ 的特征 $\neq 2$，证明当记 $\mathbf{Y}_n = \mathbf{X}_{2n} - \frac{1}{2}\mathbf{X}_{2n+1}$ 时，$\mathbf{A}$ 是 $\mathbf{A}'$ 中由诸 $\mathbf{X}_{2n+1}$ 与诸乘积 $\mathbf{Y}_n\mathbf{Y}_m$（$n \geqslant 0$，$m \geqslant 0$）生成的子环。若 $k_0$ 的特征为 2，则 $\mathbf{A}'$ 由诸 $\mathbf{X}_{2n+1}$ 与

$$
\mathrm{X} _ {2 n} ^ {2} + \mathrm{X} _ {2 n} \mathrm{X} _ {2 n + 1}
$$

（$n\geqslant 0.$）生成。

**(b)** 设 $\mathfrak{m}'$ 是 $\mathbf{A}'$ 的由所有 $\mathbf{X}_n$ 生成的极大理想，并设 $\mathfrak{m} = \mathbf{A} \cap \mathfrak{m}'$；证明 $\mathfrak{m}' = \mathfrak{mA}'$，$\mathfrak{m}'$ 是 $\mathbf{A}'$ 中位于 $\mathfrak{m}$ 之上的唯一理想，且域 $\mathbf{A} / \mathfrak{m}$ 与 $\mathbf{A}' / \mathfrak{m}'$ 典范同构。

**(c)** 设 $\mathfrak{p}'$ 是 $\mathbf{A}'$ 的由诸 $\mathbf{X}_{2n+1}$（$n \geqslant 0$）生成的素理想，并设 $\mathfrak{p} = \mathfrak{p}' \cap \mathbf{A}$；设 $k, k'$ 分别是 $\mathbf{A}/\mathfrak{p}$ 与 $\mathbf{A}'/\mathfrak{p}'$ 的分式域；$\mathfrak{p}'$ 是 $\mathbf{A}'$ 中位于 $\mathfrak{p}$ 之上的唯一素理想。若 $k_0$ 的特征不是 2，则 $k'$ 是 $k$ 的次数为 2 的可分扩张；若 $k_0$ 的特征为 2，则 $k'$ 是 $k$ 的无限根式扩张。

## 解答

记 $u_i=X_{2i}$、$v_i=X_{2i+1}$。每个 $A'$ 元素满足其轨道多项式，故 $A'$ 整于 $A$；有限群不变量的分式域等于分式域中的不变量（用分母的轨道积化为不变分母），所以 $K=(K')^G$。由有限自同构群定理，$K'/K$ 可分二次；又 $A'$ 是整闭的，故它是 $A$ 在 $K'$ 中的整闭包。

**(a)** 原题中“无限基”若指自由基，则不成立，因为扩张到 $K$ 后的秩只有二。实际 $A'$ 不是有限生成 $A$-模。若特征非 $2$，令 $y_i=u_i-v_i/2$，$\sigma$ 同时反转所有 $y_i$。不变多项式恰为 $v_i$ 和 $y$ 的偶总次数单项式的组合，后者由 $y_i y_j$ 生成。

若特征为 $2$，记 $I=(v_i)A'$。不变量在 $A'/I=k_0[u_i]$ 中的像恰为 $k_0[u_i^2]$。事实上对不变量 $f$，设 $f_0=f\bmod I$，模 $I^2$ 展开 $\sigma(f)-f$ 得 $\sum_i v_i\partial f_0/\partial u_i=0$，所以所有偏导数为零，$f_0$ 的各变量指数均为偶数。反向由不变元 $u_i^2+u_i v_i$ 给出。题列在特征二下的生成叙述不能按字面成立；那些元既不生成 $A'$，也不能独自生成 $A$，例如 $u_0v_1+u_1v_0$ 是另一个不变量，按总次数二比较单项式即知它不在所列生成元的代数中。

**(b)** 在特征非二时，由 (a) 得
$\mathfrak mA'=(v_i,y_i y_j:i,j\ge0)$；在特征二时，由模 $I$ 的像的计算得
$\mathfrak mA'=(v_i,u_i^2:i\ge0)$。两者都真含于 $\mathfrak m'$，准确地说是 $\sqrt{\mathfrak mA'}=\mathfrak m'$。所以 $\mathfrak m'$ 是唯一在 $\mathfrak m$ 上的**素理想**，且两个剩余域均为 $k_0$，典则同构。另一方面 $A'/\mathfrak mA'$ 作为 $k_0$-向量空间包含无限多独立的一次剩余类，因此 $A'$ 不可能是有限生成 $A$-模，这完成了 (a) 中的断言。

**(c)** 每个 $v_i$ 已属于 $A$，故 $\mathfrak pA'=\mathfrak p'$，由整扩张中同一收缩的素理想不可严格包含知所称唯一性。若特征非二，归约后 $k$ 是 $k_0(u_i)$ 在同时取负下的不变子域，故 $k'/k$ 可分二次。若特征二，由 (a) 有 $k=k_0(u_i^2)$、$k'=k_0(u_i)$，纯不可分且指数为一。对任意 $n$，任取 $n$ 个独立变量，其指数为 $0$ 或 $1$ 的单项式在 $k$ 上独立（清分母并按各变量指数的奇偶比较），所以此扩张次数无限。

---
