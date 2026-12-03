## 题面

设 $n \geqslant 1$ 为整数。

**a)** 对每个整数 $r > n^{2}$ 与每个族 $(a_{1}, \ldots, a_{r})$ （$\mathcal{L}(\mathbf{C}^{n})$ 的元素），我们有

$$
\sum_ {\sigma \in \mathfrak {S} _ {r}} \varepsilon (\sigma) a _ {\sigma (1)} \dots a _ {\sigma (r)} = 0.\tag{4}
$$

**b)** 我们用 $r(n)$ 表示最小的整数 $r \geqslant 1$ ，使公式 (4) 对每个族 $(a_i)_{1 \leqslant i \leqslant r}$ 成立。我们有 $r(n) \geqslant r(n-1) + 2$ 。（考虑一族 $(a_1, \ldots, a_{r(n-1)-1})$ （属于 $\mathcal{L}(\mathbf{C}^{n-1})$ ），使得记作 b 的上述表达式非零；把 $\mathcal{L}(\mathbf{C}^n)$ 的元素解释为矩阵，选取 i 与 j 使 $b_{i,j}$ 非零；把诸 $a_i$ 与 b 视为 $\mathcal{L}(\mathbf{C}^n)$ 的元素（通过添加一行一列零），然后定义矩阵 $a_{r(n-1)}$ 与 $a_{r(n-1)+1}$ ，使得 $(a_1, \ldots, a_{r(n-1)+1})$ 的表达式 (4) 非零。）

## 解答

令 $S_r$ 为题中对 $r$ 个矩阵的交错乘积和。

**(a)** $S_r$ 是从 $M_n(\mathbb C)^r$ 到 $M_n(\mathbb C)$ 的交错多重线性映射。若 $r>n^2=\dim M_n(\mathbb C)$，任何 $r$ 个输入线性相关，故其值为零。

**(b)** 取 $n\ge2$，令 $m=r(n-1)-1$，取 $a_1,\ldots,a_m$ 使 $b=S_m(a_1,\ldots,a_m)\ne0$。将它们放入 $M_n$ 的左上块，并选 $b_{ij}\ne0$。增加两个输入 $X=E_{ni}$、$Y=E_{jn}$。在 $S_{m+2}(a_1,\ldots,a_m,X,Y)$ 的 $(n,n)$ 项中，若乘积项非零，开头必须是 $X$（只有它的第 $n$ 行非零），结尾必须是 $Y$（只有它的第 $n$ 列非零）。所以这一项等于固定符号乘 $(XbY)_{nn}=\ b_{ij}\ne0$。于是次数 $m+2=r(n-1)+1$ 的恒等式不成立。若某次数的交错和恒零，把更高一次交错和按首因子展开便知它在下一次也恒零。因此 $r(n)\ge r(n-1)+2$。初值 $r(1)=2$，因为复数交换。

---
