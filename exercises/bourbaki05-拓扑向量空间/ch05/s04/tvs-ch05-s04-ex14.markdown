## 题面

设 E 是一个复希尔伯特空间，T 是 E 的一个 Hilbert-Schmidt 自同态。a) 设 R 与 L 是正 Hilbert-Schmidt 自同态，满足 $R^{2} = T^{*}T$ 与 $L^{2} = TT^{*}$（V, p. 57, cor. 3）；令 $R = \text{abs}(T)$，并称之为 T 的「绝对值」（cf. V, p. 75, exerc. 4）；我们有 $L = \text{abs}(T^{*})$。证明 $\text{Ker}(T) = \text{Ker}(R)$ 且 $\overline{L(\text{E})} = \overline{T(\text{E})}$。存在唯一的等距 V，它从 $R(\text{E})$ 到 $T(\text{E})$ 上，使得 T = VR；若把 V 连续地延拓到 $\overline{R(\text{E})}$，再延拓为一个算子 $U \in \mathcal{L}(\text{E})$（通过在 $R(\text{E})$ 的正交补上取 U.x = 0），则我们仍有 T = UR（T 的极分解）。于是 $R = U^{*}T = U^{*}UR = RU^{*}U$ 且 $L = URU^{*}$、$T = LU^{*}$。若 T 属于 $\mathcal{L}^{1}(\text{E})$，则 $R = \text{abs}(T)$ 亦然，且 T 是两个 Hilbert-Schmidt 自同态的乘积。

**b)** 若 $T$ 属于 $\mathcal{L}^1 (\mathrm{E})$，证明 $\operatorname {Tr}(\operatorname {abs}(T)) = \sup (\sum_i |\langle a_i | T.b_i\rangle |)$，其中在右端，$(a_{i})$ 与 $(b_{i})$ 取遍 E 的标准正交基组成的集（利用 $T$ 的极分解）。证明：若置 $\| T\| _1 = \operatorname {Tr}(\operatorname {abs}(T))$，则 $\| T\| _1$ 是空间 $\mathcal{L}^1 (\mathrm{E})$ 上的一个范数，使得 $\| T\| _2\leqslant \| T\| _1$。

**c)** 反之，若 $T \in \mathcal{L}(\mathrm{E})$ 使得对每一对 $((a_i), (b_i))$（$\mathbf{E}$ 的标准正交基的），和式 $\sum_{i} |\langle a_i | T \cdot b_i \rangle|$ 都有限，则 $T \in \mathcal{L}^1(\mathrm{E})$（首先注意 $T$ 是一个 Hilbert-Schmidt 自同态，然后利用 $T$ 的极分解）。

**d)** 设 $(\bar{T}_{\nu})$ 是 Hilbert-Schmidt 自同态（相应地 $\mathcal{L}^1 (\mathrm{E})$ 的元素）的一个序列，使得对 E 的每对点 $x,y$，序列 $(\langle x|T_{\nu}.y\rangle)$ 收敛于 $\langle x|T.y\rangle$，其中 $T$ 是一个从 E 到其自身的线性映射；此外，假设范数序列 $\| T_{\nu}\| _2$（相应地 $\| T_{\nu}\| _1$）有界。证明 $T$ 是一个 Hilbert-Schmidt 自同态（相应地 $\mathcal{L}^1 (\mathrm{E})$ 的一个元素）（利用 $b$ ) 与 $c$ )）。

**e)** 由 $d$ ) 推出：空间 $\mathcal{L}^1 (\mathrm{E})$ 对范数 $\| T\| _1$ 是一个 Banach 空间。

**f)** 为使一个自同态 $T \in \mathcal{L}(\mathrm{E})$ 属于 $\mathcal{L}^1(\mathrm{E})$，必要且充分的是：对至少一个标准正交基 $(e_i)$（$\mathrm{E}$ 的），和式 $\sum_{i} \| T.e_i\|$ 有限（沿用 $a$ ) 的记号，注意 $|\langle e_i|R.e_i\rangle| \leqslant \| T.e_i\|$）。

**g)** 在空间 $\ell_{\mathbf{C}}^2$ 中，令 $(e_n)$ 为典范标准正交基，并令 $a = \sum_{n=0}^{\infty} \frac{1}{n+1} e_n$；

若 $\mathrm{F}$ 是一维子空间 $\mathbf{C}.a$，则正交投影算子 $p_{\mathrm{F}}$ 有有限迹，但级数 $\sum_{n}\| p_{\mathrm{F}}\cdot e_n\|$ 不收敛。

## 解答

**a)** $\|Rx\|^2=\|Tx\|^2$，故两核相同，且 $Rx\mapsto Tx$ 是良定义的满等距。类似地 $\ker L=\ker T^*$，取正交补得 $\overline{L(E)}=\overline{T(E)}$。延拓给偏等距 $U$，初始空间为 $\overline{R(E)}$、终止空间为 $\overline{T(E)}$，且 $T=UR$。因此 $R=U^*T=U^*UR=RU^*U$。$URU^*\ge0$，平方是 $TT^*$，由唯一正平方根知 $L=URU^*$。于是 $T=LU$；题面的 $LU^*$ 一般错误，例如在一维取 $T=iI$。若 $T$ 迹类，其奇异值可和，故 $R$ 迹类且 $T=(UR^{1/2})R^{1/2}$ 为两个 Hilbert–Schmidt 算子之积。

**b)** 取 $R$ 的正交特征系，其中非零特征值为 $s_j$，相应单位向量为 $e_j$。对两组正交基，
$$
\sum_i|\langle a_i,Tb_i\rangle|
\le\sum_j s_j\sum_i|\langle a_i,Ue_j\rangle|\,|\langle e_j,b_i\rangle|
\le\sum_j s_j
$$
由 Cauchy–Schwarz 与 Parseval。反向，可使任意有限对 $(Ue_j,e_j)$ 成为所选两基的同指标部分，再各自补全；得到至少任意有限奇异值和的界。故上确界就是迹，三角不等式和齐次性从该公式立即推出，确定性由所有矩阵元；平方可和范数不超过绝对值和。

**c)** 先证紧性。若 $T$ 非紧，则存在 $c>0$，对任意有限维 $F$ 都可在 $F^\perp$ 中取单位 $b$ 使 $\|Tb\|>c$，否则 $T$ 可用 $TP_F$ 作任意精确的有限秩逼近。递归选择 $b_i$，要求它正交于先前 $b_j$ 及 $T^*a_j$，并置 $a_i=Tb_i/\|Tb_i\|$。这样两列都正交标准且各对矩阵元至少 $c$。若空间可分，可在递归中另留无穷多单位方向，用有限个附加正交条件使它们分别正交于所选 $b_i$ 和 $a_i$，确保两列的正交补维数同为可数；非可分时两者余维自然同为原 Hilbert 维数。遂可把两列配对补成基，与假设矛盾。故 $T$ 紧。若其奇异值的和发散，取一个仍发散的子列并留无穷多个未取的奇异方向（可删掉绝对和有限的稀疏子列）。同样把奇异向量两边配对补基，就得到发散的和式，矛盾。于是 $T$ 迹类，当然也是 Hilbert–Schmidt。

**d)** 所给一致界控制算子范数，取矩阵元极限知 $T$ 有界。Hilbert–Schmidt 情形，对任意有限方形矩阵块的平方和取极限，仍不超过原有界平方；对块取上确界得结论。迹类情形，用 b) 对任意两组正交基的有限配对和取极限，仍有统一界；再用 c)，得 $T$ 迹类且迹范数保留上界。

**e)** 迹范数 Cauchy 蕴含算子范数 Cauchy，设算子范数极限为 $T$。由 d) 它是迹类。再对差 $T_\nu-T_\mu$ 用 d) 并令 $\mu\to\infty$，得到迹范数收敛。

**f)** 若某基上 $\sum_i\|Te_i\|<\infty$，将 $T$ 写成对应秩一算子和，每项迹范数为 $\|Te_i\|$。级数由 e) 在迹范数收敛，其算子极限在基上确为 $T$。反向，选 $R$ 的特征基并补上核方向，$\|Te_i\|=\|Re_i\|$，在这组基上诸范数之和就是 $\operatorname{Tr}(R)$。

**g)** $p_F$ 为秩一投影，迹为 $1$；但 $\|p_F e_n\|=1/((n+1)\|a\|)$，其和发散。这也说明 f) 不能替换成所有基。

---
