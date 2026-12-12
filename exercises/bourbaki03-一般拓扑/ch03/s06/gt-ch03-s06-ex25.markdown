## 题面

a) 设 $a \neq o$ 是一个 $p$ 进数。则映射 $n \to a^n$ 在 $\mathbf{Z}$ 上（作为 $\mathbf{Q}_p$ 的子空间）连续，当且仅当 $a \in 1 + \mathfrak{p}$ 。若此条件满足，试证 $n \to a^n$ 在 $\mathbf{Z}$ 上一致连续，并且可延拓为 $\mathbf{Z}_p$ 到 U 中的连续同态，记作 $x \to a^x$ ，当 $a \neq 1$ 时它是单射。若 $p > 2$ 且 $m$ 是使 $a \in 1 + \mathfrak{p}^m$ 的最大整数，则 $x \to a^x$ 是 $\mathbf{Z}_p$ 到 $1 + \mathfrak{p}^m$ 上的一个同构。当 $p = 2$ 时这个命题应如何修改？b) 试证：$\mathbf{Z}_p$ 到 U 中的每个连续同态都具有 $x \to a^x$ 的形式，其中 $a \in 1 + \mathfrak{p}$ [若 $f$ 是这样一个同态且 $f(1) = a$ ，则 $f(n) = a^n$ 对 $n \in \mathbf{Z}]$ 成立。

c) 试证：映射 $(x, y) \to x^y$ 在 $(1 + \mathfrak{p}) \times \mathbf{Z}_p$ 上连续。若 $p > 2$ 、$b \in \mathbf{Z}_p$ ，且 $m$ 是使 $b \in \mathfrak{p}^m$ 的最大整数，则映射 $x \to x^b$ 是乘法群 $1 + \mathfrak{p}$ 到乘法子群 $1 + \mathfrak{p}^{m+1}$ 上的一个同构[利用习题 24 b)]。当 $p = 2$ 时这个命题应如何修改？

d) 若 $n$ 是与 $p - 1$ 和 $p$ 都互素的整数，试证映射 $x \to x^n$ 是乘法群 U 的一个自同构[利用习题 24 c)]。

## 解答

仍记 \(U_m=1+p^m\mathbf Z_p\)。

**(a)** \(\mathbf Z\) 中 \(p^k\to0\)。若 \(n\mapsto a^n\) 连续，必有 \(a^{p^k}\to1\)，这先迫使 \(v_p(a)=0\)，再由 \(a^{p^k}\equiv a\bmod p\) 迫使 \(a\equiv1\bmod p\)。反之，由二项展开，对所有 \(a\in U_1\) 和 \(k\ge0\)，有
\[
 a^{p^k}\equiv1\pmod{p^{k+1}}.
\]
因 \(U_{k+1}\) 是群，若 \(m\equiv n\bmod p^k\)，则 \(a^{m-n}\in U_{k+1}\)。这证明一致连续性，故有唯一连续延拓 \(x\mapsto a^x\) 到 \(\mathbf Z_p\)，仍为群同态，像为 \(\overline{\langle a\rangle}\)。

若 \(p\) 奇、\(a\ne1\)，令 \(m=v_p(a-1)\)。第 24(b) 题的赋值公式说明延拓后，对 \(x\ne0\) 有 \(v_p(a^x-1)=m+v_p(x)\)：用趋于 \(x\) 的整数列，每个足够靠后的整数的赋值与 \(x\) 相同，并利用固定赋值集合开闭。故此映射单射，且像为 \(U_m\)，因此为拓扑同构。

若 \(p=2\)，写 \(a=\varepsilon w\)，\(\varepsilon\in\{\pm1\}\)、\(w\in U_2\)。则 \(a^x=\varepsilon^{x\bmod2}w^x\)。若 \(w\ne1\)，其 \(w^x\) 分量给出到 \(U_{v_2(w-1)}\) 的拓扑同构，故 \(a^x\) 单射；像在 \(\varepsilon=1\) 时是该 \(U_m\)，在 \(\varepsilon=-1\) 时是其非平凡符号同态的图。若 \(a=1\)，映射平凡；若 \(a=-1\)，核为 \(2\mathbf Z_2\)，像为 \(\{\pm1\}\)。因此题面未注明的单射断言须排除 \(p=2,\ a=-1\)。

**(b)** 连续同态 \(f:\mathbf Z_p\to U\) 由 \(a=f(1)\) 唯一决定，因为它在稠密子群 \(\mathbf Z\) 上为 \(n\mapsto a^n\)。由 (a)，\(a\in U_1\)，而延拓就是 \(x\mapsto a^x\)。

**(c)** 上面模 \(p^{k+1}\) 的一致估计不依赖 \(a\)。故 \(a^x\bmod p^{k+1}\) 只依赖 \(x\bmod p^k\) 与 \(a\bmod p^{k+1}\)，对第一项用整数逼近，对第二项用整数次幂在有限商中良定义。于是 \((a,x)\mapsto a^x\) 联合连续。

对奇 \(p\)，取 \(g=1+p\)，由 (a) 得 \(\mathbf Z_p\cong U_1,\ x\mapsto g^x\)。在此坐标下 \(a\mapsto a^b\) 就是乘 \(b\)，因为该等式先对整数次幂成立，再连续延拓。若 \(b\ne0\) 且 \(v_p(b)=m\)，它单射，像在指数坐标中是 \(p^m\mathbf Z_p\)，故在 \(U_1\) 中为 \(U_{m+1}\)。若 \(b=0\)，像为 \(\{1\}\)。

对 \(p=2\)，用 \(g=5\) 得 \(U_2\cong\mathbf Z_2\)，配合符号 \(U_1=\{\pm1\}\times U_2\)。\(b\) 奇时幂映射是自同构。若 \(b\ne0\) 且 \(m=v_2(b)\ge1\)，符号被消去，核为 \(\{\pm1\}\)，像为 \(U_{m+2}\)。\(b=0\) 时仍为平凡同态。

**(d)** 奇 \(p\) 时 \(U=\mu_{p-1}\times U_1\)，在第一因子上因 \(\gcd(n,p-1)=1\) 而为自同构，在第二因子上对应乘 \(n\)，因 \(p\nmid n\) 也是自同构。\(p=2\) 时 \(n\) 奇，已由 (c) 得到。

---
