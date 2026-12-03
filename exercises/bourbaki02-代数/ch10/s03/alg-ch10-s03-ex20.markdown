## 题面

¶ 假设环 A 是交换环 k 上的一个代数。设 $\eta: k \to A$ 为由 $\eta(\lambda) = \lambda 1_{A}$ （当 $\lambda \in k$ ）定义的同态，并设 $\overline{A}$ 为其余核。若 $a$ 是 A 的一个元素，我们用 $\overline{a}$ 表示它在 $\overline{A}$ 中的类。我们设 $\mathrm{N}_{n}(\mathrm{A}) = \mathrm{A} \otimes_{k} \overline{\mathrm{A}}^{\otimes n} \otimes_{k} \mathrm{A}$ （当 $n \geqslant 0$ ）, $\mathrm{N}_{n}(\mathrm{A}) = 0$ （当 $n < 0$ ），且

$$
\mathrm{N} (\mathbf {A}) = \bigoplus_ {n \in \mathbf {Z}} \mathrm{N} _ {n} (\mathbf {A}).
$$

a) 证明存在 N(A) 的一个分次次数为 (-1) 的 (A, A)-自同态 d，使得

$$
\begin{array}{l} d (a \otimes \bar {a} _ {1} \otimes \dots \otimes \bar {a} _ {n} \otimes b) = a a _ {1} \otimes \bar {a} _ {2} \otimes \dots \otimes \bar {a} _ {n} \otimes b + \sum_ {i = 1} ^ {n - 1} (- 1) ^ {i} a \otimes \dots \otimes \overline {{a _ {i}}} \overline {{a _ {i + 1}}} \otimes \dots \otimes \bar {a} _ {n} \otimes b \\ \qquad + (- 1) ^ {n} a \otimes \bar {a} _ {1} \otimes \dots \otimes \bar {a} _ {n - 1} \otimes a _ {n} b \quad \text {for} \quad a, a _ {1},..., a _ {n}, b \in A \end{array}
$$

b) 证明 $d \circ d = 0$ ，使得 $\mathbf{N}(\mathbf{A})$ 是 $(\mathbf{A}, \mathbf{A})$ -双模的一个复形。若 M 是一个左 A-模，我们记 $\mathbf{N}(\mathbf{A}, \mathbf{M})$ 为 A-复形 $\mathbf{N}(\mathbf{A}) \otimes_{\mathbf{A}} \mathbf{M}$ 。

c) 设 B(A, M) 为 M 的标准分解（X，第 58 页）， $p: \mathrm{B}(\mathrm{A}, \mathrm{M}) \to \mathrm{N}(\mathrm{A}, \mathrm{M})$ 为由 $p(a_0 \otimes \cdots \otimes a_n \otimes m) = a_0 \otimes \overline{a}_1 \otimes \cdots \otimes \overline{a}_n \otimes m$ （当 $a_0, \ldots, a_n \in \mathbf{A}, m \in \mathbf{M}$ ）定义的 A-同态。证明 $p$ 是 A-复形的一个同伦等价（通过归纳构造一个在同伦意义下的逆映射）。

## 解答

a)、b) 先在普通双边 bar 复形 $U_n=A^{\otimes(n+2)}$ 上交错地乘相邻两因子。两个乘法位置的交换由结合律给出通常的面关系，因此 $d^2=0$。含有某一内部单位的纯张量生成的子模在微分下稳定：乘掉这个单位的两相邻项相等且符号相反，其余项仍有内部单位。逐张量因子取 $A/k1$ 的商正是对该子模取商（用张量积的右正合性），故微分下降到 $N_n(A)$ 并给出所示公式。中间项读作 $\overline{a_i a_{i+1}}$；各项相加才与代表无关。外侧乘法同微分交换，故为双模复形。

c) 在 $B(A,M)_n$ 中令 $s_i$ 在第 $i$ 个 $A$-因子后插入单位，记 $d_i$ 为各面映射，最后一面作用于 $M$。均为左 $A$-线性。设 $L^{(p)}_n=\bigcap_{0\le i<\min(p,n)}\ker d_i$，则 $L^{(p)}$ 是子复形。由面、退化关系，在其上取 $h_p=(-1)^ps_p$ 于 $n\ge p$，其余为零，有
$$
1-dh_p-h_pd =
\begin{cases}1-s_p d_p,&n>p,\\1,&n\le p.\end{cases}
$$
右边是到 $L^{(p+1)}$ 的投影，因为在 $n>p$ 有 $d_ps_p=1$，且所有较低面保持为零。依序复合这些同伦投影，任何给定次数中只有有限步有贡献，得到到 $L_n=\bigcap_{i<n}\ker d_i$ 的链投影，同伦于恒等（将各步的同伦与之前投影复合后求和）。

该投影的核正是退化子模 $\sum_i\operatorname{Im}s_i$。每步的改变量是退化项；反过来，前 $i$ 步都把一个 $s_i$ 的像送回其像，这是 $s_jd_js_i=s_i s_jd_j$ 对 $j<i$ 的结果，第 $i$ 步将其杀掉。故商复形 $N(A,M)$ 等同于 $L$，其到原复形的包含给出 $p$ 的同伦逆。

---
