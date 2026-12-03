## 题面

a) 设 $(\mathbf{M}_{\alpha})_{\alpha \in I}$ 是相对于可数集 I 的 A-模的一个归纳系统，M 为其极限， $n$ 为一个整数 $\geqslant 0$ 。证明如果 $\mathrm{dp}_{\mathbf{A}}(\mathbf{M}_{\alpha}) \leqslant n$ 对所有 $\alpha \in I$ 成立，则 $\mathrm{dp}_{\mathbf{A}}(\mathbf{M}) \leqslant n + 1$ （化归到 $n = 0$ 且 $I = N$ 的情形，然后写出正合列 $0 \to \bigoplus_{n} \mathbf{M}_{n} \to \bigoplus_{n} \mathbf{M}_{n} \to \mathbf{M} \to 0$ ）。

b) 设 P 是一个平坦 A-模，它具有一个表示 $\mathbf{A}^{(\mathbb{S})}\to\mathbf{A}^{(\mathbb{T})}\to\mathbf{P}\to0$ ，其中集合 S 是可数的。由 a) 推出 dp $_{\mathbb{A}}(\mathbb{P})\leqslant1$ 。

c) 假设环 A 的每个左理想都由一个可数元素集合生成。证明：对于由可数族元素生成的每个 A-模 M，有 dpA(M) ≤ dplA(M) + 1。由此推出不等式 dh(A) ≤ td(A) + 1 以及 | dh(A) - dh(A°)| ≤ 1。（利用第 181 页习题 12、第 202 页习题 8，以及 b）。）

## 解答

**a)** 一个可数有向指标集允许取一个递增的共尾序列，把依次枚举的指标逐个纳入上界即可。记该序列的转移为 $f_i:X_i\to X_{i+1}$。有正合列
$$
0\to\bigoplus_i X_i\xrightarrow{1-S}\bigoplus_i X_i\to M\to0,\qquad
S|_{X_i}=\iota_{i+1} f_i.
$$
单射性由从最低非零坐标比较得出；余核施加的恰是上极限的转移关系。两直和的投射维数至多 $n$，由维数平移得 $\operatorname{dp}_A M\le n+1$。

**b)** 每个关系生成元只涉及有限个自由坐标，全部关系局限于可数个坐标 $T_0\subset T$。于是 $P$ 是自由模 $A^{(T\setminus T_0)}$ 与一个可数表示的平坦模 $P_0$ 的直和。由 Govorov–Lazard 定理，$P_0$ 是有限秩自由模的滤过上极限。把 $P_0$ 的可数个指定生成元分别提升到这些项；对每个指定关系，选一个项同时接收该关系的有限多个提升，再移到一个使关系为零的项。这些有限组条件共只使用可数个指标，将它们扩为一个可数有向子集。记子系统的极限为 $L$，则提升定义 $P_0\to L$，合成 $L\to P_0$ 给出恒等。由 a)，$L$ 投射维数至多 $1$，其直和项 $P_0$ 也如此。

**c)** 可数秩自由模的每个子模都可数生成：逐次与前 $j$ 个坐标相交，这些相交项的相继商可嵌入 $A$ 成为左理想，逐次提升可数生成组即可。因此可数生成模有逐项可数生成的自由分解，且合冲模都可数表示。若 $d=\operatorname{dpl}_A M$ 有限，第 $d$ 个合冲模平坦，由 b) 投射维数至多 $1$，故 $\operatorname{dp}_A M\le d+1$。对所有循环左模用习题 6 和 8 得 $\operatorname{dh}(A)\le\operatorname{td}(A)+1$。

若右理想也可数生成，可将同样论证用于 $A^\circ$。两侧 tor 维数相同，于是当两侧同调维数有限时，二者之差的绝对值至多 $1$；任一侧无穷时另一侧也无穷。印本最后一式在仅有左侧假设时不成立。例如 Jategaonkar 构造了左诺特整环，其左同调维数为 $1$、右同调维数为 $3$，而左诺特性保证每个左理想甚至有限生成。[Jategaonkar 的构造](https://www.academia.edu/107933326/A_counter_example_in_ring_theory_and_homological_algebra)

---
