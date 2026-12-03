## 题面

设 A 与 B 为星代数。从 A 到 B 的线性映射 u 称为正的，如果 $u(\mathrm{A}_{+}) \subset \mathrm{B}_{+}$ ；称为完全正的，如果对每个整数 $k \in N$ ，映射 $u_{k} = 1_{C^{k}} \otimes u: C^{k} \otimes A \to C^{k} \otimes B$ 是正的。

**a)** 设 A 为含幺星代数，E 与 F 为复希尔伯特空间，v 为从 E 到 F 的线性映射，$\varphi$ 为从 A 到 $\mathcal{L}(\mathrm{F})$ 的对合代数的保幺态射，使得 $\|\varphi\|^{2} = \|\varphi(1)\|$ 。映射 $u: A \to \mathcal{L}(E)$ （由 $u(a) = v^{*} \circ \varphi(a) \circ v$ 定义）是完全正的。

本习题的目标是证明这一断言的逆命题（“斯廷斯普龙定理”）。设 A 为含幺星代数，E 为复希尔伯特空间，$u \colon \mathrm{A} \to \mathcal{L}(\mathrm{E})$ 为完全正线性映射。

**b)** 设 $F = A \otimes E$ 。F 上存在一个正的半双线性型 q，使得

$$
q (a \otimes x, b \otimes y) = \langle x | \varphi (a ^ {*} b) y \rangle
$$

对所有 $(a,b)\in \mathrm{A}^2$ 与 $(x,y)\in \mathrm{E}^2$ 成立。

设 $\widehat{\mathbf{F}}$ 是 $\mathbf{F}$ 关于半双线性型 $q$ 的分离完备希尔伯特空间。

**c)** 设 $b \in A$ 。F 上使 $a \otimes x \mapsto ba \otimes x$ （对所有 $a \in A$ 与 $x \in E$ ）成立的自同态，通过过渡到商诱导出 $\varphi(b)$ （$\widehat{F}$ 的一个自同态），满足 $\|\varphi(b)\|\leqslant\|b\|$ ；映射 $\varphi\colon A\to\mathcal{L}(F)$ 是对合代数的保幺态射。

**d)** 设 $v$ 为从 E 到 $\widehat{\mathrm{F}}$ 的线性映射，使得 $v(x)$ 是 $1 \otimes x$ 所在的类（对所有 $x \in \mathrm{E}$ ）。我们有 $\|v\|^2 = \| \varphi(1)\|$ ，且 $u(a) = v^* \circ \varphi(a) \circ v$ 对所有 $a \in \mathrm{A}$ 成立。

## 解答

完全正性中的矩阵放大应为 $M_k(\mathbb C)\otimes A=M_k(A)$，并且 (a) 中 $v$ 要有界，才能按题式使用处处定义的有界伴随。

**(a)** 若 $[a_{ij}]\ge0$ 于 $M_k(A)$，由 $*$-态射保持正性，矩阵 $[\varphi(a_{ij})]$ 是 $F^k$ 上的正算子。于是
$$
[u(a_{ij})]=(I_k\otimes v)^*[\varphi(a_{ij})](I_k\otimes v)\ge0.
$$
这对每个 $k$ 成立，故 $u$ 完全正。保幺 $*$-态射自动压缩；题列的范数等式不是此论证所需的额外假设。

**(b)** 此处定义式右边应使用已给的 $u$，而 $\varphi$ 稍后才构造。令
$$
q\!\left(\sum_i a_i\otimes x_i,\sum_j b_j\otimes y_j\right)
=\sum_{i,j}\langle x_i,u(a_i^*b_j)y_j\rangle .
$$
各项与张量平衡相容，故半双线性良定义。矩阵 $[a_i^*a_j]$ 是 Gram 型的正元素。由完全正性，$[u(a_i^*a_j)]$ 在 $E^k$ 上是正的，因而 $q(\xi,\xi)\ge0$。

**(c)** 对 $b\in A$，由 $b^*b\le\|b\|^2 1$，有
$$
[a_i^*b^*b a_j]\le\|b\|^2[a_i^*a_j]
$$
于 $M_k(A)$，可把差写成 $[c_i^*c_j]$，其中 $c_i=(\|b\|^2-b^*b)^{1/2}a_i$。由完全正性得到 $\|b\xi\|_q\le\|b\|\|\xi\|_q$，故左乘保持零范数子空间并延拓到完备空间。乘法与单位关系来自左乘本身，而 $q(b\xi,\eta)=q(\xi,b^*\eta)$ 给出对合关系。因此 $\varphi$ 是所需保幺 $*$-表示。

**(d)** $v(x)=[1\otimes x]$ 满足 $\|v x\|^2=\langle x,u(1)x\rangle$，所以 $\|v\|^2=\|u(1)\|$。使用 (b) 对两个这种向量配对，就得到 $v^*\varphi(a)v=u(a)$。题面的 $\|\varphi(1)\|$ 一般不能取代 $\|u(1)\|$，例如 $A=E=\mathbb C$ 且 $u(a)=2a$ 即有 $\|v\|^2=2$ 而 $\|\varphi(1)\|=1$。

---
