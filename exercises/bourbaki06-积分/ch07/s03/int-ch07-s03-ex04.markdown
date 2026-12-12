## 题面

设 $\mathbf{K}$ 是一个非离散交换局部紧域。设 $\mathbf{A}$ 是 $\mathbf{K}$ 上的有限秩代数。

**a)** 令 $\mathrm{T}(n, \mathbf{A})$ 为由矩阵 $(x_{ij}) \in \mathbf{M}_n(\mathbf{A})$ 构成的代数，其中 $x_{ij} = 0$ 当 $i > j$ 时。证明若 $M = (m_{ij}) \in \mathrm{T}(n, \mathbf{A})$，则

$$
\mathrm{N} _ {\mathrm{T} (n, \mathrm{A}) / \mathrm{K}} (M) = \prod_ {i = 1} ^ {n} \mathrm{N} _ {\mathrm{A} / \mathrm{K}} (m _ {i i} ^ {i - n + 1}).
$$

（使用引理 6。）

**b)** 令 $\mathrm{T}(n,\mathrm{A})^*$ 为 $\mathrm{T}(n,\mathrm{A})$ 的可逆元素群。设 $M = (m_{ij}) \in \mathrm{T}(n,\mathrm{A})$。证明 $M \in \mathrm{T}(n,\mathrm{A})^*$ 当且仅当 $m_{ii}$ 在 $\mathbf{A}$ 中可逆（对所有 $i$）。

**c)** 证明 $\mathbf{T}(n,\mathbf{A})^{*}$ 上的左 Haar 测度由下式给出：

$$
\left(\prod_ {i = 1} ^ {n} \operatorname{mod} \mathrm{N} _ {\mathrm{A} / \mathrm{K}} (m _ {i i}) ^ {i - n - 1}\right) \cdot \bigotimes_ {i \leqslant j} d \alpha (m _ {i j}),
$$

其中 $\alpha$ 表示 A 的加法群上的 Haar 测度。

**d)** 证明若 $\mathbf{N}_{\mathbf{A} / \mathbf{K}} = \mathbf{N}_{\mathbf{A}^0 /\mathbf{K}}$，则

$$
\Delta_ {\mathrm{T} (n, \mathrm{A}) ^ {*}} \left(\left(m _ {i j}\right)\right) = \prod_ {i = 1} ^ {n} \operatorname{mod} \mathrm{N} _ {\mathrm{A} / \mathrm{K}} \left(m _ {i i}\right) ^ {2 i - n - 1}.
$$

## 解答

记 $L_a,R_a$ 为 $A$ 上的左、右乘线性映射。本题的 $\mathrm N_{A/K}(a)$ 是 $\det_K L_a$，而 $\mathrm N_{A^0/K}(a)=\det_K R_a$。

**(a)** 将上三角矩阵空间按列写为 $\bigoplus_{j=1}^n A^j$。左乘 $M$ 保持各列，在第 $j$ 列是块上三角线性映射，对角块为 $L_{m_{ii}}$（$1\le i\le j$）。用块三角行列式，$\mathrm N_{A/K}(m_{ii})$ 在各列总出现 $n-i+1$ 次，故
\[
\mathrm N_{T(n,A)/K}(M)=\prod_{i=1}^{n}\mathrm N_{A/K}(m_{ii})^{n-i+1}.
\]
原题的 $i-n+1$ 有符号错误，例如 $n=2$、$A=K$ 的对角矩阵即给反例。

**(b)** 若 $M$ 在上三角代数中可逆，比较两侧乘积的对角条目，知各 $m_{ii}$ 可逆。反过来，若对角阵 $D=\operatorname{diag}(m_{ii})$ 可逆，则 $M=D(I+Q)$，其中 $Q=D^{-1}(M-D)$ 严格上三角，且 $Q^n=0$。有限几何和 $\sum_{k=0}^{n-1}(-Q)^k$ 给出 $(I+Q)^{-1}$，故 $M$ 可逆。

**(c)** 加法群的乘积 Haar 测度记为 $\alpha_T$。左乘 $M$ 的集合尺度因子是 $J_L(M)=\operatorname{mod}_K \mathrm N_{T(n,A)/K}(M)$，由 (a) 已算出。$J_L$ 在单位群上是正连续的乘法函数，所以 $J_L(M)^{-1}\,d\alpha_T(M)$ 左平移不变，给出左 Haar 测度。其各因子的指数是 $-(n-i+1)=i-n-1$，恰为题式。

**(d)** 按行计算右乘 $M$，对角块 $R_{m_{ii}}$ 在前 $i$ 行各出现一次，故 $J_R(M)=\prod_i\operatorname{mod}_K\mathrm N_{A^0/K}(m_{ii})^i$。右平移对 $J_L^{-1}\alpha_T$ 的集合尺度因子为 $J_R(M)/J_L(M)$。在两种范数相同时，指数相减给 $i-(n-i+1)=2i-n-1$，即所求模函数。

---
