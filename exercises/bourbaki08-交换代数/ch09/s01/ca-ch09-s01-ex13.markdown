## 题面

**第 13 题**

在习题 1 至 27 中，p 表示一个固定的素数。若 A 是一个环，则维特向量环 W(A) 指的是依附于素数 p 的那个维特向量环。

设 A 是特征 $p$ 的环。W(A) 按理想 $V_n(A)$ 的滤链与 W(A) 的环结构相容，以 gr $_{V}$ (W(A)) 表示相应的相伴分次环。对每个整数 $n \geqslant 0$，我们用 $\varphi_*^n A$ 表示赋以由同态 $\varphi^n: A \to A$ 所给出的 A -代数结构的环 A，其中 $\varphi$ 表示 $p$ 次幂映射。证明对每个整数 $n \geqslant 0$，从 A 到 $V_n(A)/V_{n+1}(A)$ 的、把 $x \in A$ 映到 $V^n\tau(x)$ 的类的映射，是 A -模 $\varphi_*^n A$ 到 A -模 gr $_{V}^n$ (W(A)) 上的同构。

$$
\bigoplus_ {n \in \mathbf {N}} \varphi_ {*} ^ {n} \mathrm{A}
$$

$(x, y) \mapsto \varphi^{n} x. \varphi^{m} y \text{ 从 } \varphi_{*}^{m} A \times \varphi_{*}^{n} A \text{ 到 } \varphi_{*}^{m+n} A \text{ (对每对正整数 } (m, n)).$ 证明前面的诸同构定义了一个分次 A -代数同构 $\bigoplus_{n\in \mathbf{N}}\varphi_{*}^{n} A \text{ 到 } gr_{V}(W(A))$。

## 解答

记 $V_i=V^iW(A)$。首个允许的坐标识别 $V_i/V_{i+1}$ 与 $A$ 的加法群；它的逆由 $x\mapsto V^i\tau(x)$ 给出。对首坐标为 $u$ 的 Witt 元 $h$，由 $hV^i(z)=V^i(F^i(h)z)$，该坐标上的作用是乘 $u^{p^i}$，故模结构正为 $\varphi_*^i A$。

为核对乘法，不妨 $m\le n$，先用一侧的 $V^n$ 公式及 $F^mV^m=p^m$：
$$
V^m(u)V^n(v)
 = V^n(p^mF^{n-m}(u)v)
 = V^{m+n}(F^n(u)F^m(v)).
$$
第二步用特征 $p$ 的 $p^m z=V^mF^m(z)$。这说明过滤为乘法过滤。取 $u=\tau(x)$、$v=\tau(y)$，由于 $F^i\tau(x)=\tau(x^{p^i})$ 并且 $\tau$ 保乘法，得到题给的 $x^{p^n}y^{p^m}$。$m=0$ 或 $n=0$ 也由同一式给标量作用与单位，故直和识别为分次 $A$-代数同构。

---
