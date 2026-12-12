## 题面

**第 28 题**

设 A 是诺特整闭局部环，K 是其分式域，x 是 K - A 中的元素，B 是环 A[x]，且 p 是 B 的一个极大理想。设 a、b 是 A 的非零元素，满足 bx = a。

**a)** 环 B $\left[\frac{1}{b}\right]$ 是整闭的。

**b)** 存在一个系数在 A 中的首一多项式 $f$，使得 $f(x)\in\mathfrak{p}$。

**c)** 设 E 是通过将 $f(X)$ 的根添加到 K 所得的域，A' 是 A 在 E 中的整闭包，B' 是环 A'[x]。设 $\mathfrak{p}'$ 是位于 p 之上的 B' 的一个极大理想。则 $B'_{\mathfrak{p}'}$ 的整闭包是有限 $B'_{\mathfrak{p}'}$-代数。（使用前一个习题。）

**d)** $\mathbf{B}_{\mathfrak{p}'}^{\prime}$ 的整闭包是有限 $\mathbf{B}_{\mathfrak{p}'}^{\prime}$-代数。（使用习题 26。）

**e)** $B_{p}$ 的整闭包是有限 $B_{p}$-代数。

## 解答

**a)** $x=a/b$，故 $B[1/b]=A[1/b]$，它是整闭环。

**b)** 法文原版也未要求 $\mathfrak p\cap A=\mathfrak m_A$，此时 b) 不成立。取 $A=k[t]_{(t)}$、$x=1/t$、$B=k(t)$、$\mathfrak p=(0)$。满足 $tx=1$，但若有 $f(x)\in\mathfrak p$ 的首一 $f\in A[X]$，则 $x$ 应在 $A$ 上整，与 $A$ 整闭且 $x\notin A$ 矛盾。

若 $\mathfrak p\cap A=\mathfrak m_A$，则 $B/\mathfrak p$ 是由 $\bar x$ 生成的有限型 $A/\mathfrak m_A$-代数，且为域。由 Zariski 引理，$\bar x$ 代数，提升其首一极小多项式即得 $f$。在证明后续局部结论时，可先将 $A$ 换成 $A_{\mathfrak p\cap A}$：这不改变 $B_{\mathfrak p}$。若 $x$ 已属于新的系数环，所求整闭包就是该正规局部环。

**c)** 以下给出与习题 27 和 29 相接的情形，其中沿用习题 27 的 Nagata 假设。令 $f$ 依修正后的 b) 选取，$E$ 为其分裂域。$A'$ 是 $A$ 的有限代数，且是整闭 Nagata 环。对任意 $\mathfrak p'$，因 $f(x)=\prod_i(x-z_i)\in\mathfrak p'$，可选根 $z_i\in A'$ 使 $y=x-z_i\in\mathfrak p'$。取 $\mathfrak n=\mathfrak p'\cap A'$。有 $B'_{\mathfrak p'}=(A'_{\mathfrak n}[y])_{\mathfrak p'}$（以同一符号记延展后的素理想）。若 $y\in A'_{\mathfrak n}$，这个环已经整闭；否则对 $A'_{\mathfrak n}$、$y$ 使用习题 27，得其整闭包有限。

**d)** 原版此处的下标为 $\mathfrak p$，即先用 $B\setminus\mathfrak p$ 局部化 $B'$，不是重复 c) 的 $\mathfrak p'$。记所得半局部环为 $C$，它有限于 $B_{\mathfrak p}$。其各极大理想来自 $\mathfrak p'$，故 c) 给出各局部的整闭包有限；并且 $C[1/b]$ 是整闭环 $A'[1/b]$ 的局部化。应用习题 26，$C$ 的整闭包在 $C$ 上有限。

**e)** 该整闭包也有限于 $B_{\mathfrak p}$，并包含 $B_{\mathfrak p}$ 在原分式域中的整闭包。后者为 Noether 环 $B_{\mathfrak p}$ 上的子模，故有限。以上使用了 Nagata 假设。

**原条件下 c)–e) 的反例。** 取 Nagata 构造的二维正规 Noether 局部整环 $A$，其完备化不既约。具体而言，在特征 $2$ 下取 $k=k_0(u_i,v_i:i\ge0)$，其中 $k_0$ 完美，$u_i,v_i$ 代数独立。令 $A=k^2[[a,b]][k,c]$，其中 $c=\sum_{i\ge0}(u_i a^i+v_i b^i)$。Nagata 证明了该环具有上述性质；$a,b$ 是一组参数。[Nagata, *An Example of Normal Local Ring Which Is Analytically Ramified*](https://doi.org/10.1017/S0027763000023333)

令 $I=(a,b)$、$x=a/b$、$B=A[x]$，并取 $\mathfrak p$ 为 $B/\mathfrak m_A B=k[x]$ 中理想 $(x)$ 的逆像。正规二维局部环满足 $S_2$，故 $a,b$ 是正则序列。特别地 $a/b\notin A$。由习题 27 a) 和 $a$ 在 $A/bA$ 中正则，$B=A[X]/(bX-a)$，从而 $B/bB=(A/I)[X]$。我们有
$$
b^nB_{\mathfrak p}\cap A=I^n\qquad(n\ge0).
$$
包含 $I^n\subset b^nB_{\mathfrak p}$ 由 $a=bx$ 得到。反过来，若 $0\ne r\in A$ 的 $I$-进阶为 $d<n$，则 $r/b^d\in B$，模 $b$ 后是非零多项式：由于 $(a,b)$ 是正则序列，$\operatorname{gr}_I A=(A/I)[U,V]$，所以 $r$ 的 $d$ 次初始式在 $U=X,V=1$ 时非零。$B\setminus\mathfrak p$ 的每个元素模 $b$ 后在 $(A/I)[X]$ 有至少一个单位系数。这样的多项式不是零因子：按 Artin 局部环 $A/I$ 的极大理想幂滤过，它在每个分次层乘以一个非零的 $k$-多项式。故 $r/b^d$ 在 $B_{\mathfrak p}/bB_{\mathfrak p}$ 中仍非零，证明交式。

设 $B_{\mathfrak p}$ 的整闭包在 $B_{\mathfrak p}$ 上有限。给有限个生成元清分母，可取 $s\in A\setminus0$，使 $s$ 乘整闭包后落入 $B_{\mathfrak p}$。令 $\overline{I^n}$ 表示理想 $I^n$ 的整闭包。任一 $z\in\overline{I^n}$ 给出 $z/b^n$ 在 $B_{\mathfrak p}$ 上整，因为 $IB_{\mathfrak p}=bB_{\mathfrak p}$。由交式 $sz\in I^n$。再用 Artin–Rees 于 $sA\subset A$，对所有充分大的 $n$ 得 $s\overline{I^n}\subset I^n\cap sA\subset sI^{n-c_0}$，其中 $c_0$ 固定。约去 $s$ 即得 $\overline{I^n}\subset I^{n-c_0}$。Rees 对极大理想准素理想的判据表明，此时 $A$ 的完备化既约，矛盾。[Huneke–Swanson, *Integral Closure*, 定理 9.1.2](https://www.math.purdue.edu/~iswanso/book/SwansonHuneke.pdf#page=200)

因此 e) 在原条件下不成立。此反例中 $x\in\mathfrak p$，可在 b) 取 $f=X$。此时 $E=K$、$A'=A$、$B'=B$、$\mathfrak p'=\mathfrak p$，故同一反例也否定原条件下的 c) 与 d)。

---
