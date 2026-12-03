## 题面

设 A 是一个局部诺特环，m 为其极大理想，k = A/m。证明分次 k-代数同态 $\theta : \symbf{\Lambda}_{k}(\mathfrak{m}/\mathfrak{m}^{2}) \to \operatorname{Tor}^{\mathbf{A}}(k, k)$ 是单射的：若 $\theta_{2}$ 是双射的，则环 A 是正则的（习题 12）。

（若 x 是 m 的一个极小生成元系，证明复形 K(x, A) 满足第 182 页习题 14 的条件；利用习题 4 和 15。）

## 解答

取 $x_1,\ldots,x_n$ 为 $\mathfrak m$ 的极小生成系，$K=K(x,A)$。增广 $K_0=A\to k$ 模 $\mathfrak m$ 后为同构。$K$ 的微分取值于 $\mathfrak m K$，其线性部分
$$
K_i/\mathfrak m K_i\ \longrightarrow\
\mathfrak m K_{i-1}/\mathfrak m^2 K_{i-1}
$$
是单射：在外基词 $e_I$ 上，它是 $\sum_{j\in I}\pm(x_j\bmod\mathfrak m^2)\otimes e_{I\setminus\{j\}}$，而一对指标 $(j,I\setminus\{j\})$ 唯一标记原词 $I$。非零基词的像因此线性无关。

令 $P$ 为 $k$ 的极小自由分解，取延拓增广的链映射 $u:K\to P$。由归纳，$u_i\bmod\mathfrak m$ 单射。确实，零次已经成立。若 $u_i(z)\in\mathfrak m P_i$，因 $P$ 极小，有 $u_{i-1}(dz)\in\mathfrak m^2P_{i-1}$。由归纳假设与两边自由，$u_{i-1}$ 在 $\mathfrak m K_{i-1}/\mathfrak m^2K_{i-1}$ 上也单射，故 $dz\in\mathfrak m^2K_{i-1}$。由上面的线性部分得 $z\in\mathfrak m K_i$。

模 $\mathfrak m$ 后两复形的微分都为零。所得同调映射正是 $\theta$：可像习题 15 那样先把 $K$ 嵌入自由微分分次代数分解，以保留乘积，再比较到 $P$。不同的增广提升链同伦，因而给出相同同调映射。因此 $\theta$ 单射。若 $\theta_2$ 又满射，$\mathfrak m/\mathfrak m^2$ 为 $k$-自由，习题 15 使 $\mathfrak m$ 由完全切割序列生成，故由习题 12 得 $A$ 正则。

---
