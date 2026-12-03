## 题面

¶ a) 设 M 是一个 π-准素模，且没有非零的无限高度元素，并设 N 是 M 的纯子模，由 M 的一个极大拟自由元素族生成（习题 4 和 7，b)）。证明 M/N 是一个可除模（用反证法论证，依次应用习题 8，c)、习题 7，c)、习题 7，b)，最后应用习题 4，c））。

b) 考虑 M 上如下定义的可度量化拓扑 $\mathcal{T}$ ：取子模 $\pi^n\mathbf{M}$ （对所有整数 $n\geqslant 0$ ）作为 0 的邻域基（一般拓扑，III，第5页）。那么，M 关于子模 P 的商 M/P 是可除的，当且仅当 P 在拓扑 $\mathcal{T}$ 下在 M 中处处稠密。

c) 设 $P_{1}$ , $P_{2}$ 是 M 的两个子模，它们是纯的，在拓扑 T 下在 M 中处处稠密，并且是循环子模的直和。证明 $P_{1}$ 和 $P_{2}$ 是同构的（注意 $P_{1}/\pi^{n}P_{1}$ 对所有 n 同构于 $M/\pi^{n}M$ ）。

d) 设 $\hat{\mathbf{M}}$ 是 $\mathbf{M}$ 关于拓扑 $\mathcal{T}$ 的完备化（一般拓扑学，III，第24页）。证明 $x \mapsto \alpha x$ 是从 $\hat{\mathbf{M}}$ 到 $\alpha \hat{\mathbf{M}}$ 上的严格态射，对所有 $\alpha \in \mathbf{A}$ ， $\pi^n \hat{\mathbf{M}}$ 是开且闭的子模，且是 $\pi^n \mathbf{M}$ 的闭包（对所有 $n$ ），并且商模 $\hat{\mathbf{M}} / \pi^n \hat{\mathbf{M}}$ 与 $\mathbf{M} / \pi^n \mathbf{M}$ 是同构的。

e) 设 $\bar{\mathbf{M}}$ 为 $\hat{\mathbf{M}}$ 的挠子模；证明 $\bar{\mathbf{M}}$ 是一个 $\pi$ -准素模，有 $\bar{\bar{\mathbf{M}}} = \bar{\mathbf{M}}$ ，并且 $\mathbf{M}$ 是 $\bar{\mathbf{M}}$ 的纯子模。

f) 假设 $\pi$ -准素模 M 是循环子模的一个族 $(E_{\alpha})$ 的直和。那么 T 是离散的当且仅当 M 的零化子是 0。在这种情况下，令 E 为积模 $\prod_{\alpha} E_{\alpha}$ ，并令 F 为 E 的由这样的元素组成的子模：这些元素除

可数多个坐标外所有坐标均为零；证明 $\hat{\mathbf{M}}$ 随后可以（作为非拓扑模）与 $F$ 的由这样的 $(x_{\alpha})$ 组成的子模等同：对于每个整数 $n$ ，只有有限多个指标 $\alpha$ 使得 $x_{\alpha} \notin \pi^{n} E_{\alpha}$ 。然后证明这四个模 $\mathbf{M}$ , $\hat{\mathbf{M}}$ , $\bar{\mathbf{M}}$ 和 $F$ 是不同的。由此推出 $\bar{\mathbf{M}}$ 不是循环模的直和（使用 $e$ ），并且它不是不可分解模的直和（注意 $\bar{\mathbf{M}}$ 不含无限高度的元素，并应用习题8，c））。

## 解答

a) 若 $M/N$ 不可除，习题 8(c) 给出一个非零循环直因子 $C$。它在 $M$ 中的原像 $P$ 是纯的（习题 7(b)），且 $N$ 作为 $P$ 的纯子模有循环商，故 $P=N\oplus Ax$（习题 7(c)）。在此分解中添上 $x$ 后仍得到 $M$ 的拟自由族，违背极大性。

b) $P$ 稠密恰当 $M=P+\pi^nM$ 对每个 $n$ 成立。这等价于 $\pi(M/P)=M/P$，亦即商模可除。交 $\bigcap_n\pi^nM=0$ 保证所给邻域基定义可度量的 Hausdorff 拓扑。

c) 对纯且稠密的 $P$，包含映射诱导 $P/\pi^nP\simeq M/\pi^nM$。在 $P/\pi^{n+1}P$ 中，令 $S$ 为被 $\pi$ 消去的元素组成的子模。$[S\cap\pi^{n-1}(P/\pi^{n+1}P)]/[S\cap\pi^n(P/\pi^{n+1}P)]$ 的维数恰为 P 的阶 $\pi^n$ 的循环直因子的数目：长于 $n$ 的因子在截断后长为 $n+1$，并在分子分母中等量出现。故两个 $P$ 的所有循环重数一致。

d) 用 a) 的纯稠密循环直和 $D=\bigoplus_i D_i$ 识别 $\widehat M=\varprojlim M/\pi^nM=\varprojlim D/\pi^nD$。逐坐标取逆极限，得到 $\prod_i D_i$ 中满足对每个 $n$ 仅有限多个坐标不在 $\pi^nD_i$ 的子模。该条件也充分，因为模 $\pi^n$ 的坐标确实有有限支撑，并相容。设 $U_r$ 为其中所有坐标属于 $\pi^rD_i$ 的子模。若 $x\in U_r$，在每个非零坐标选择 $y_i$ 使 $\pi^ry_i=x_i$，且高度恰为 $x_i$ 高度减 $r$；零坐标取 $y_i=0$。于是 $y$ 仍满足限制条件，故 $U_r=\pi^r\widehat M$。同样，$\pi^rU_s=U_{r+s}$，所以乘 $\pi^r$ 作为到其像的映射是开的。与 $\pi$ 互素的标量在每个商上可逆，且其逆相容；零标量也是到其像的严格态射。这证明所有标量的断言。$U_r$ 是投影到 $M/\pi^rM$ 的开闭核，而稠密性给出 $U_r=\overline{\pi^rM}$。

e) 与 $\pi$ 互素的标量作用可逆，所以 $\widehat M$ 的挠元都被 $\pi$ 的幂消去。若 $x=\pi^ry$ 属于 $\bar M$，则 $y$ 也被 $\pi$ 的幂消去，故 $\bar M\cap U_r=\pi^r\bar M$。这表明 $\bar M$ 在 $\widehat M$ 中稠密且带诱导拓扑，因而其完备化仍为 $\widehat M$，再次取挠子模得到 $\bar M$。由 d) 中的商同构亦有 $M\cap\pi^r\bar M=\pi^rM$，所以 $M$ 在 $\bar M$ 中纯。

f) 离散当且仅当某个 $\pi^rM=0$，即零化子**非零**。题面的“零化子是 0”应对应**非离散**，随后四模相异的断言正针对这一无界情形。d) 的坐标构造给出完备化描述；每个非零坐标都有有限高度，故支撑为可数个有限集之并。选阶严格递增且趋于无穷的可数个坐标，阶分别为 $\pi^{a_j}$。把每处取为阶 $\pi$ 的非零元素，得到 $\bar M\setminus M$；把每处取为高度 $\lfloor a_j/2\rfloor$ 的元素，得到 $\widehat M\setminus\bar M$；把每处取为生成元，得到 $F\setminus\widehat M$。若 $\bar M$ 是循环直和，其阶仍无界，按相同构造，其完备化会出现不在 $\bar M$ 内的挠元，与 e) 矛盾。最后，$\bar M$ 没有非零无限高度元素，故其不可分解直因子也没有，习题 8(c) 意味着任何这样的直因子都循环。

---
