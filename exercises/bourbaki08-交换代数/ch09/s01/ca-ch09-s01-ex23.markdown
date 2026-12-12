## 题面

**第 23 题**

在习题 1 至 27 中，p 表示一个固定的素数。若 A 是一个环，则维特向量环 W(A) 指的是依附于素数 p 的那个维特向量环。

设 A 是一个环，I 是负整数的集合。设 m 是一个 $\geqslant 1$ 的整数，$[a_{0}, \ldots, a_{m-1}]$ 是 $\mathbf{W}_{m}(\mathbf{A})$ 的一个元素。使之对应元素 $(b_{i})_{i\in\mathbf{I}}$（$A^{I}$ 中由下式定义的元素）

$$
\left\{ \begin{array}{l l} b _ {i} = a _ {i + m - 1} & \text { for } \quad 1 - m \leqslant i \leqslant 0 \\ b _ {i} = 0 & \text { for } \quad i \leqslant - m. \end{array} \right.
$$

这样我们就把 $\mathbf{W}_{m}(\mathbf{A})$ 与 $\mathbf{A}^{\mathbf{I}}$ 的一个子集等同起来。

**a)** 对每个整数 $n \geqslant 0$，由位移诱导的映射 $\mathbf{V}_n: \mathbf{W}_n(\mathbf{A}) \to \mathbf{W}_{n+1}(\mathbf{A})$ 是群同态。群 $\mathbf{W}_n(\mathbf{A})$ 与 $\mathbf{A}^{\mathbf{I}}$ 的子集的这些等同与映射 $\mathbf{V}_n$ 相容，并使我们可以把群 $\lim \mathbf{W}_n(\mathbf{A})$（即诸群 $\mathbf{W}_n(\mathbf{A})$ 沿 $\mathbf{V}_n$ 的归纳极限）与子集 $\mathrm{CW}^u(\mathbf{A})$（$\mathbf{A}^{\mathbf{I}}$ 中由除有限多个分量外分量皆为零的元素所构成的子集）等同起来，这些元素将称为幺单维特余向量。通过结构的转移，在该子集上得到一个群结构。

**b)** 对 $\boldsymbol{a} = (a_i)_{i\in I}$ 与 $\boldsymbol{b} = (b_i)_{i\in I}$（都属于 CW $^u$ (A)），有

$$
\boldsymbol {a} + \boldsymbol {b} = (c _ {i}) _ {i \in I} \quad \text { where } \quad c _ {- n} = S _ {m} (a _ {- m - n}, \dots , a _ {- n - 1}, a _ {- n}; b _ {- m - n}, \dots , b _ {- n - 1}, b _ {- n})
$$

其中 m 是任一充分大的整数。

**c)** 对每个环同态 $\varphi : \mathrm{A} \to \mathrm{B}$，映射 $\mathrm{CW}^u(\varphi) : \mathrm{CW}^u(\mathrm{A}) \to \mathrm{CW}^u(\mathrm{B})$（由 $\mathrm{CW}^u(\varphi)(a_i)_{i\in I} = (\varphi(a_i))_{i\in I}$ 定义）是群同态。

## 解答

索引集按给定公式取 $I=\{0,-1,-2,\ldots\}$。

**a)** $V$ 是加法的：对无 $p$-挠的泛环由移位的鬼分量公式得出，再特化。截断的 $V_n$ 恰添一个初始零坐标；按题给反向索引即在左端添一个此前已视为零的坐标。因此各嵌入相容，且每一个有限支撑的序列都落在某一层。群结构便从这些嵌入的归纳极限输到 $CW^u(A)$。

**b)** 选足够长的一层以同时容纳 $a,b$ 的支撑及所求坐标 $-n$，并令从该层首坐标到 $-n$ 的距离为 $m$。在此层求和，那个坐标正由通用的 Witt 加法多项式 $S_m$ 给出。再往左补零由 a) 不会改变结果，故所有充分大的 $m$ 都给同一个值。

**c)** 通用整数多项式的求值与 $\varphi$ 交换，所以每层的 $W_n(\varphi)$ 保加法且与 $V$ 相容。取极限所得的群同态恰是逐坐标作用。

---
