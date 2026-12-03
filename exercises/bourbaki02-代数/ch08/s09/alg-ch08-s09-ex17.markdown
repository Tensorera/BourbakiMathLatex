## 题面

设 $\mathbf{K}$ 是一个交换域，$\mathbf{L}$ 是一个集。

a) 证明存在一个 K-代数 A，它有一个由单位元、一个族 $(c_{\lambda})_{\lambda \in \mathrm{L}}$ 和一个族 $(r_{\lambda \mu})_{(\lambda ,\mu)\in \mathrm{L}\times \mathrm{L}}$ 组成的基，其乘法表为

$$
\begin{array}{r} c _ {\lambda} ^ {2} = c _ {\lambda}, \qquad c _ {\lambda} c _ {\mu} = r _ {\lambda \mu} \quad \mathrm{if} \lambda \neq \mu \\ c _ {\lambda} r _ {\mu \nu} = \delta_ {\lambda \mu} r _ {\mu \nu}, \qquad r _ {\lambda \mu} c _ {\nu} = \delta_ {\mu \nu} r _ {\lambda \mu} \\ r _ {\lambda \mu} r _ {\nu \rho} = 0, \end{array}
$$

其中 $\delta_{\mu\nu}$ 是克罗内克 δ 函数。证明 $\Re(\mathrm{A})$ 是由诸 $r_{\lambda\mu}$ 生成的 A 的子代数；我们有 $\Re(\mathrm{A})^{2}=0$。

b) 假设 $\operatorname{Card}(\mathrm{L}) \geqslant 2$。证明 A 的中心 Z 是由 1、诸 $r_{\lambda\lambda}$（$\lambda \in L$）以及（若 L 有限）元素 $\sum_{\lambda} c_{\lambda} - \sum_{\mu \neq \nu} r_{\mu\nu}$ 生成的 K-向量空间。由此推出，对 $\lambda \in L$，Z 中不存在与 $c_{\lambda} \pmod{\Re(A)}$ 同余的幂等元。

## 解答

**a)** 取以题示符号为基的 $K$-空间，通过给定公式双线性延拓乘法，并令 $1$ 为单位。检验结合律只需在基元上做。若三个非单位因子中至少有两个 $r$，两种结合都给出零。有一个 $r$ 时，前后的 $c_\lambda$ 只按该 $r$ 的行、列指标作 Kronecker 选择；相邻的两个不同指标的 $c$ 乘为一个 $r$，从而两种结合也都为零。三个因子都是 $c_i,c_j,c_k$ 时，若指标全同则两边为 $c_i$，若 $i=j\ne k$ 则两边为 $r_{ik}$，若 $i\ne j=k$ 则两边为 $r_{ij}$，其余情形均为零。故有结合代数。

令 $R$ 为所有 $r_{\lambda\mu}$ 的线性包。它是平方零双边理想，故在根内。商中各 $c_\lambda$ 是相互正交的幂等元，商可表示为集 $L\sqcup\{*\}$ 上的常值函数加有限支撑于 $L$ 的函数，其中 $c_\lambda$ 对应单点特征函数。各点评价是到 $K$ 的满同态且共同核为零，因此商无根，故 $\Re(A)=R$。

**b)** 写任意元素为 $s1+\sum t_\lambda c_\lambda+\sum u_{\lambda\mu}r_{\lambda\mu}$，各和有限。与 $r_{\lambda\mu}$ 交换要求 $t_\lambda=t_\mu$，故所有 $t_\lambda$ 有同一值 $t$，若 $L$ 无限则 $t=0$。再与 $c_\lambda$ 交换，比较非对角系数，得到 $u_{\lambda\mu}=-t$ 对 $\lambda\ne\mu$ 成立。对角 $r_{\lambda\lambda}$ 自身居中。因此中心正如所述。当 $|L|\ge2$ 时，中心任一元素模根后在各 $c_\lambda$ 基元上的系数都相等，故甚至没有任何中心元与单个 $c_\lambda$ 同余，更无所述幂等元。

---
