## 题面

设 E 是一个非自反 Banach 空间，$E'$ 是它的强对偶，$E''$ 是 $E'$ 的强对偶，$E'''$ 是 $E''$ 的强对偶，$E^{IV}$ 是 $E'''$ 的强对偶。

**a)** 证明：在 $E^{\prime\prime}$ 中，$E^{\prime}$ 与 E 的正交子空间 $E^{\circ}$ （当 E 视为 $E^{\prime\prime}$ 的子空间时）是拓扑补，并且 $E^{\prime\prime}$ 到 $E^{\prime}$ 上（对于这个分解）的投影是范数为 1 的连续线性映射。与 exerc. 16, c) 相比较，推出 Banach 空间 $\mathcal{K}(A)$ （作为拓扑向量空间）不同构于任何 Banach 空间的强对偶。

**b)** 证明：$E^{IV}$ 是 $E^{\circ}$ 与 $E''$ 的拓扑直和，也是 $E^{\prime\circ}$ 与 $E^{\circ\circ}$ 的拓扑直和；我们有 $E'' \cap E^{\circ\circ} = E$ 。设 v 是 $E^{IV}$ 到其自身上的线性映射，它在 $E^{\circ}$ 上是恒同，而在 $E''$ 上是 $E''$ 到 $E^{\circ\circ}$ 上平行于 $E^{\circ}$ 的投影；证明 v 是一个等距，但对于拓扑 $\sigma(\mathrm{E}^{\mathrm{IV}}, \mathrm{E}''')$ 不连续。

## 解答

**(a)** 此处分解所在应为 $E'''$。记 $j_X:X\to X''$ 为典范等距嵌入。$j_E':E'''\to E'$ 为限制映射，满足 $j_E'j_{E'}=I$；其核为 $B=E^\perp$。于是
$$
E'''=A\oplus B,\qquad A=j_{E'}(E'),\quad P=j_{E'}j_E'
$$
是投到 $A$ 的范数一投影（$E\ne0$）。若某 Banach 空间 $X$ 的强对偶与 $c_0(A_0)$ 拓扑线性同构，对该同构取二次伴随，就得到双对偶的同构且对应典范子空间。由刚证分解，$X'$ 在 $X'''$ 中有补，故 $c_0(A_0)$ 在 $\ell^\infty(A_0)$ 中有补，与第 16 题 (c) 冲突。这里书中的 $\mathcal K$ 应指其闭包 $c_0$，如第 14 题。

**(b)** 作 $E'''$ 的对偶，得到 $E^{IV}=A^\perp\oplus B^\perp$；对 $E'$ 应用 (a)，又有 $E^{IV}=j_{E''}(E'')\oplus A^\perp$。这两处的同一个补空间是 $A^\perp$。由于 $B=E^\perp$ 且 $E$ 在 $E''$ 中强闭，由 Hahn–Banach，
$$
j_{E''}(E'')\cap B^\perp=j_{E''}(j_E(E)).
$$
写 $R=P'$，即投到 $B^\perp$ 且平行于 $A^\perp$ 的投影。于是题意的 $v$ 满足 $v(j_{E''}x+z)=Rj_{E''}x+z$，其中 $x\in E''$、$z\in A^\perp$。这是有界线性同构（两分解的坐标投影有界）。但原文的“等距”不成立：取 $x\in E''\setminus j_E(E)$，则 $d=(I-R)j_{E''}x\ne0$，且 $d\in A^\perp$ 被 $v$ 固定，所以 $v^n(j_{E''}x)=j_{E''}x-nd$ 的范数无界，排除等距性。

若 $v$ 弱星连续，则有线性转置 $S:E'''\to E'''$ 使 $(v\Phi)(\lambda)=\Phi(S\lambda)$。取非零 $\lambda\in B$。对 $\Phi=j_{E''}x$，$v\Phi$ 消灭 $B$，所以任何 $x\in E''$ 都满足 $(S\lambda)(x)=0$，从而 $S\lambda=0$。但取 $\Phi\in A^\perp$，由 $v\Phi=\Phi$ 又得 $\Phi(\lambda)=0$ 对所有此类 $\Phi$。于是 $\lambda\in A$，与 $A\cap B=\{0\}$ 矛盾。

---
