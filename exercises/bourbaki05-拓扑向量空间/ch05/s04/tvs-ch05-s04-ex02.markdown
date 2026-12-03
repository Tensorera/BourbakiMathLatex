## 题面

设 $A = (\alpha_{mn})_{(m,n)\in \mathbf{N}\times \mathbf{N}}$ 是一个复数的二重序列，我们也称它为无穷矩阵。对每个点 $x = (x_{n})$（直和空间 $\mathbf{C}^{(\mathbf{N})}$ 中的），和式 $y_{m} = \sum_{n}\alpha_{mn}x_{n}$ 都有定义；令 $A.x$ 表示点 $(y_{m})$，它属于乘积空间 $\mathbf{C}^{\mathbf{N}}$，于是 $x\mapsto A.x$ 是从 $\mathbf{C}^{(\mathbf{N})}$ 到 $\mathbf{C}^{\mathbf{N}}$ 中的一个线性映射，且从 $\mathbf{C}^{(\mathbf{N})}$ 到 $\mathbf{C}^{\mathbf{N}}$ 中的每个线性映射都具有这一形式。用 $E_{n}$ 表示 $\mathbf{C}^{(\mathbf{N})}$ 中由典范基前 $n$ 个向量生成的子空间，用 $P_{n}$ 表示从 $\mathbf{C}^{\mathbf{N}}$ 到 $E_{n}$ 上的典范投影；当赋给 $E_{n}$ 由空间 $\ell_{\mathbf{C}}^{2}(\mathbf{N})$ 的范数诱导的范数时，$\| u\|$ 表示线性映射 $u$（从有限维希尔伯特空间 $E_{n}$ 到其自身的）的范数。

**a)** 为使 $\mathbf{C}^{(\mathbf{N})}$ 在映射 $x\mapsto A.x$ 下的像含于 $\ell_{\mathbf{C}}^2 (\mathbf{N})$，且该映射可延拓为从 $\ell_{\mathbf{C}}^2 (\mathbf{N})$ 到其自身的连续线性映射，必要且充分的是诸范数 $\| P_nAP_n\|$ 有界。这蕴含 $A$ 的行与列都属于 $\ell_{\mathbf{C}}^2 (\mathbf{N})$（习题 1）。

**b)** 用 $A^*$ 表示无穷矩阵 $(\alpha_{mn}')$，其中 $\alpha_{mn}' = \overline{\alpha}_{nm}$。若 $A$ 的列都属于 $\ell_{\mathbf{C}}^2(\mathbf{N})$（换言之，若 $x \mapsto A.x$ 把 $\mathbf{C}^{(\mathbf{N})}$ 映到 $\ell_{\mathbf{C}}^2(\mathbf{N})$ 中），则级数 $\beta_{mn} = \sum_{p} \overline{\alpha}_{pm} \alpha_{pn}$

绝对收敛，此时我们置 $A^{*}A = (\beta_{mn})$。证明：为使 $x \mapsto A.x$ 可延拓为一个连续线性映射 $u$（从 $\ell_{\mathbf{C}}^{2}(\mathbf{N})$ 到其自身的），必要且充分的是诸范数 $\| P_n(A^*A)P_n\|$ 有界（我们有 $\langle P_n(A^*A)P_n.x|x\rangle = \| AP_n .x\|^2$，对所有 $x\in E_n$ 成立）。于是 $x\mapsto A^{*}A.x$ 延拓为一个正埃尔米特映射 $u^{*}u$（从 $\ell_{\mathbf{C}}^{2}(\mathbf{N})$ 到其自身的）。

**c)** 对两个无穷矩阵 $X = (\xi_{mn})$、$Y = (\eta_{mn})$，我们称乘积 $XY$ 有定义，如果级数 $\zeta_{mn} = \sum_{p} \xi_{mp} \eta_{pn}$ 绝对收敛，此时我们置 $XY = (\zeta_{mn})$。我们称幂 $X^k$（$k$ 为整数 $> 1$）有定义，如果 $X^{k-1}$ 与 $X^{k-1}X$ 都有定义，此时我们置 $X^k = X^{k-1}X$；在这一情形，$X^pX^q = X^k$ 对每对整数 $p, q$（满足 $p + q = k$）成立。设 $A$ 是一个列都属于 $\ell_{\mathbf{C}}^2(\mathbf{N})$ 的无穷矩阵，且乘积 $(A^*A)^2$ 有定义，证明：对所有 $x \in E_n$，我们有 $\langle (P_nA^*AP_n)^2.x|x\rangle \leqslant \langle P_n(A^*A)^2P_n.x|x\rangle$，并由此推出 $\| P_nA^*AP_n\|^2 \leqslant \| P_n(A^*A)^2P_n\|$。

**d)** 为使无穷矩阵 A 满足：$\mathbf{C}^{(\mathbf{N})}$ 在 $x\mapsto A.x$ 下的像含于 $\ell_{\mathbf{C}}^2 (\mathbf{N})$，且 $x\mapsto A.x$ 可延拓为从 $\ell_{\mathbf{C}}^2 (\mathbf{N})$ 到其自身的连续线性映射，必要且充分的是下列三个条件都被满足：

**(i)** $A$ 的行与列都属于 $\ell_{\mathbf{C}}^{2}(\mathbf{N})$；

**(ii)** 幂 $(A^{*}A)^{k}$ 对每个整数 $k > 1$ 都有定义；

**(iii)** 我们有

$$
\sup _ {n} \left(\sup _ {m} | ((A ^ {*} A) _ {m m} ^ {n}) ^ {1 / n} |\right) <   + \infty
$$

其中 $(A^{*}A)_{mm}^{n}$ 表示以 $(m,m)$ 为指标的项，它属于矩阵 $(A^{*}A)^{n}$。（注意，若 $C$ 是 $\mathrm{E}_n$ 的一个正自伴自同态关于 $\mathrm{E}_n$ 的典范基的矩阵，则 $\| C\| \leqslant n\sup_{1\leqslant i\leqslant n}|C_{ii}|$（考察 $C$ 的迹并将 $C$ 对角化）。利用在 $c$ ) 中证明的不等式，证明

$$
\left\| P _ {n} A ^ {*} A P _ {n} \right\| \leqslant n ^ {2 - k} \sup _ {1 \leqslant i \leqslant n} \left| ((A ^ {*} A) _ {i i} ^ {2 k}) \right| ^ {2 - k}
$$

对每个整数 $k > 1$ 成立，只要条件 (i)、(ii) 与 (iii) 都被满足。）

## 解答

---
