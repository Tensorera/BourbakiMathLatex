## 题面

设 K 为一个域，F 为有理分式域 $\mathrm{K}(\mathrm{T})$ 。群 $\mathrm{GL}_{2}(\mathrm{K})$ 按法则 $(\gamma f)(\mathrm{T}) = f\left(\frac{a\mathrm{T} + b}{c\mathrm{T} + d}\right)$ 作用于 F，其中 $\gamma = \begin{pmatrix} a & b \\ c & d \end{pmatrix} \in \mathrm{GL}_{2}(\mathrm{K})$ 且 $f \in F$ 。中心 $K^{*}$ .I （即 $\mathrm{GL}_{2}(\mathrm{K})$ 的单位元）平凡地作用，因此通过取商，我们得到 $\mathrm{PGL}_{2}(\mathrm{K}) = \mathrm{GL}_{2}(\mathrm{K}) / \mathrm{K}^{*}$ .I 到 K 的扩张 F 的自同构群内的一个同态。这个同态是双射的（V，第 148 页，习题 11）。

a) 设 H 是 $\mathrm{PGL}_{2}(\mathbf{K})$ 的一个 h 阶有限子群，并设 E 为 H 的不变量域，从而 $F = E(T)$ 是 E 的伽罗瓦扩张，其伽罗瓦群为 H（V，第 66 页，定理 3）。设

$$
\mathrm{H} (\mathrm{X}) = \prod_ {s \in \mathrm{H}} (\mathrm{X} - s (\mathrm{T})) = \sum_ {i = 0} ^ {h} (- 1) ^ {i} \mathrm{S} _ {i} (\mathrm{T}) \mathrm{X} ^ {h - i}
$$

为 T 在 E 上的极小多项式。对于每个满足 $0 \leqslant i \leqslant h$ 的 i，或者 $S_{i}(T) \in K$ ，或者 $E = K(S_{i}(T))$ 。（利用 V，第 157 页，习题 11 a)。）

b) 对于每个 $s \in H$ ，令 $\begin{pmatrix} a_{s} & b_{s} \\ c_{s} & d_{s} \end{pmatrix}$ 为它在 $GL_{2}(K)$ 中的一个代表元，并且令 $H_{0}$ 为 H 中由满足 $c_{s} = 0$ 的那些 s 组成的子群；设 $h_{0} = CardH_{0}$ 并令 $R^{H}(T) = S_{h_{0}}(T)$ 。证明 $E = K(R^{H}(T))$ 且 $R^{H}(T) = P(T)/Q(T)^{h_{0}}$ ，其中 P 是次数为 h 的多项式，且 $Q(T) = \prod_{s} (c_{s}T + d_{s})$ ，其中 s 遍历陪集 $H_{0}s$ （异于 $H_{0}$ 的）的一个代表系；因此 Q 的次数为 $(h/h_{0}) - 1$ .

c) 假设 $K^{*}$ 包含一个有限阶 n 的子群 $\mu_{n}$ 。设 $C_{n}$ 为（在 $PGL_{2}(K)$ 中的）$GL_{2}(K)$ 的由矩阵 $\begin{pmatrix} a & 0 \\ 0 & 1 \end{pmatrix}, a \in \mu_{n}$ 组成的子群的像。则 $C_{n}(X) = X^{n} - T^{n}$ 且 $R^{C_{n}}(T) = (-1)^{n+1}T^{n}$ .

d) 设 $w$ 为 $\mathrm{PGL}_2(\mathbf{K})$ 中由矩阵 $\begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}$ 表示的元素。则 $w^2 = 1$ ，且 $wsw^{-1} = s^{-1}$ （若 $s$ 由一个对角矩阵表示）。子群 $\mathrm{D}_n$ （ $\mathrm{PGL}_2(\mathbf{K})$ 的、由 $\mathrm{C}_n$ 与 $w$ 生成的）因此是 $2n$ 阶的。我们有 $\mathrm{D}_n(\mathbf{X}) = (\mathbf{X}^n - \mathrm{T}^n)\left(\mathbf{X}^n - \left(\frac{1}{\mathrm{T}}\right)^n\right) = \mathbf{X}^{2n} + (-1)\mathbf{R}^{\mathrm{D}_n(\mathrm{T})} + 1$ ，其中 $\mathbf{R}^{\mathrm{D}_n(\mathrm{T})} = -((-T)^n + (-T)^{-n})$ .

e) 设 S 为 $\mathrm{PGL}_2(\mathbf{K})$ 中由矩阵 $\left( \begin{array}{cc}0 & -1\\ 1 & 1 \end{array} \right)$ 的像生成的 3 阶群。我们有 $S(X) = (X - T)\left(X - \frac{1}{1 - T}\right)\left(X - \frac{T - 1}{T}\right)$ 且 $R^s (T) = \frac{T^3 - 3T + 1}{T^2 - 1}$ .

f) 设 K 是一个含有 q 个元素的有限域。令 U 为（在 $\mathrm{PGL}_{2}(\mathbf{K})$ 中的）由所有矩阵 $\begin{pmatrix}1 & 0 \\ b & 1\end{pmatrix}$ , $b \in K$ 构成的群的像。则

$$
\mathrm{U} (\mathrm{X}) = (\mathrm{X} - \mathrm{T}) ^ {q} - (\mathrm{X} - \mathrm{T}) = \mathrm{X} ^ {q} - \mathrm{X} - (\mathrm{T} ^ {q} - \mathrm{T}) \quad \text { and } \quad \mathrm{R} ^ {\mathrm{U}} (\mathrm{T}) = \mathrm{T} ^ {q} - \mathrm{T}.
$$

设 B 是由 $C_{q-1}$ 与 U 生成的群；其阶为 $q(q-1)$ 。我们有

$$
\mathrm{B} (\mathrm{X}) = \left(\mathrm{X} ^ {q} - \mathrm{X}\right) ^ {q - 1} - \left(\mathrm{T} ^ {q} - \mathrm{T}\right) ^ {q - 1} \quad \text { and } \quad \mathrm{R} ^ {\mathrm{H}} (\mathrm{T}) = \left(\mathrm{T} ^ {q} - \mathrm{T}\right) ^ {q - 1}.
$$

## 解答

按通常矩阵乘法，$f\mapsto f(s(T))$ 给出右作用（反同态）；用 $s^{-1}$ 代换可改成左作用，群像和各轨道均相同。以下以通常的 Möbius 复合写代表元。

**(a)** 有限群不动域定理给出 $[K(T):E]=h$。轨道中 $h$ 个元素互异，所以轨道多项式正是极小多项式。各 $S_i$ 是不变元。在各分式的共同分母下，每项的分子与分母次数都至多为 $h$，因为由 $h$ 个至多一次的因子组成。若 $S_i=P/Q$ 非恒定，则 $[K(T):K(S_i)]=\max(\deg P,\deg Q)$，其中 $P,Q$ 约去公因子；可用 $P(Z)-S_iQ(Z)$ 的原始线性不定元论证得到此公式。因此该次数至多 $h$，而 $K(S_i)\subseteq E$ 又使其至少 $h$，所以相等且 $E=K(S_i)$。

**(b)** 变换的极点为 $s^{-1}(\infty)$，同一极点恰对应同一个左陪集 $H_0s$。每个非平凡陪集给出共同的线性分母（差非零常数倍），$h_0$ 次相乘就是所列的 $Q^{h_0}$。只在取到整个 $H_0$ 这个 $h_0$ 项子集时，其乘积在无穷远有 $h_0$ 阶极点。其余子集至多含 $h_0-1$ 个仿射变换，非仿射变换在无穷远有限，故不可能消去首项。于是 $S_{h_0}$ 非恒定且无穷远极点阶正好 $h_0$，其共同分母表达式的分子次数为 $h-h_0+h_0=h$。若可消去非恒定因子，(a) 的次数结论会被破坏，故确得所述形式。

**(c)** 轨道为 $\{\zeta T:\zeta\in\mu_n\}$，故多项式为 $X^n-T^n$。此时 $h_0=n$，比较常数项得 $R^{C_n}=(-1)^{n+1}T^n$。

**(d)** 反演 $w$ 共轭每个伸缩为其逆，且自己不属于伸缩群，故群阶 $2n$。轨道为两组 $\zeta T,\zeta/T$，得到
$$
D_n(X)=X^{2n}-(T^n+T^{-n})X^n+1.
$$
题面最后的多项式漏了 $X^n$ 和其符号。$h_0=n$，所以 $R^{D_n}=(-1)^{n+1}(T^n+T^{-n})$，这与题中对 $R^{D_n}$ 的表达一致。

**(e)** 按印出的矩阵，实际轨道是 $T,-1/(T+1),-(T+1)/T$，故轨道多项式取相应三个一次因子。$h_0=1$，所以
$$
R^S=T-\frac1{T+1}-\frac{T+1}{T}
=\frac{T^3-3T-1}{T(T+1)}.
$$
题中所列的另三个根则属于由 $1/(1-T)$ 生成的共轭群（通过 $T\mapsto -T$）。在那个坐标下，三根的和为 $(T^3-3T+1)/(T(T-1))$，而非分母 $T^2-1$。

**(f)** 题中写出的 $U(X)$ 对应上三角平移 $T\mapsto T+b$。对该群，利用 $\prod_{b\in K}(Z-b)=Z^q-Z$ 得
$U(X)=X^q-X-(T^q-T)$，从常数项得 $R^U=T^q-T$（特征二时符号无区别）。仿射群的轨道为 $aT+b$，其中 $a\ne0$，故先对 $b$ 连乘，再对 $a$ 连乘，得到题给的 $B(X)$，阶为 $q(q-1)$。其 $h_0=q(q-1)$，严格按基本对称函数的定义 $R^B=-(T^q-T)^{q-1}$，改变全局非零符号不影响生成域。

若按印出的下三角矩阵，取 $W=T^{-1}$ 即将其共轭为上述平移群；加入伸缩后同样得到阶为 $q(q-1)$ 的仿射群作用于 $W$。对原坐标 $T$，从对应 $W$ 的轨道多项式将根逐个取倒数，得到
$$
U_T(X)=X^q+\frac{X^{q-1}-1}{W^q-W},\qquad
B_T(X)=X^{q(q-1)}-\frac{(1-X^{q-1})^{q-1}}{(W^q-W)^{q-1}}.
$$
两群中固定 $T=\infty$ 的元素数分别为 $1,q-1$，故相应的 $R$ 为 $-1/(W^q-W)$、$-1/(W^q-W)^{q-1}$。它们分别生成相应不动域。

---
