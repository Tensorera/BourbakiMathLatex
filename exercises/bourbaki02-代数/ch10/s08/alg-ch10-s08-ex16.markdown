## 题面

设 A 是一个右诺特且左诺特的局部环，m 为其极大理想；我们用 $k_{s}$ （相应地， $k_{d}$ ）表示左（相应地，右）A-模 A/m。设 M 是一个 Tor $_{n+1}^{A}$ 有限生成左模，并设 n 为一个整数。a) 证明 dp $_{A}$ (M) $\leqslant$ n 当且仅当 Tor $_{n+1}^{A}$ ( $k_{d}$ , M) = 0（利用第 185 页习题 4）。

b) 证明有 $\mathrm{dh(A)} = \mathrm{dp}_{\mathbf{A}}(k_s)$ ；要使 $\mathrm{dh(A)} \leqslant n$ 成立，其充分必要条件是有

$$
\operatorname{Tor} _ {n + 1} ^ {\mathbf {A}} \left(k _ {d}, k _ {s}\right) = 0.
$$

c) 设 $x$ 是 $\mathbf{A}$ 的中心的一个元素，属于 $m$ ，使得比值为 $x$ 的位似映射在 $M$ 中是单射的。证明我们有 $\mathrm{dp}_{\mathrm{A}}(\mathrm{M}/x\mathrm{M}) = \mathrm{dp}_{\mathrm{A}}(\mathrm{M}) + 1$ （另参见习题 14）。

## 解答

**a)** 用有限生成模意义下的 Nakayama 引理，在每步选取使模 $\mathfrak m$ 后成为基的最小生成组。由左诺特性，可得有限秩自由模的极小分解 $P_\bullet$，且每步微分像落于 $\mathfrak mP_{\bullet-1}$。因此 $\operatorname{Tor}^A_{n+1}(k_d,M)\simeq P_{n+1}/\mathfrak mP_{n+1}$，此商为零等价于 $P_{n+1}=0$。这给出 $n\ge0$ 的结论；如允许 $n=-1$ 且约定零模维数为负无穷，同样由 Nakayama 得结论。

**b)** 同样的论证适用于右侧。若 $\operatorname{dp}_A k_s\le n$，则 $\operatorname{Tor}_{n+1}^A(k_d,k_s)=0$，用右侧判据得 $\operatorname{dp}_{A^\circ} k_d\le n$。所以对所有有限生成左模 $M$，都有 $\operatorname{Tor}_{n+1}^A(k_d,M)=0$，从而 $\operatorname{dp}_A M\le n$。由习题 6 得 $\operatorname{dh}(A)\le n$。其余方向由定义和 a) 得出。

**c)** 对 $0\to M\xrightarrow{x}M\to M/xM\to0$ 取 Tor。因 $x$ 中心，Tor 上由第二变量的 $x$ 得到的作用，也可由第一变量 $k_d$ 的 $x$ 得到，后者为零。因此对 $i\ge1$ 有
$$
0\to \operatorname{Tor}_i^A(k_d,M)
\to \operatorname{Tor}_i^A(k_d,M/xM)
\to \operatorname{Tor}_{i-1}^A(k_d,M)\to0.
$$
若 $M\ne0$，则其零次 Tor 非零。用 a) 读出最高非零次数，有限时增加一，无穷时仍无穷。零模在采用负无穷的约定时也满足等式。

---
