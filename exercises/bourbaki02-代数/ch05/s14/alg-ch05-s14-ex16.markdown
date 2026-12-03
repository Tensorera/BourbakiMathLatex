## 题面

a) 设 K 是一个代数闭域，$\Omega$ 是 K 的一个代数闭扩张，E 是 $\Omega$ 的一个子扩张，$x$ 是 $\Omega$ 的一个在 E 上超越的元素。设 $\overline{\mathbf{K}(x)}$ 是 $\mathbf{K}(x)$ 在 $\Omega$ 中的相对代数闭包，并令 $\mathbf{M} = \operatorname{E}(\overline{\mathbf{K}(x)})$ ；证明 M 是 $\operatorname{E}(x)$ 的一个无限次代数扩张。（注意，对每个整数 $m > 1$ ，多项式 $\mathbf{X}^m - x$ 在 $\operatorname{E}(x)[\mathbf{X}]$ 中不可约（V，第 91 页，注记）。

b) 设 E 是一个代数闭域，F 是 E 的一个有限生成扩张。证明 F 的每个代数闭子域必然包含在 E 中。（否则将存在一个代数闭的子域 $L \subset F$ ，以及一个在 E 上超越的元素 $x \in L$ 。应用 a)，取 K 为 E 的素子域在 E 中的相对代数闭包，并注意 M 应在 E 上有限生成。）

## 解答

**a)** $\overline{K(x)}$ 在 $K(x)$ 上代数，故 $M=E(\overline{K(x)})$ 在 $E(x)$ 上代数。对每个 $m>1$，它包含一个 $X^m-x$ 的根，而 $X^m-x$ 在 $E[x][X]$ 上对素元 $x$ 满足 Eisenstein 判据。因此该根对 $E(x)$ 的次数为 $m$，使 $[M:E(x)]$ 无界。

**b)** 若代数闭子域 $L\subset F$ 不包含于 $E$，取 $x\in L\setminus E$。由于 $E$ 代数闭，$x$ 在 $E$ 上超越。取 $F$ 的一个代数闭包 $\Omega$。$E$ 与 $L$ 都包含素子域在 $\Omega$ 中的代数闭包 $K$，因为两域都代数闭。于是 $L$ 包含 $\overline{K(x)}$，$M=E(\overline{K(x)})$ 落在 $F$ 中。取 $F/E(x)$ 的超越基 $B$。$F/E(x)(B)$ 有限次，因为 $F/E$ 有限生成。又 $M/E(x)$ 代数，故 $B$ 在 $M$ 上依然代数无关，$[M(B):E(x)(B)]=[M:E(x)]$（基在纯超越扩张后保持线性无关）。因 $M(B)\subset F$，右端必须有限，与 a) 矛盾。

---
