## 题面

**第 22 题**

在习题 1 至 27 中，p 表示一个固定的素数。若 A 是一个环，则维特向量环 W(A) 指的是依附于素数 p 的那个维特向量环。

设 A 是一个 $\mathbf{Z}_{(p)}$ -代数。我们以 $D_{A}$ 表示 W(A) 上由两个未定元 F 和 V 生成的、且满足下列关系式的代数

$$
\begin{array}{l l l l} \mathbf {F a} & = (\mathbf {F a}). \mathbf {F} & \text { for } & a \in \mathbf {W} (\mathbf {A}) \\ a \mathbf {V} & = \mathbf {V} (\mathbf {F a}) & \text { for } & a \in \mathbf {W} (\mathbf {A}) \\ \mathbf {F V} & = p & & \\ \mathbf {V a F} & = \mathbf {V a} & \text { for } & a \in \mathbf {W} (\mathbf {A}), \end{array}
$$

其中 F 与 V 分别表示 W(A) 的弗罗贝尼乌斯同态与位移同态。a) 设 B 是一个 A -代数。让 F 与 V 经由 W(B) 的弗罗贝尼乌斯同态与位移同态作用在 W(B) 上，我们就给 W(B) 赋以 $\mathfrak{D}_{\mathrm{A}}$ -模结构。类似地，对每个整数 $n \geqslant 1$，W $_n$ (B) 是一个 $\mathfrak{D}_{\mathrm{A}}$ -模。

**b)** 对每个元素 $x$（属于 $\mathfrak{D}_{\mathbf{A}}$），存在 W(A) 的元素的一个有限支撑族 $(a_{i})_{i\in\mathbf{Z}}$，由下列等式所刻画

$$
x = \sum_ {n \geqslant 1} a _ {- n} \mathbf {F} ^ {n} + a _ {0} + \sum_ {n \geqslant 1} \mathbf {V} ^ {n} a _ {n}.
$$

**c)** 假设 W(A) 是整环。设 $x \in \mathfrak{D}_{\mathbf{A}}$。我们以 $\delta(x)$ 表示最大的整数 $n$，使得 $a_{n}$ 非零。若 $x$ 与 $y$ 是 $\mathfrak{D}_{\mathbf{A}}$ 的两个非零元素，则有 $\delta(xy) = \delta(x) + \delta(y)$。由此推出 $\mathfrak{D}_{\mathbf{A}}$ 是整环。

**d)** 若 A 是特征为 p 的完满环，则可把条件 VaF = Va（$a \in \mathrm{W}(\mathrm{A})$）换成条件 VF = p。左理想 $D_{A}V$（$D_{A}$ 中的左理想）是双边理想。

**e)** 若 k 是特征为 p 的完满域，则 $D_{k}$ 是诺特环。（把 $D_{k}$ 看作 W(k) 上由两个未定元 X 与 Y 生成的、且满足关系式 XY = YX 与 Xa = (Fa) X, aY = Y(Fa)（$a \in \mathrm{W}(k)$）的环的一个商。然后应用 III, § 2, 第 8 目，定理 1 的推论 2 以及习题 10。）

## 解答

**a)** 把末条关系的右端读作系数 $V_A(a)\in W(A)$。Witt 恒等式
$$
F(az)=F(a)F(z),\quad aV(z)=V(F(a)z),\quad FV(z)=pz,\quad
V(aF(z))=V(a)z
$$
给出所称 $W(B)$ 上的左作用，系数经 $W(A)\to W(B)$。这些恒等式可由泛鬼分量证明。若 $B$ 为特征 $p$，$F$ 逐坐标取幂，所以作用下降到各 $W_n(B)$。一般 $\mathbf Z_{(p)}$-代数的截断断言按字面失败，例如在 $B=\mathbf Z_{(p)}$ 时，$F$ 的首坐标为 $z_0^p+p z_1$，不由 $W_1(B)$ 上的 $z_0$ 决定。

**b)** 通过关系可把每个词写成题给形式。具体地，先把 $F$ 左侧或 $V$ 右侧的系数移向中间，凡 $F$ 在 $V$ 左方相邻处以 $FV=p$ 消去两者，凡 $V$ 在 $F$ 左侧且中间有系数处以 $VaF=V_A(a)$ 消去两者。归纳词长，只余纯 $F$ 幂左乘系数，或纯 $V$ 幂右乘系数。

为证唯一，在 $W(A[T])$ 上让一个已化简的表达式作用于 $\tau(T)$。在第 $m$ 个坐标归纳：若先前各坐标的各个单项全为零，该坐标在求和时是普通和。各负指标项 $a_{-n}F^n$（包括 $n=0$ 的系数）贡献
$(a_{-n})_m T^{p^{m+n}}$；各正指标 $1\le n\le m$ 贡献 $(a_n)_{m-n}T^{p^{m-n}}$。这些幂次各不相同。若表达式为零，所有这些系数都为零，可逐次归纳，最后每个 $a_i=0$。

**c)** $V_A(1)a=V_A(F_A(a))$，且 $V_A(1)\ne0$。若 $W(A)$ 为整环，就知 $F_A$ 单射，且 $p=F_A(V_A(1))\ne0$。在有向极限 $R=\varinjlim(W(A),F_A)$ 中，$F_A$ 延为自同构 $\varphi$。用斜 Laurent 环，令 $t^{-1}a=\varphi(a)t^{-1}$，将 $F,V$ 分别送到 $t^{-1},pt$。所有关系保持，因为 $V_A(a)=p\varphi^{-1}(a)$，且 $p$ 不动。b) 的标准形在此映射下，各项占不同的次数且非零系数仍非零，所以映射单射，$\delta$ 等于在 $t$ 中的最高次数。斜 Laurent 环中最高系数的乘积经一个自同构变换后仍非零，故 $\delta$ 可加，从而 $D_A$ 无零因子。

**d)** 完满特征 $p$ 下 $F_A$ 可逆且 $VF=p$ 已由旧式取 $a=1$ 得到。反之，$VaF=VF\,F_A^{-1}(a)=pF_A^{-1}(a)=V_A(a)$，故关系可替换。左理想 $D_AV$ 右乘任一系数时，由 $Va=F_A^{-1}(a)V$ 保持；右乘 $F$ 时由 $VF=p=FV$ 保持；右乘 $V$ 也保持。因此它双边。

**e)** 对完满域 $k$，$W(k)$ 是离散赋值环。先作斜多项式环 $W(k)[X;F_A]$，再对固定 $X$、在系数上为 $F_A^{-1}$ 的自同构作第二斜多项式环加入 $Y$。斜 Hilbert 基定理两次给左右 Noether 性。按 d)，$D_k$ 是它模 $XY-p$ 的商（令 $X=F,Y=V$），所以同样 Noether。

---
