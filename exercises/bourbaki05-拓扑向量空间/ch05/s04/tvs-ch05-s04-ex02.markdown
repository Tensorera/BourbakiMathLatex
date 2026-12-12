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

**a)** 对有界延拓，压缩自然有同一界。反过来，令压缩界为 $C$。若 $x$ 有限支撑，则对充分大的 $n$，有 $\sum_{m\le n}|(Ax)_m|^2\le C^2\|x\|^2$。取上确界知 $Ax\in\ell^2$，且相同范数界使它唯一延拓。行、列性质由习题 1。

**b)** 每个 $\beta_{mn}$ 绝对收敛由两列 Cauchy–Schwarz 得出。有限压缩是正 Gram 矩阵，其二次型就是 $\|Ax\|^2$。若压缩一致有界，则该式在有限支撑向量上给 $\|Ax\|\le C^{1/2}\|x\|$，反向也直接成立。延拓后比较矩阵元知 Gram 矩阵实现 $u^*u$。

**c)** 题面所说一般无穷矩阵的左递推幂自动满足结合律是不成立的。设有四层指标：单个起点 $s$、一列 $i\ge1$、一列 $j\ge1$、单个终点 $t$。只在相邻层设 $X_{s,i}=1$、$X_{i,j}=\delta_{ij}-\delta_{i+1,j}$、$X_{j,t}=1$，其余零。内层矩阵行和全为零，列和仅第 $1$ 列为 $1$，故 $(X^2)X$ 在 $(s,t)$ 取 $1$、$X(X^2)$ 则取 $0$，所有这些分组的入口级数都绝对收敛。

所要求的 Gram 压缩不等式自身成立。写 $B=A^*A$。若 $B^2$ 存在，则其对角项给 $B$ 各列平方可和，且 $B=B^*$。对有限支撑 $x\in E_n$，
$$
\|(P_nBP_n)x\|^2\le\|Bx\|^2=\langle P_nB^2P_nx,x\rangle.
$$
左边就是题给的压缩平方二次型。取单位向量上确界即得范数界。

**d)** 必要性由有界算子幂、行列的 Cauchy–Schwarz 和 $\|u^*u\|^j$ 的矩阵元界得到。充分性可在加上二等分分组 $B^{2^j}=(B^{2^{j-1}})^2$ 时证明。具体地，$B^{2^j}$ 是正 Gram 矩阵（归纳使用上一段，初始 $B$ 也正），且
$$
\|P_nBP_n\|^{2^k}\le\|P_nB^{2^k}P_n\|
\le n\max_{i\le n}(B^{2^k})_{ii}.
$$
然后取 $2^{-k}$ 次方，得到提示所需的正确指数 $n^{2^{-k}}$ 与 $(B^{2^k})_{ii}^{2^{-k}}$。若 (iii) 的上界为 $C$，令 $k\to\infty$ 即得所有压缩范数不超过 $C$，用 b) 完成充分性。还可直接将上述二等分条件写成可验证的替代判据：从 $B$ 开始逐次取平方，要求每步各入口绝对收敛并对所得对角项有 (iii) 的一致根界。在这一精确表述下不依赖 c) 的错误结合律。

若 **(ii)** 仅采用题面原印的左递推定义，**(i)–(iii)** 不能推出有界性，即使 $B=A^*A$ 是正 Gram 矩阵。下面给出反例，其中 $B^3=B^2B=0$，但一般 $(B^2)^2\ne0$。

令 $H=L^2([0,1];\mathbb C)$。取一个可测函数 $\lambda\ge1$，它几乎处处有限且在每个非空开区间 $J\subset[0,1]$ 上满足 $\int_J\lambda^2=+\infty$。例如枚举 $(0,1)$ 的有理点 $r_j$，取以其为中心的开区间 $J_j$，令这些区间的长度可和，并置
\[
\lambda(t)=1+\sum_j 2^{-j}\mathbf1_{J_j}(t)|t-r_j|^{-1}.
\]
在分母为零或和为无穷的零测集上改取 1。因区间长度可和，几乎每点只在有限多个 $J_j$ 中。任意 $J$ 内有某个 $r_j$，其邻域中的对应项的平方不可积。令 $L$ 是乘以 $\lambda$ 的正自伴算子，定义域为 $\lambda f\in L^2$ 的 $f$。它的逆 $L^{-1}$ 是有界注射，值域为 $\operatorname{Dom}L$，而 $\operatorname{Dom}L$ 不含有非零连续代表的函数。

取有界自伴注射 $\Gamma:H\to H$，使其值域由具有连续代表的函数组成。例如将三角标准正交基 $\psi_j$ 依次乘以 $2^{-j}$，所得级数对每个输入一致收敛。于是
\[
\operatorname{Ran}\Gamma\cap\operatorname{Dom}L=\{0\}.
\]
线性子空间
\[
D=\{(L^{-1}\Gamma w,\Gamma^2 w):w\in H\}\subset H\oplus H
\]
稠密。确实，若 $(u,v)$ 与它正交，则 $\Gamma(L^{-1}u+\Gamma v)=0$，所以 $L^{-1}u=-\Gamma v$。此共同元素属于上述交集，故为零，再由两个算子均单射得到 $u=v=0$。

另加一份 $K=\ell^2$，在 $\mathcal H=H\oplus H\oplus K$ 中选择一个标准正交基
\[
e_i=(L^{-1}\Gamma w_i,\Gamma^2w_i,z_i),\qquad \|\Gamma w_i\|\le1 .
\]
其构造是先对 $D$ 中稠密序列用 Gram–Schmidt，得到 $H\oplus H$ 中的标准正交基。对其中第 $j$ 个基向量，用 $K$ 中彼此正交而专属于该向量的 $N_j-1$ 个基向量扩充为一块。取 $N_j\ge 2$，并把 $K$ 的基全部分配给这些有限块。在每块中作酉换基，使新基向量在原来的 $H\oplus H$ 向量上的系数均为 $1/\sqrt{N_j}$。取 $N_j$ 足够大即可得到所需上界。

在有限基向量的张成空间上定义 $A e_i=L^{1/2}L^{-1}\Gamma w_i\in H$，并用 $H$ 中一个取自 $\operatorname{Dom}L^{1/2}$ 的标准正交基写出它的矩阵。每列平方可和。对任一输出基向量 $g$，相应行来自有界泛函
\[
(u,v,z)\longmapsto \langle L^{1/2}u,g\rangle
=\langle u,L^{1/2}g\rangle,
\]
所以各行也平方可和。

在输入基 $e_i$ 的坐标中，$B=A^*A$ 的第 $i$ 列是向量 $(\Gamma w_i,0,0)$ 的坐标列，因为
\[
\langle A e_i,A e_j\rangle
=\langle \Gamma w_i,L^{-1}\Gamma w_j\rangle.
\]
于是 $B$ 为厄米矩阵且各行、列平方可和。由 Parseval 等式，
\[
(B^2)_{ji}
=\langle\Gamma w_i,\Gamma w_j\rangle
=\langle w_i,\Gamma^2 w_j\rangle .
\]
这意味着 $B^2$ 的第 $i$ 列是 $(0,w_i,0)$ 的坐标列。$B^2$ 同样为厄米矩阵且各行、列平方可和。故 $B^3=B^2B$ 的入口级数绝对收敛，并由两类向量在不同正交直和因子中得到 $B^3=0$。所有更高的左递推幂都为零。又 $0\le B_{ii}=\langle \Gamma w_i,L^{-1}\Gamma w_i\rangle\le1$，且 $(B^2)_{ii}=\|\Gamma w_i\|^2\le1$，故满足 **(iii)**。反过来，$(B^2)^2$ 的入口也绝对收敛，但其第 $i$ 个对角项为 $\|w_i\|^2$，说明二等分幂与左递推幂在这组正 Gram 矩阵上亦可不同。

最后，$\mathcal H\to H$ 上的自然算子 $(u,v,z)\mapsto L^{1/2}u$ 是闭且非有界的，其定义域为 $\operatorname{Dom}L^{1/2}\oplus H\oplus K$。若它在有限基向量的张成空间上有有界延拓，则由该张成空间稠密及算子图闭性，这个延拓必使自然算子在整个 $\mathcal H$ 上有定义且有界。但 $\lambda$ 不本质有界，可在任意高水平集上取单位支撑函数使 $L^{1/2}$ 的范数任意大，矛盾。因此上述矩阵 $A$ 满足原印的三条条件，但没有所求的有界延拓。

---
