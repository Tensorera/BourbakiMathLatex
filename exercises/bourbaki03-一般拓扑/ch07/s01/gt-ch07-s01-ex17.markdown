## 题面

设 $E=(\mathbf Q_p)^n$ 是 $p$ 进数域的 $n$ 重积，赋以加法群的乘积拓扑和自然的 $\mathbf Q_p$ 向量空间结构。记 $v_p$ 为加法赋值，对 $x\ne0$ 置 $|x|_p=p^{-v_p(x)}$，并置 $|0|_p=0$。对 $\boldsymbol x=(x_i)\in E$ 定义 $\|\boldsymbol x\|=\max_i |x_i|_p$。

a) 证明 $A\subset E$ 相对紧，当且仅当 $\sup_{\boldsymbol x\in A}\|\boldsymbol x\|<+\infty$。[注意 $v_p$ 在 $\mathbf Q_p^*$ 上到离散群 $\mathbf Z$ 连续。]

b) 证明 $E$ 的任意闭子群 $G$ 都是 $p$ 进整数环 $\mathbf Z_p$ 上的拓扑模。[若 $\boldsymbol x\in G$，则各整数倍 $m\boldsymbol x$ 都属于 $G$，而 $\mathbf Z$ 在 $\mathbf Z_p$ 中稠密。]

c) 若 $K$ 是 $E$ 的紧子群，证明存在 $E$ 中的 $m\le n$ 个线性无关向量 $\boldsymbol a_1,\ldots,\boldsymbol a_m$，使 $K$ 是诸 $\mathbf Z_p\boldsymbol a_i$ 的直和。[先用 a) 将 $K$ 包含于 $\bigoplus_{j=1}^n\mathbf Z_p p^k\boldsymbol e_j$，再应用主理想整环上的模理论。]

d) 若 $G$ 是 $E$ 的闭非紧子群，证明 $G$ 含一条非零向量直线 $\mathbf Q_p\boldsymbol a$。[在紧的单位球面上选取 $\boldsymbol x_r\in G$，使 $p^{-r}\boldsymbol x_r\in G$，再取聚点。]

e) 设 $G$ 是 $E$ 的闭子群，$V$ 是包含于 $G$ 的最大 $\mathbf Q_p$ 向量子空间，$W$ 是 $V$ 的向量补空间。证明 $W\cap G$ 紧，且 $G=V\oplus(W\cap G)$。[可仿照本节第 2 小节定理 2。]

f) 对 $E$ 的子群 $G$，令
\[
G^*=\left\{\boldsymbol u\in E:\quad
(\boldsymbol u\mid\boldsymbol x)=\sum_{i=1}^n u_i x_i\in\mathbf Z_p
\text{ 对一切 }\boldsymbol x\in G\text{ 成立}\right\}.
\]
证明 $G^*$ 闭，且 $(\overline G)^*=G^*$，$(G^*)^*=\overline G$。

g) 对 $E$ 的闭子群，陈述并证明本节习题 2 至 8 的相应结论。特别地，证明形如
\[
(\mathbf Q_p)^r\times(\mathbf Q_p/\mathbf Z_p)^s
\times(\mathbf Z_p)^t\times F
\]
的拓扑群的每个闭子群和每个 Hausdorff 商群仍有此形式，其中 $F$ 是有限多个 $p$ 幂阶循环群的乘积。

## 解答

**(a)** $p$ 进绝对值在零点连续，在非零点附近局部常值。因此该最大值范数连续，紧集必有界。反之，有界集包含于某个 $p^{-k}\mathbf Z_p^n$。$\mathbf Z_p$ 是有限环 $\mathbf Z/p^j\mathbf Z$ 的逆极限，故紧；缩放及有限乘积仍紧。由于 $E$ Hausdorff，该球闭，有界集的闭包遂紧。空集也满足结论。

**(b)** 若 $x\in G$、$\alpha\in\mathbf Z_p$，取整数 $m_j\to\alpha$。由域乘法连续，$m_jx\to\alpha x$，而 $G$ 闭，故 $\alpha x\in G$。加法及标量乘的连续性是环境空间相应运算的限制。

**(c)** $K$ 由 (a) 包含于某个自由 $\mathbf Z_p$ 模 $p^k\mathbf Z_p^n$。由 (b) 它是子模，而 $\mathbf Z_p$ 是主理想整环，故 $K$ 有有限自由基 $(a_i)_{i=1}^m$，且 $m\le n$。若这些向量在 $\mathbf Q_p$ 上有线性关系，乘以适当的 $p$ 幂可使全部系数在 $\mathbf Z_p$，与模基独立矛盾。相应加法同构 $\mathbf Z_p^m\to K$ 连续，由紧性及 Hausdorff 性亦是拓扑同构。

**(d)** $G$ 闭而非紧，故由 (a) 无界。对每个 $r$ 取 $y_r\in G$，其范数等于 $p^{s_r}$，其中 $s_r\ge r$，置 $x_r=p^{s_r}y_r$。则 $\|x_r\|=1$ 且 $p^{-r}x_r=p^{s_r-r}y_r\in G$。紧的单位球面提供一个聚点 $a$，仍有 $\|a\|=1$。对任意固定 $k\ge0$，$r\ge k$ 时 $p^{-k}x_r=p^{r-k}(p^{-r}x_r)\in G$，取沿聚点的极限得 $p^{-k}a\in G$。由 (b)，$p^{-k}\mathbf Z_p a\subseteq G$，各 $k$ 的并就是 $\mathbf Q_p a$。

**(e)** 所有包含于 $G$ 的向量直线生成的向量子空间仍包含于 $G$，因为只要取有限次相加。这就是 $V$。对任意补空间 $W$，分解 $g=v+w$ 后 $w=g-v\in G$，得 $G=V\oplus (W\cap G)$，环境的向量投影给拓扑直和。若闭子群 $W\cap G$ 不紧，则在 $W$ 内应用 (d) 得其中含向量直线，违反 $V\cap W=0$。故它紧。

**(f)** 对固定 $x$，映射 $u\mapsto(u\mid x)$ 连续，而 $\mathbf Z_p$ 闭，故 $G^*$ 是闭集。对固定 $u$ 用同一理由，有 $u$ 在 $G$ 上配对取整当且仅当在 $\overline G$ 上配对取整。可由此将双伴随的证明化归 $G$ 闭的情形。

由 (c)、(e)，选 $E$ 的一组向量基，使前一批坐标上的群为整条 $\mathbf Q_p$、中间一批为 $\mathbf Z_p$、最后一批为 $0$。对偶基下的配对是坐标乘积之和。配对与 $\mathbf Q_p$ 总在 $\mathbf Z_p$ 中迫使相应坐标为零，与 $\mathbf Z_p$ 总在 $\mathbf Z_p$ 中等价于相应坐标在 $\mathbf Z_p$，而与零坐标配对无任何限制。因此在对偶基下 $G^*$ 的三批坐标分别为 $0$、$\mathbf Z_p$、$\mathbf Q_p$。再取一次伴随，所得正是 $G$。合并即得任意子群的 $G^{**}=\overline G$。

**(g)** 对闭群 $G$ 记 $r(G)=\dim_{\mathbf Q_p}\operatorname{span}_{\mathbf Q_p}G$，$d(G)$ 为 (e) 中向量部分的维数。下述分解中的子群都取闭的，直和用拓扑群结构。

- **对应习题 2。** 若 $G=H\oplus K$，则 $\operatorname{span}H\cap\operatorname{span}K=0$，所以秩相加。事实上，若向量同时为两边的线性组合，同乘适当的 $p^m$ 可使两表示的系数同时在 $\mathbf Z_p$。因 $H,K$ 是模，乘后的向量属于 $H\cap K$，故为零。等价地，自然映射 $G\otimes_{\mathbf Z_p}\mathbf Q_p\to\operatorname{span}G$ 为同构，这是因为将 $\mathbf Z_p$ 局部化到 $\mathbf Q_p$ 后只需乘一个共同分母；用 (c) 的模基及 (e) 亦可直接验证。

- **对应习题 3。** 在紧子群 $G$ 中，闭子群 $H$ 有闭直和补，当且仅当 $H=G\cap U$，其中 $U$ 为一个向量子空间。必要性用上一步并取 $U=\operatorname{span}H$。反之，若 $0\ne a\in\mathbf Z_p$ 且 $ag\in H$，则 $g\in U$，所以 $G/H$ 无挠。由 (c) 它是有限生成无挠 $\mathbf Z_p$ 模，因而自由。提升其一个基得到直和补，补群是有限个 $\mathbf Z_p$ 方向的连续像，故紧。两紧因子的连乘是到 Hausdorff 群的连续双射，所以分解是拓扑直和。

- **对应习题 4。** 紧子群 $H,K$ 的和紧。并且
  \[
  \operatorname{span}(H\cap K)=\operatorname{span}H\cap\operatorname{span}K,
  \]
  仍通过同乘一个 $p^m$ 清除两边系数的分母。因此向量维数公式给出 $r(H)+r(K)=r(H\cap K)+r(H+K)$。

- **对应习题 5。** 若 $G'\subseteq G$ 闭，记最大向量部分为 $V',V$。先任取 $V'$ 的向量补，把 $G'=V'\oplus D$ 按 (e) 分解，$D$ 紧。按对应习题 3 将 $D$ 分为 $(D\cap V)\oplus D_1$。$D_1$ 的投影在 $E/V$ 中是紧模，投影限制在 $D_1$ 上单射，其整基的像由 (c) 实为 $\mathbf Q_p$ 线性无关。故 $\operatorname{span}D_1\cap V=0$，可以选包含 $D_1$ 的 $V$ 的向量补 $W$。此时 $G=V\oplus K$，$K=G\cap W$，且 $G'=(G'\cap V)\oplus(G'\cap K)$，其中 $G'\cap K=D_1$。两直和均自环境向量投影得到。

  所以 $G/G'\simeq V/(G'\cap V)\times K/D_1$。由 (c)、(e)，前一因子在选定坐标后等于若干 $\mathbf Q_p$ 和 $\mathbf Q_p/\mathbf Z_p$ 的积。后一因子由主理想整环上的不变因子分解是若干 $\mathbf Z_p$ 和 $\mathbf Z_p/p^j\mathbf Z_p$ 的积，模同构由有限基的线性坐标给出连续的商同构。反过来，任何题给形式均能实现为这种欧氏 $p$ 进空间内两个闭子群的商：圆周型因子用 $\mathbf Q_p/\mathbf Z_p$，有限循环因子用 $\mathbf Z_p/p^j\mathbf Z_p$，其余因子除以零。若乘积中有闭子群，取它在上方闭群中的闭原像，就把它写成两个闭群的商；该乘积的任意 Hausdorff 商也同理。商映射开且限制到饱和子集仍开，故这些同构都是拓扑的。

- **对应习题 6。** 实际上 $H,K$ 闭时 $H+K$ 总闭。若 $V,W$ 是两者的向量部分，则 $H+K$ 在模 $V+W$ 的向量商中是两个紧模的像之和，因而紧。由于 $H+K$ 包含 $V+W$，它是该紧集的闭原像。该紧像不能含非零 $\mathbf Q_p$ 向量直线，故 $V+W$ 恰是 $H+K$ 的向量部分。$H\cap K$ 的向量部分为 $V\cap W$，所以 $d(H)+d(K)=d(H\cap K)+d(H+K)$。

  再用对应习题 5 给 $G=H+K$ 与 $L_0=H\cap K$ 选共同补空间 $U$，令 $M=G\cap U$、$L=L_0\cap U$，并令 $H',K'$ 为 $H,K$ 投影到 $U$ 的像。显然 $M=H'+K'$。若 $h,k$ 投影相同，则 $h-k=v+w$，$v\in V,w\in W$，于是 $h-v=k+w\in L_0$，故 $H'\cap K'=L$。令 $H''=H\cap(V+W)$、$K''=K\cap(V+W)$；模去 $V\cap W$ 后，$H''$ 分为 $V$ 与 $H''\cap W$，$K''$ 分为 $W$ 与 $K''\cap V$。其和为 $V+W$，交由后两项组成，得到 $r(H'')+r(K'')=r(H''\cap K'')+r(V+W)$。此外清除系数分母说明 $\operatorname{span}H\cap(V+W)=\operatorname{span}H''$，故 $r(H)=r(H'')+r(H')$，$K$ 同理。再对紧群 $H',K'$ 用对应习题 4，即得 $r(H)+r(K)=r(H\cap K)+r(H+K)$。也可直接用对应习题 4 的清分母论证，它对所有闭模都成立。

- **对应习题 7。** 若 $G=H\oplus K$ 且两分量闭，对应习题 2 的清分母证明仍给 $\operatorname{span}H\cap\operatorname{span}K=0$，于是 $H=G\cap\operatorname{span}H$。若 $H=G\cap A$ 且 $A$ 是向量子空间，用对应习题 5 的共同分解。向量部分中 $H\cap V=A\cap V$ 有向量补，紧部分中 $H\cap W$ 是 $G\cap W$ 与 $A$ 的交，按对应习题 3 有紧直和补。将两补相加即得在 $G$ 中的闭拓扑直和补。

- **对应习题 8。** 对闭群 $D$，(f) 的三批坐标给出
  \[
  r(D^*)=n-d(D),\qquad d(D^*)=n-r(D).
  \]
  由定义 $(H+K)^*=H^*\cap K^*$，再用双伴随及 $H^*+K^*$ 已闭，得 $(H\cap K)^*=H^*+K^*$。闭性与其伴随和的闭性在本情形均成立。实数版本中根据秩等式或维数等式推得 $H+K$ 闭的两个充分条件仍然成立，而且这里无需额外条件，因为对应习题 6 已证明闭性与两个等式自动成立。

---
