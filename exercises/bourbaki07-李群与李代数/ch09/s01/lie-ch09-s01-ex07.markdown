## 题面

**第 7 题**

对合李代数是指一个配备自同构 s 的（实）李代数 $\mathfrak{g}$，满足 $s \circ s = 1_{\mathfrak{g}}$。记 $\mathfrak{g}^{+}$（分别为 $\mathfrak{g}^{-}$）为 $\mathfrak{g}$ 中 s 对应于特征值 +1（分别为 -1）的特征子空间。

**a)** 证明 $\mathfrak{g}^{+}$ 是 $\mathfrak{g}$ 的子代数，且 $\mathfrak{g}^{-}$ 是一个 $\mathfrak{g}^{+}$-模；有 $[\mathfrak{g}^{-},\mathfrak{g}^{-}] \subset \mathfrak{g}^{+}$，并且 $\mathfrak{g}^{+}$ 与 $\mathfrak{g}^{-}$ 关于 Killing 型正交。

**b)** 证明下列条件等价：

**(i)** $\mathfrak{g}^{+}$-模 $\mathfrak{g}^{-}$ 是单模。

**(ii)** 代数 $\mathfrak{g}^{+}$ 在所有不同于 $\mathfrak{g}$ 的 $\mathfrak{g}$ 子代数中是极大的。若这些条件成立，且 $\mathfrak{g}^{+}$ 不包含 $\mathfrak{g}$ 的非零理想，则称对合李代数 $(\mathfrak{g}, s)$ 为不可约的。

**c)** 假设 $\mathfrak{g}$ 是半单的。证明下列条件等价：

**(i)** $\mathfrak{g}$ 的在 $s$ 下稳定的理想只有 $\{0\}$ 和 $\mathfrak{g}$；

**(ii)** $\mathfrak{g}$ 或者是单的，或者是两个在 $s$ 下互换的单理想之和。

证明当 $(\mathfrak{g}, s)$ 不可约时这些条件成立（注意，$\mathfrak{g}$ 是满足 (ii) 且在 s 下稳定的理想的直和）。

**d)** 从现在起假设 $\mathfrak{g}$ 是紧半单的。证明对合李代数 $(\mathfrak{g}, s)$ 不可约，当且仅当 s 不等于恒等映射，且 $(\mathfrak{g}, s)$ 满足 c) 中的等价条件（令 p 为 $\mathfrak{g}^{+}$-模 $\mathfrak{g}^{-}$ 的一个子模，q 为其关于 Killing 型的正交补；注意到 $[p, q] = 0$，并由此推出 $p + [p, p]$ 是 $\mathfrak{g}$ 的理想）。

**e)** 证明 $\mathfrak{g}$ 是一族在 s 下稳定的理想 $(\mathfrak{g}_{i})_{0\leq i\leq n}$ 的直和，其中 $\mathfrak{g}_{0}$ 由 s 固定，且对合代数 $(\mathfrak{g}_{i},s|\mathfrak{g}_{i})$ 在 $1\leq i\leq n$ 时不可约。

## 解答

a) \(s\) 保持括号，所以两特征子空间的括号落于相应特征值之积的子空间。这给前三条断言。Killing 型在 \(s\) 下不变，故对 \(x\in\mathfrak g^+,y\in\mathfrak g^-\) 有 \(B(x,y)=B(sx,sy)=-B(x,y)\)。

b) 每个包含 \(\mathfrak g^+\) 的子代数可唯一写为 \(\mathfrak g^+\oplus U\)，其中 \(U\subset\mathfrak g^-\)。它闭于括号恰当 \(U\) 为 \(\mathfrak g^+\)-子模，因为 \([U,U]\subset\mathfrak g^+\) 已自动满足。所以极大真子代数和非零单模的条件等价。若 \(\mathfrak g^- =0\)，两条件均不成立。

c) \(s\) 置换半单代数的单理想，轨道长为 \(1\) 或 \(2\)，稳定理想恰为轨道和，所以 (i) 与 (ii) 等价。若对合代数不可约，每个轨道和的负特征部分都是 \(\mathfrak g^+\)-子模，因此仅一个轨道可以有非零负部分。其余轨道和会是 \(\mathfrak g^+\) 中的非零理想，也被不可约性排除。故只一个轨道。

d) 必要性由 b)、c) 已得。反之，若 \(s\ne1\) 且满足 c)，\(\mathfrak g^+\) 中不可能有非零理想，因为该理想被 \(s\) 逐点固定，稳定却非全体。若 \(p\) 是 \(\mathfrak g^-\) 的子模，取它关于正定 \(-B\) 的正交补 \(q\)，仍是子模。对 \(x\in p,y\in q,z\in\mathfrak g^+\)，用不变性有 \(B([x,y],z)=B(x,[y,z])=0\)，而 \([x,y]\in\mathfrak g^+\)，故 \([p,q]=0\)。于是 \(p+[p,p]\) 是理想：\(\mathfrak g^+\) 的稳定性是 Jacobi 与子模性，\(p\) 与它的括号仍在其中，而 \(q\) 与两部分均交换（再用 Jacobi）。若 \(p\) 非零且真，则此理想也非零且真，且 \(s\)-稳定，矛盾。所以负部分单，得到不可约性。

e) 将单理想按 \(s\)-轨道分组。把 \(s\) 逐点固定的各组之和记为 \(\mathfrak g_0\)，其余每组满足 c) 且 \(s\ne1\)，由 d) 在每组上不可约。

---
