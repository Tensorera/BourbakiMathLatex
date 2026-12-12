## 题面

**第 25 题** ¶

第 6 节的约定除非另有说明均有效。

设 K 为任意特征 p 的域。~设 $\mathfrak{sp}(2n, \mathrm{K})$ 为 K 上 2n 个变量的形式辛群的李代数（第 1 节练习 26 (c)）。证明该李代数（它与 $\mathfrak{gl}(2n, \mathrm{K})$ 的一个子代数恒同）具有由下列元素组成的基

$$
\begin{array}{c} H _ {i} = E _ {i i} - E _ {i + n, i + n} \quad (1 \leqslant i \leqslant n), \\ F _ {i j} = E _ {i j} - E _ {j + n, i + n} \quad (1 \leqslant i, j \leqslant n, i \neq j), \\ G _ {i j} ^ {\prime} = E _ {i, j + n} + E _ {j, i + n}, \qquad G _ {i j} ^ {\prime \prime} = E _ {i + n, j} + E _ {j + n, i} \quad (1 \leqslant i <   j \leqslant n), \\ E _ {i, i + n} \quad \text { and } \quad E _ {i + n, i} \quad (1 \leqslant i \leqslant n). \end{array}
$$

**(a)** 证明若 $p \neq 2$ 且 $n \geqslant 1$，则代数 $\mathfrak{sp}(2n, \mathrm{K})$ 单（当 $n = 1$ 时，$\mathfrak{sp}(2, \mathrm{K}) = \mathfrak{sl}(2, \mathrm{K})$）。（与练习 24 同法。）

**(b)** 若 $p = 2$ 且 $n \geqslant 3$，证明 $H_{i}, F_{ij}, G_{ij}'$ 与 $G_{ij}''$ 构成理想 $\mathfrak{a}$，维数为 $n(2n - 1)$；$\mathfrak{a}$ 中形如

$$
\sum_ {i = 1} ^ {n} \lambda_ {i} H _ {i} + \sum_ {i \neq j} \alpha_ {i j} F _ {i j} + \sum_ {i <   j} \beta_ {i j} G _ {i j} ^ {\prime} + \sum_ {i <   j} \gamma_ {i j} G _ {i j} ^ {\prime \prime}
$$

且满足 $\sum_{i=1}^{n} \lambda_i = 0$ 的元素构成理想 $b \subset a$，维数为 $n(2n - 1) - 1$，而 $\sum_{i=1}^{n} H_i$ 的倍数构成一个理想 $c$，即 $\mathfrak{sp}(2n, K)$ 的中心；$b, c$ 是 $\mathfrak{a},\mathfrak{b} = \mathcal{D}(\mathfrak{sp}(2n,\mathbf{K}))$ 仅有的理想，且 $\mathfrak{b} / \mathfrak{c}$ 单。（同法。）$\mathfrak{sp}(4,\mathbf{K})$ 在 $\mathbf{K}$ 的特征为 2 时的理想是什么？

## 解答

由 §1 第 26 题（c），辛李代数的元素恰是
$$
\begin{pmatrix}A&B\\ C&-A^t\end{pmatrix},
\qquad B=B^t,\quad C=C^t.
$$
分别为任意 $A$ 的对角、非对角项及两个对称块选基，即得题列基。

**(a)** 特征非二。对由 $H_i$ 张成的对角子代数作伴随分解，非零权为 $\pm2\varepsilon_i,\ \varepsilon_i-\varepsilon_j,\ \pm(\varepsilon_i+\varepsilon_j)$，各权对应题列的一个基向量。它们作为联合权彼此不同，在奇特征也成立：支集为一或二，且同支集的可能符号可区分。对各 $\operatorname{ad}H_i$ 的本征值作插值投影，可从非零理想中取出一个非零根向量，或某个非零对角向量。若只取得非零对角向量，与某个 $\pm2\varepsilon_i$ 的根向量括即可得到根向量。

直接用矩阵单位乘法，长根向量与相反长根向量的括号是 $\pm H_i$，$F_{ij},F_{ji}$ 的括号是 $H_i-H_j$，而 $G'_{ij},G''_{ij}$ 的括号是 $H_i+H_j$。从任一短根向量可先取这种对角元素，再与相应 $i$ 的长根向量括，系数 $\pm2\ne0$，得到长根向量。于是理想包含某个 $H_i$；再与 $F_{ij},F_{ji}$ 括得二者，并由其括号得到 $H_j$。故理想包含所有 $H_j$，与各非零权括即包含全部基向量。$n=1$ 时只需长根这一步，且上述分块形式即 $\mathfrak{sl}_2$。

**(b)** 以下为特征二。令 $V_i=\langle e_i,e_{i+n}\rangle$ 作正交的二维辛平面分解，$S_i=\mathfrak{sl}(V_i)$ 是对角块上的辛李代数。其中心是 $KH_i$，其导出代数也是 $KH_i$。令 $W_{ij}$（$i<j$）为非对角互伴随的两块，识别为全部 $2$ 阶矩阵 $X:V_j\to V_i$，反向块是辛伴随 $X^*:V_i\to V_j$。令 $T=\bigoplus_i KH_i$ 和 $T_0=\{\sum\lambda_iH_i:\sum\lambda_i=0\}$。则原题的空间是
$$
\mathfrak a=T\oplus\bigoplus_{i<j}W_{ij},\qquad
\mathfrak b=T_0\oplus\bigoplus_{i<j}W_{ij},\qquad
\mathfrak c=K\sum_i H_i.
$$
维数立即为所列值。$H_i$ 在 $V_i$ 上为恒等，在各其它块为零；因此 $T$ 对 $W_{ij}$ 的权为 $\lambda_i+\lambda_j$。

以下分块括号也直接给出理想性质。在不同的对角块之间，括号为零；$[S_i,W_{jk}]$ 保持相应的 $W_{jk}$。在两两不同的 $i,j,k$ 上，$[W_{ij},W_{jk}]$ 中从 $V_k$ 到 $V_i$ 的块是两个指定方向块的乘积 $XY$，其余非零块为它的辛伴随。没有公共指标时两空间交换。对同一 $W_{ij}$，括号在两个对角块上都是同一个标量乘恒等，标量为行列式的极化 $\det(X+Y)-\det X-\det Y$，因为 $X^*$ 是二阶矩阵的伴随矩阵。这个极化在四维矩阵空间上非退化（系数为 $a d'+d a'+b c'+c b'$）。所以 $[W_{ij},W_{ij}]=K(H_i+H_j)$。由这些关系得到
$$
[\mathfrak{sp},\mathfrak{sp}]=\mathfrak a,\qquad
[\mathfrak a,\mathfrak a]=\mathfrak b,
$$
且 $\mathfrak a,\mathfrak b$ 都是 $\mathfrak{sp}$ 的理想。任何中心元素与全部 $H_i$ 交换，必为对角块元素；再与每个 $S_i$ 及 $W_{ij}$ 交换，迫使对角块都为同一个标量，故中心正是 $\mathfrak c$。特别地，原文把 $[\mathfrak{sp},\mathfrak{sp}]$ 写成 $\mathfrak b$ 不成立，例如 $[E_{i,i+n},E_{i+n,i}]=H_i\notin\mathfrak b$。

现在设 $n\ge3$。若 $\mathfrak a$ 的理想含某个 $W_{ij}$ 中的非零向量 $X$，可取第三指标 $k$，与适当 $W_{jk}$ 元素作括号取得 $W_{ik}$ 中形如 $u\otimes\ell$ 的任意秩一元素，其中 $u$ 是固定的非零像向量而 $\ell$ 任意。再与 $W_{ji}=W_{ij}$ 作括号，可把 $u$ 送到 $V_j$ 中任意向量而保持 $\ell$，所以理想包含全 $W_{jk}$。再应用不同指标间的块乘积，得到所有 $W_{rs}$：从 $W_{jk}$ 与 $W_{kr}$ 得到 $W_{jr}$（$r\ne j,k$），再与 $W_{sj}$ 得到 $W_{sr}$。同块括号产生全部 $T_0$，故包含 $\mathfrak b$。这个论证只用了各 $W_{ij}$，对 $\mathfrak b$ 的理想同样适用。

在 $\mathfrak a$ 中，各 $W_{ij}$ 是 $T$ 的不同非零权空间，故从理想的非对角元素可用联合投影分离出一个非零 $W_{ij}$ 分量。若理想含非中心的纯对角元，则与某 $W_{ij}$ 取括号得到同样结论。故 $\mathfrak a$ 的任一不含在 $\mathfrak c$ 中的理想都包含 $\mathfrak b$，给出其全部理想 $0,\mathfrak c,\mathfrak b,\mathfrak a$。

对 $\mathfrak b$ 本身，用 $T_0$ 的权做投影。各 $W_{ij}$ 的限制权仍非零，且只有 $n=4$ 时互补的两对指标会有相同权：两权之差在 $T_0$ 上消失恰当其系数向量为常向量。在这种重合时，投影给出两块 $X_{ij}+X_{kl}$。选一个非零分量 $X_{ij}$，与 $W_{ij}$ 作括号，利用极化非退化而 $W_{kl}$ 与之交换，可得非零对角元 $H_i+H_j$。它作用于 $W_{ik}$ 非零，故又得单块在理想中。纯对角的非中心元也可直接与一个非零权空间取括号。因此 $\mathfrak b$ 的理想只有 $0,\mathfrak b\cap\mathfrak c,\mathfrak b$，且商 $\mathfrak b/(\mathfrak b\cap\mathfrak c)$ 非交换而单。偶数 $n$ 时 $\mathfrak c\subseteq\mathfrak b$，这才可写成 $\mathfrak b/\mathfrak c$；奇数 $n$ 时 $\mathfrak b\cap\mathfrak c=0$，$\mathfrak b$ 本身单。

最后取 $n=2$，写 $D=S_1\oplus S_2,\ W=W_{12}$，全代数为 $D\oplus W$。$\operatorname{ad}H_1$ 是到 $W$ 的投影，每个理想 $J$ 因而按这两块分解。$W$ 在 $D$ 下简单：两个 $S_i$ 分别从左、右作用，其非对角矩阵单位各自生成全部二阶矩阵代数，所以任何非零不变子空间都含全部矩阵单位。若 $J\cap W=0$，$J\cap D$ 必须中心化 $W$，即两块是相同标量，故 $J=0$ 或 $\mathfrak c$。若 $W\subseteq J$，则由 $[W,W]=\mathfrak c$ 知 $J\cap D$ 含 $\mathfrak c$。若其中有某一块的非标量分量，与该 $S_i$ 作括号得到 $H_i$，再加 $\mathfrak c$ 得整个 $T$；若没有这种分量，则 $J\cap D$ 只可能为 $\mathfrak c$ 或 $T$。所以理想恰为 $0,\mathfrak c,\mathfrak b=W+\mathfrak c$，以及所有包含 $\mathfrak a=W+T$ 的子空间。最后一类全是理想，因为 $[\mathfrak{sp},\mathfrak{sp}]=\mathfrak a$，等价于四维交换商的各线性子空间的原像。

---
