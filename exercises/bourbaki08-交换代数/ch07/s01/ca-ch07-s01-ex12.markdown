## 题面

**第 12 题**

**(a)** 设 $\mathbf{A}$ 是整闭整环，$f(\mathbf{X}) = \sum_{i} a_i \mathbf{X}^i$ 与 $g(\mathbf{X}) = \sum_{j} b_j \mathbf{X}^j$ 是 $\mathbf{A}[\mathbf{X}]$ 中的两个多项式；证明：若 $c \in \mathbf{A}$ 使 $f(\mathbf{X}) g(\mathbf{X})$ 的所有系数都属于 $\mathbf{A}c$ ，则所有乘积 $a_i b_j$ 都属于 $\mathbf{A}c$ （化归为 $\mathbf{A}$ 是赋值环的情形）。

**(b)** 若 A 是习题 1 中定义的环，给出两个次数为 1 的多项式 $f, g$ （在 A[X] 中）及一个元素 $c \in \mathbf{A}$ 的例子，使 (a) 的结论对它们不成立（取 $c = \mathbf{T}^4 + \mathbf{T}^5$ ）。

**(c)** 在 (a) 的假设下，设 a、b、c 分别是由 f、g 与 fg 的系数生成的 A 的理想：证明 $\text{div}(c) = \text{div}(a) + \text{div}(b)$ 。给出 $\tilde{c} \neq \tilde{a}\tilde{b}$ 的一个例子。证明：若 c 是主理想，则 c = ab，且 a 与 b 都可逆；若进而 A 是局部环，则 a 与 b 都是主理想。

## 解答

**(a)** $c=0$ 时因整环性，其中一个因子为零，可直接验证。设 $c\ne0$，在分式域中对每个包含整闭环 $A$ 的赋值环取赋值 $v$。多项式的 Gauss 值（所有系数的最小赋值）在相乘时相加：把各多项式除以一个最小赋值的系数，归约到剩余域后两个非零多项式的积仍非零。由题设得
$$
v(a_i b_j)\ge\min_i v(a_i)+\min_j v(b_j)
=\min_{\ell}v((fg)_\ell)\ge v(c).
$$
故 $a_i b_j/c$ 在每个这类赋值环中。它们的交为整闭环 $A$，结论成立。

**(b)** 在习题 1 的 $A$ 中取
$$
f=T^2+(T^2+T^3)X,\qquad g=T^2+T^3+T^2 X,\qquad c=T^4+T^5 .
$$
乘积的常数项和二次项均为 $c$，一次项为 $2c+T^6$，而 $T^6/c=T^2/(1+T)\in A$。但是一个交叉乘积为 $T^4$，且 $T^4/c=(1+T)^{-1}$ 的一次系数不为零，故 $T^4\notin Ac$。这在任意特征成立。

**(c)** 对非零 $f,g$，有 $\mathfrak c\subseteq\mathfrak a\mathfrak b$。反之任一包含 $\mathfrak c$ 的主分式理想，由 (a) 也包含 $\mathfrak a\mathfrak b$（若生成元在分式域中，先将它和 $f$ 同乘一个公共分母）。故两个理想有相同的除性包，得 $\operatorname{div}\mathfrak c=\operatorname{div}\mathfrak a+\operatorname{div}\mathfrak b$。

取习题 2 (b) 的正常整环，在新的未定元 $Z$ 上取 $f=g=X+yZ$。则 $\mathfrak a=\mathfrak b=\mathfrak p=(X,y)$ 本身除性，但 $\widetilde{\mathfrak c}=\widetilde{\mathfrak p^2}=AX\ne\mathfrak p^2=\tilde{\mathfrak a}\tilde{\mathfrak b}$。若 $\mathfrak c=(r)\ne0$ 为主理想，则 $\mathfrak c=\widetilde{\mathfrak c}=\widetilde{\mathfrak a\mathfrak b}$，夹包含给出 $\mathfrak c=\mathfrak a\mathfrak b$。于是 $r^{-1}\mathfrak b$ 是 $\mathfrak a$ 的逆，反方向也然。局部环中可逆理想为主理想，故结论成立。

---
