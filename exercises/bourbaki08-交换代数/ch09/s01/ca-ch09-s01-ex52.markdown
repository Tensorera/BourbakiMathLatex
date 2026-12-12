## 题面

**第 52 题**

设 $(\mathbf{A}_i)_{i\in I}$ 是一族环，$\mathbf{A} = \prod_i\mathbf{A}_i$，且 $p_i:\mathbf{A}\to \mathbf{A}_i$（对每个 $i\in \mathbf{I}$）是典范投影。\\

**a)** 映射 $\alpha :\mathbf{A}[[T]]\to \prod_i\mathbf{A}_i[[T]]$ 把 $\sum a_n\mathbf{T}^n$ 映为 $(\sum_{n}p_i(a_n)\mathbf{T}^n)_{i\in I}$，它是环同构。由限制，它给出环同构 $\alpha :\Lambda (\mathbf{A})\to \prod_i\Lambda (\mathbf{A}_i)$。此外，对所有 $n\in \mathbf{J}$，有 $\alpha \circ \lambda_n^{\mathbf{A}} = (\prod_i\lambda_n^{\mathbf{A}_i})\circ \alpha$（利用第 59 页习题 46 d) 中的“泛多项式”。）

**b)** 设对每个 $i \in I$，$A_i$ 都带有由 $\lambda_i: A_i \to \Lambda(A_i)$ 给出的准$\lambda$-环结构。把 $\Lambda(A)$ 与 $\prod_{i} \Lambda(A_i)$ 通过 $\alpha$ 等同起来，我们定义 $\lambda = \prod_{i} \lambda_i: A \to \Lambda(A)$。于是 $(A, \lambda)$ 是准$\lambda$-环，称为族 $((A_i, \lambda_i))_{i \in I}$ 的积。$(A, \lambda)$ 是 $\lambda$-环当且仅当 $(A_i, \lambda_i)$ 对每个 $i \in I$ 都是。

## 解答

**a)** 把每个系数族重排为按因子索引的幂级数族给双射。加法及 Cauchy 乘积的每个系数都是逐分量有限运算，所以它是通常幂级数环同构。常数项为 $1$ 的条件也逐分量成立。两端规范的 $\Lambda$ 环运算和 $\lambda_n$ 是有限整多项式逐系数给出的（也可用习题 45 的自然性），因此典范投影都保持它们，这给 $\alpha$ 是 $\Lambda$ 环同构及交换等式。

**b)** 条件 $\lambda_0=1$、$\lambda_1(a)=a$ 及 $\lambda$ 对加法的公式均可在坐标上检验，所以给预 $\lambda$-结构。习题 46(e) 的三组 $\lambda$ 恒等式也逐坐标检验。若各因子成立则积成立；若积成立，每个投影是满的预 $\lambda$-态射，恒等式用逐项提升传到该因子。

---
