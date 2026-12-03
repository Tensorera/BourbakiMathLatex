## 题面

设 K 为一个交换域，L 为 K 的有限伽罗瓦扩张，G 为其伽罗瓦群。我们令 G 作用于群 GL(n, L)，规定 σ(aij) = (σ(aij))，其中 σ ∈ G，(aij) ∈ GL(n, L)。在此作用下稳定的 GL(n, L) 的每个子群因此具有 G-群结构（习题 23）。a) 证明集合 H¹(G, GL(n, L)) 与 H¹(G, SL(n, L)) 都归结为单个元素（参见 V，§ 10，第 5 号，命题 9）。

b) 证明集合 $\mathbf{H}^{1}(\mathbf{G},\mathbf{PGL}(n,\mathbf{L}))$ 与中心单代数 S 的同构类集合等同，其中代数 $\mathbf{L}\otimes_{\mathbf{K}}\mathbf{S}$ 同构于 $\mathbf{M}_{n}(\mathbf{L})$ （利用习题 24）。通过将这样的代数与其在群 $\mathbf{Br}(\mathbf{K},\mathbf{L})$ （VIII，§ 13）中的类对应，并通过将后一群与 $\mathbf{H}^{2}(\mathbf{G},\mathbf{L}^{*})$ （同上）等同，得到映射 $\mathbf{H}^{1}(\mathbf{G},\mathbf{PGL}(n,\mathbf{L}))\to \mathbf{H}^{2}(\mathbf{G},\mathbf{L}^{*})$ ，它是映射 $\partial^{1}$ （习题 23， $f$ ）的相反映射，后者由扩张 $\mathbf{L}^{*}\to \mathbf{GL}(n,\mathbf{L})\to \mathbf{PGL}(n,\mathbf{L})$ 推导出。证明 $\partial^{1}$ 的像由阶为 $n$ 的元素（在 $\mathbf{H}^{2}(\mathbf{G},\mathbf{L}^{*})$ 中）组成。

c) 证明集合 $\mathbf{H}^{1}(\mathbf{G},\mathbf{Sp}(2n,\mathbf{L}))$ 归结为单个元素（参见 IX，§ 5，第 1 号，定理 1）。

d) 设 Q 是 K-向量空间 V 上的一个二次型， $Q_{L}$ 是它在 $L \otimes_{K} V$ 上导出的二次型。证明 $\mathrm{H}^{1}(\mathrm{G}, \mathbf{O}(\mathrm{Q}_{\mathrm{L}}))$ 与二次型 $Q'$ （V 上的，满足 $Q_{L}'$ 同构于 $Q_{L}$ ）的同构类集合等同。

## 解答

**(a)** 对 $V=K^n$、无额外张量，用第 24 题，$L^n$ 的所有 $K$-形式都由其维数决定，故 $H^1(G,\operatorname{GL}_n(L))$ 只有基点。对 $\operatorname{SL}_n(L)$ 值交叉同态，已有 $f_\sigma=u^{-1}\sigma(u)$；取行列式得 $\det u\in K^*$。把 $u$ 左乘一矩阵 $v\in\operatorname{GL}_n(K)$ 且 $\det v=(\det u)^{-1}$，交叉同态不变，而 $vu\in\operatorname{SL}_n(L)$，故其类也平凡。

**(b)** 矩阵代数的 $L$-自同构群由 Skolem–Noether 定理为 $\operatorname{PGL}_n(L)$，其 $G$-作用正是系数作用。选择代数乘法张量，用第 24 题下降，得到矩阵代数的 $K$-形式。中心和双侧理想经忠实标量扩张检验，故各形式为中心单代数，反之题设 $S$ 都是这种形式。

若交叉同态在 $\operatorname{GL}_n(L)$ 中提升为 $U_\sigma$，记
$$
c_{\sigma,\tau}=U_\sigma\sigma(U_\tau)U_{\sigma\tau}^{-1}\in L^* .
$$
这代表第 23 题的 $\partial^1$。对应代数 $S$ 是固定于 $X\mapsto U_\sigma\sigma(X)U_\sigma^{-1}$ 的矩阵。令 $C_c$ 为该二上循环的交叉乘积代数，则其生成元 $l\in L$、$e_\sigma$ 分别通过标量 $l$、半线性映射 $U_\sigma\sigma$ 作用于 $L^n$；乘法关系正是上述缺陷。其在 $\operatorname{End}_K(L^n)$ 的中心化子为 $S$，因为与 $L$ 交换先得到 $L$-线性矩阵，再与 $e_\sigma$ 交换给固定条件。双中心化定理遂给 $[S]+[C_c]=0$，即题列 Brauer 映射为 $-\partial^1$。

最后，取行列式给出 $c_{\sigma,\tau}^n=\det(U_\sigma)\sigma(\det U_\tau)/\det(U_{\sigma\tau})$，所以像中元素的阶**整除** $n$。若按题面理解为恰好等于 $n$，则 $n>1$ 时基点的像为零，已是反例。

**(c)** 对标准非退化交替型使用第 24 题。下降后的交替型在 $K$ 上仍非退化，因为其到对偶的映射在 $L$ 上成为同构。每个 $2n$ 维非退化交替型都有辛基（取一对配对为 $1$ 的向量并继续在其正交补中归纳），故只有一个形式，$H^1$ 只有基点。

**(d)** 对每个 $\operatorname{O}(Q_L)$ 值交叉同态，扭转半线性作用如第 24 题，$Q_L$ 在固定空间上取 $K$ 值，给出一个 $K$-二次型，其扩张为 $Q_L$。例如在固定基中，基向量的二次值及两基向量的极化系数皆为固定标量，故整个二次型下降，此论证也包括特征二。两个交叉同态等价恰当且仅当下降的二次型同构，第 24 题的相同比较证明两方向。下降空间与 $V$ 同维，选一个线性识别即可把二次型写在 $V$ 上，所得同构类与该选择无关。

---
