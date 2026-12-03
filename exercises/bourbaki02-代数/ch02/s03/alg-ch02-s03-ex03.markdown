## 题面

(a) 设 $(\mathbf{E}_{\lambda})_{\lambda \in L}$ 是右 A-模的一个族，且 F 是左 A-模。证明：若 F 是有限生成的，则典范映射

$$
\left(\prod_ {\lambda \in L} E _ {\lambda}\right) \otimes_ {A} F \rightarrow \prod_ {\lambda \in L} (E _ {\lambda} \otimes_ {A} F)
$$

是满射。

(b) 给出一个交换环 A 和 A 的一个理想 m 的例子，使得典范映射 $\mathbf{A}^{\mathbf{N}}\otimes_{\mathbf{A}}(\mathbf{A}/\mathfrak{m})\to(\mathbf{A}/\mathfrak{m})^{\mathbf{N}}$ 不是单射（参见 §1，习题 2 (b)）。

(c) 给出一个交换环 A 的例子，使得典范映射 $A^{N} \otimes_{A} A^{N} \to A^{N \times N}$ 不是满射（注意，对于给定的 n，

$\mathbf{N}$ 在形如 $m \mapsto \sum_{i=1}^{n} u_i(m)v_i(n)$ 的映射下的像（其中 $u_i$ 和 $v_i$ 属于 $\mathbf{A}^{\mathbf{N}}$ ）生成 $\mathbf{A}$ 的一个有限生成理想。

(d) 由 (b) 和 (c) 推出一个例子，其中典范同态 (22)（第 7 号）既非单射也非满射。

## 解答

**(a)** 设 $f_1,\ldots,f_r$ 生成 $F$。每个输出族 $(z_\lambda)_\lambda$ 的各分量都可写为 $z_\lambda=\sum_{j=1}^r x_{\lambda j}\otimes f_j$，因为展开每个第二因子后可用平衡关系把系数移到第一因子。于是 $\sum_j(x_{\lambda j})_\lambda\otimes f_j$ 是其原像。

**(b)** 取 $A=k[X_1,X_2,\ldots]$，$\mathfrak m=(X_1,X_2,\ldots)$，其中 $k$ 为域。源识别为 $A^{\mathbb N}/A^{\mathbb N}\mathfrak m$。族 $(X_n)_n$ 在目标的每个坐标都为零，却不属于 $A^{\mathbb N}\mathfrak m$。如果属于，则所有 $X_n$ 都落在由有限个 $\mathfrak m$ 中的多项式生成的理想内。将这些多项式涉及的变量全置为零，所有生成元消失，而一个未涉及的 $X_n$ 不消失，矛盾。

**(c)** 取 $A$ 为任一域。有限和 $\sum_{j=1}^r u_j\otimes v_j$ 的像，每个有限方形子矩阵的秩至多为 $r$，因为每项是两个列、行向量的外积。无限单位矩阵的有限子矩阵有任意大秩，故不在像中。这个论证也适用于任何整环，可将有限子矩阵的系数映入分式域后比较秩。

**(d)** 取 (b) 中的整环 $A$，令所有 $E_\lambda=A$、$L=\mathbb N$，并取 $F=(A/\mathfrak m)\oplus A^{\mathbb N}$。题中的典范同态按这个两项直和分解为 (b) 的映射和 (c) 在该整环上的映射。第一分量有非零核，第二分量漏掉无限单位矩阵，故总映射既不单也不满。

---
