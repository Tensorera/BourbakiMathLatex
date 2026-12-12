## 题面

**第 6 题**

**(a)** 设 M 是《代数》第 VII 章 §3 习题 22 (h) 中定义的 Z-模；设 T 是 M 的扭子模。证明：对每个素数 p，$\mathrm{T}_{(p)}$ 作为 $\mathrm{M}_{(p)}$ 的子模是 $\mathrm{M}_{(p)}$ 的直因子，尽管 T 不是 M 的直因子。

**(b)** 设 $\mathbf{M}$ 是《代数》第 VII 章 § 3 习题 5 中定义的 $\mathbf{Z}$ -模；证明：对每个素数 $p$ ，$\mathrm{M}_{(p)}$ 是自由 $\mathbf{Z}_{(p)}$ -模，尽管 $\mathbf{M}$ 不是自由 $\mathbf{Z}$ -模。

## 解答

**(a)** 写 $p_n$ 为互异素数，$E=\bigoplus_n\mathbb Z/p_n^2\mathbb Z$，$e_n$ 为相应坐标生成元。所引用的 $M\subset E\times\mathbb Q$ 由 $x_n=(e_n,1/p_n)$ 生成。向 $\mathbb Q$ 投影的核就是挠子模 $T$。若 $\sum a_n/p_n=0$，清去分母后模每个 $p_n$ 得 $p_n\mid a_n$，故 $T$ 恰由 $(p_ne_n,0)$ 生成。$M/T$ 是 $\mathbb Q$ 中由 $1/p_n$ 生成的群。在素数 $p=p_n$ 处局部化后，它由 $1/p$ 自由生成一个 $\mathbb Z_{(p)}$-模；若 $p$ 未在列中，则由 $1$ 生成。因为商局部化后为自由模，局部短正合列分裂。

若全局有截面 $s:M/T\to M$，则 $s(1)=p_n s(1/p_n)$ 对所有 $n$ 成立，而 $s(1/p_n)-x_n\in T$。故 $s(1)$ 在第 $n$ 个 $\mathbb Z/p_n^2\mathbb Z$ 坐标中为非零的 $p_ne_n$。这和 $s(1)$ 的 $E$ 坐标有限支撑矛盾。

**(b)** 在当前版《代数》第 VII 章 §3 中，这个 $\mathbb Z$-模由有理平面内的 $x_0=(1,0),x_1=(0,1)$ 及 $x_{n+1}=(x_0+x_n)/p_n$（$p_n$ 为严格递增的素数）生成。令 $L_n=\mathbb Z x_0+\mathbb Z x_n$。这两向量独立，且 $L_n\subsetneq L_{n+1}$，因为在后者基下 $x_n=p_n x_{n+1}-x_0$，指数是 $p_n$。于是 $M=\bigcup_n L_n$ 不有限生成，且其秩为 $2$，所以不自由。在任一素数 $p$ 处，除至多一项外，所有 $p_n$ 都是 $\mathbb Z_{(p)}$ 的单位，故上述升链局部化后最终恒定，所得是某个 $(L_n)_{(p)}$，为秩二自由模。

---
