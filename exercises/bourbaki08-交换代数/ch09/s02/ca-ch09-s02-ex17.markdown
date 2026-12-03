## 题面

**第 17 题**

在 § 2 的习题中，$p$ 是一个固定的素数。若 $a$ 是环 A 的理想，则用 $a^p$ 表示由元素 $a^p$（其中 $a$ 取遍 $a$）所生成的理想。

设 A 是完备离散赋值环，其剩余域 k 是特征为 p 的完美域，其分式域的特征为 0。设 f 是从 W(k) 到 A 的、在剩余域 k 上诱导恒等映射的唯一同态。最后，设 π 是 A 的一个单值化元。

**a)** 存在系数在 $f(\mathbf{W}(k))$ 中的 Eisenstein 多项式 P，使得 $\mathbf{P}(\pi)=0$（利用 VIII, § 5, n° 4）。

**b)** 用 $e$ 表示 $p$ 的赋值。对每个整数 $n \geqslant 0$，用 $U_n$ 表示乘法群 $1 + m_A^n$，并置 $\lambda(n) = \inf(np, n + e)$，$e_1 = e/(p - 1)$。设 $u$ 是 $k^*$ 中元素 $p\pi^{-e}$ 的类。用 $\varphi$ 表示 $U_1$ 的把 $x$ 映为 $x^p$ 的自同态。于是，对每个整数 $n \geqslant 1$，有 $\varphi(U_n) \subset U_{\lambda(n)}$，$\varphi(U_{n+1}) \subset U_{\lambda(n)+1}$，且诱导同态 $\varphi_n: U_n/U_{n+1} \to U_{\lambda(n)}/U_{\lambda(n)+1}$ 当 $n \neq e_1$ 时是同构。若 $n = e_1$，则 $\varphi_n$ 是单射当且仅当方程 $x^{p-1} + u = 0$ 在 $k$ 中无解，且是满射当且仅当方程 $x^p + ux = y$ 在 $k$ 中有解（对每个 $y \in k$）。

**c)** 下列两个条件等价：

**(i)** A 包含 p 次单位根；

**(ii)** $e_1$ 是整数且方程 $x^{p - 1} + u = 0$ 在 $k$ 中有一个解。

**d)** A 的拓扑在 $\mathbf{U}_1$ 上诱导的拓扑与 $\mathbf{U}_1$ 的 p-进拓扑一致。

**e)** 用 S 表示由整数 $n \geqslant 1$（使 A 包含 $p^n$-次单位根）组成的集合。则 $s = \text{Card}(S)$ 是有限的。

**f)** 用 I 表示整数 $i$（与 $p$ 互素且满足 $1 \leqslant i < e + e_1$）组成的集合。则有 Card(I) = $e$，且 $\mathbf{N} - \{0\}$ 在 $\lambda$ 之下的像是 $\mathbf{N} - (\mathbf{I} \cup \{0\})$。

**g)** 若 $e_1$ 是整数且 $\varphi_{e_1}$ 不是满射，则置 $\mathbf{I}' = \mathbf{I} \cup \{e + e_1\}$；否则置 $\mathbf{I}' = \mathbf{I}$。对每个整数 $i \in \mathbf{I}'$，用 $\pi_i$ 表示 A 中赋值为 $i$ 的一个元素。则从 $\mathbf{W}(k)^{\mathbf{I}'}$ 到 $\mathbf{U}_1$ 中的、把 $(a_i)_{i \in \mathbf{I}'}$ 映为 $\prod_{i \in \mathbf{I}'} (1 + \pi_i)^{a_i}$ 的映射是满射；它是

$\mathbf{Z}_{p}$-模的一个同态。

$h)$ 设 $n$ 是 $>e_{1}$ 的整数，$\mathbf{I}(n)$ 是区间 $[n, \lambda(n) - 1]$（$\mathbf{N}$ 的）。对每个整数 $i \in \mathbf{I}(n)$，用 $\pi_{i}$ 表示 $\mathbf{A}$ 中赋值为 $i$ 的一个元素。则从 $\mathbf{W}(k)^{\mathbf{I}(n)}$ 到 $\mathbf{U}_{n}$ 的、把 $(a_{i})_{i \in \mathbf{I}(n)}$ 映为 $\prod_{i \in \mathbf{I}(n)} (1 + \pi_{i})^{a_{i}}$ 的映射是 $\mathbf{Z}_{p}$-模的同构。

**i)** 假设 $k$ 有限，并用 $d$ 表示 A 的分式域在 $\mathbf{Q}_{p}$ 上的次数。则 $\mathbf{Z}_{p}$-模 $1 + m_{\mathbf{A}}$ 同构于 $(\mathbf{Z}/p^{s}\mathbf{Z}) \times \mathbf{Z}_{p}^{d}$。（可利用前面各问，也可利用第 73 页习题 13。）

## 解答

---
