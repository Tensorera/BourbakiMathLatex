## 题面

**第 9 题**

设 $\Gamma$ 为加法单群 $\mathbf{N}$ 的一个子单群，使得 $\mathbf{N} - \Gamma$ 有限；用 $c$ 表示使 $\Gamma$ 包含所有整数 $\geqslant c$ 的最小整数。设 $k$ 为域，B 为环 $k[[T]]$，$\mathrm{K} = k((\mathrm{T}))$ 为其分式域，A 为 B 的一个子 $k$-代数，由元素 $\mathrm{T}^{\gamma}$（$\gamma \in \Gamma$）生成。

**a)** 证明 A 是维数 1 的局部整 Noether 环，其分式域为 K，整闭包为 B；理想 c = A : B 等于 BT $^{c}$。

**b)** 为使 A 是 Gorenstein 环，必须且只需 $c = 2\operatorname{Card}(\mathbf{N} - \Gamma)$。

**c)** 设 $\Omega$ 为 K 中由元素 $T^{-\alpha}$（$\alpha \notin \Gamma$）生成的 A-子模。证明 $K/\Omega$ 是 Matlis A-模（利用 § 8 命题 2），且 $\Omega$ 是对偶化 A-模。

## 解答

**a)** 为得到题称局部环，须把「生成」理解为在 $k[[T]]$ 中拓扑生成，即 $A=k[[T^\Gamma]]$ 是支撑在 $\Gamma$ 的形式幂级数环。若按通常代数生成，则连 $\Gamma=\mathbf N$ 时也只得到非局部的 $k[T]$，其分式域为 $k(T)$。

取一个正整数 $e\in\Gamma$。对每个模 $e$ 的剩余类，$\Gamma$ 有最小代表 $s_i$，该类在 $\Gamma$ 中恰为 $s_i+e\mathbf N$。故 $A$ 是有限自由的 $k[[T^e]]$-模，其基为 $T^{s_i}$，且 $A$ 是一维 Noether 整环。常数项非零的级数由几何级数在 $A$ 内求逆，故 $A$ 局部。因 $T^cB\subset A$，分式域含 $B$，且等于 $K$。$B$ 同样有限于 $k[[T^e]]$，故整于 $A$；又它是离散赋值环，正是整闭包。导子 $A:B$ 是 $B$ 的理想，包含 $T^cB$；若其中还含赋值 $j<c$ 的元素，就含整个 $T^jB$，这与 $c$ 的最小性矛盾。

**c)** 此处 $\alpha$ 遍历 $\mathbf Z\setminus\Gamma$。令 $\lambda(z)$ 为 Laurent 级数的常数项，则
$$
\Omega=\{z\in K:\lambda(az)=0\ \text{对所有 }a\in A\}.
$$
右侧恰为系数仅落在 $\Delta=\{n\in\mathbf Z:-n\notin\Gamma\}$ 的 Laurent 级数。$\Delta$ 下方有界，在每个模 $e$ 的剩余类恰由该类的最小元素加 $e\mathbf N$ 给出，故右侧确实由有限个题给单项式生成。这也证明 $\Omega$ 有限生成。

配对 $z\mapsto(a\mapsto\lambda(az))$ 把 $K/\Omega$ 识别为 $A$ 的连续 $k$-线性对偶 $E$。每个 Laurent 级数给连续泛函；反过来，连续泛函只用到有限多个单项式系数，因为 $\mathfrak m^n$ 构成的拓扑与 $T$ 的诱导拓扑相同（$T^{ne+c}B\subset \mathfrak m^n$ 且 $\mathfrak m^n\subset T^nB$）。$E$ 的底座是一维。它内射可直接用 Baer 判据：若 $J$ 是理想，$f:J\to E$ 是线性映射，有限生成性给 $\mathfrak m^r f(J)=0$。于是 $a\mapsto f(a)(1)$ 杀掉 $\mathfrak m^rJ$。由 Artin–Rees，它经 $J/(J\cap\mathfrak m^n)$ 因子分解，进而延拓为 $A/\mathfrak m^n$ 上的 $k$-线性泛函 $\eta$；$f(a)(b)=f(ab)(1)=\eta(ab)$，所以由 $a\mapsto a\eta$ 延拓。因此 $E$ 为 Matlis 模。

分式域 $K$ 对整环 $A$ 内射，因为任一非零理想到 $K$ 的线性映射都是乘一个固定分式。故 $0\to\Omega\to K\to E\to0$ 是内射分解，且 $\operatorname{Hom}_A(k,K)=0$、$\operatorname{Hom}_A(k,E)=k$。由 Bass 数定义，$\Omega$ 对偶化。

**b)** 若 $\Gamma=\mathbf N$，则 $A=B$，等式成立。否则令 $f=c-1$ 为最大缺口，$g=\#(\mathbf N\setminus\Gamma)$。$\Omega$ 的最小赋值为 $-f$。若 $\Omega=zA$，其赋值集等于 $-f+\Gamma$；反之若 $\Delta=-f+\Gamma$，按级数的支撑已知 $\Omega=T^{-f}A$。因此 $A$ Gorenstein 等价于 $\Gamma=f+\Delta=\{j:f-j\notin\Gamma\}$。这个条件在区间 $[0,f]$ 外自动成立，在区间内则由两集合的包含关系及基数判断：$j,f-j$ 不可能同时属于 $\Gamma$，故 $\Gamma\cap[0,f]$ 包含于缺口的反射，其基数为 $c-g$，反射集合基数为 $g$。两集合相等恰在 $c=2g$ 时。

---
