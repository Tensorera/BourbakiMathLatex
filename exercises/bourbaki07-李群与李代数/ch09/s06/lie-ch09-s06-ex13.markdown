## 题面

**第 13 题**

设 $\mathrm{H}$ 是 $\mathrm{G}$ 的一个闭子群；置 $\mathrm{X} = \mathrm{G} / \mathrm{H}$，$n = \dim \mathrm{X}$。证明下列条件等价：

**(i)** 在 X 上存在一个 2-形式 $\omega$，使得 $d\omega = 0$，且使得交错形式 $\omega_{x}$（$\mathrm{T}_x(\mathrm{X})$ 上的）对所有 $x\in \mathrm{X}$ 都是分离的；

**(ii)** $n$ 是偶数，且存在元素 $\omega$（属于 $\mathrm{H}^2 (\mathrm{G / H})$）使 $\omega^{n / 2}\neq 0$；(iii) $\mathrm{H}$ 是 $\mathbf{G}$ 中一个环面的中心化子；

**(iii)** H 是极大秩的，且在 X 上存在一个 G-不变的复结构；

**(iv)** 在 X 上存在一个复结构 $j$ 与一个 2-形式 $\omega$，使得 $d\omega = 0$，$\omega_{x}(ju,jv) = \omega_{x}(u,v)$，且 $\omega_{x}(u,ju) > 0$（对所有 X 中的 $x$ 以及所有非零的 $u,v$（属于 $\mathrm{T}_x(\mathrm{X})$））（* 换言之，即 $\mathrm{X}_{*}$ 上的一个 Kähler 结构*）；

**(v)** 在 X 上存在满足 (v) 中条件且在 G 下不变的复结构 j 与 2-形式 $\omega$（* 即 $X_{*}$ 上的一个 G-不变 Kähler 结构*）。

（为证明 (ii) $\Longrightarrow$ (iii)，置 $S = C(H)_{0}$ 与 $Z = Z_{G}(S)$；利用习题 12 d)，证明典则映射 $H^{2}(G/Z) \to H^{2}(G/H)$ 是满射，并由此推出 Z = H。(iii) 与 (iv) 的等价性由 §4 的习题 8 得出。为证明 (iii) $\Longrightarrow$ (vi)，在 g/L(H) 上构造一个 H-不变的分离正埃尔米特形式并考察其虚部；利用习题 11 a)。）

## 解答

依原书编号，把六条条件分别记为 (i) 辛形式、(ii) 最高次幂非零、(iii) 环面中央化子、(iv) 极大秩且有不变复结构、(v) Kähler、(vi) 不变 Kähler。原题漏掉了环境群 $G$ 半单这一假设。例如 $G=\mathbb R^2/\mathbb Z^2$、$H=\{1\}$ 时，平坦复环面有不变 Kähler 结构，然而 $H$ 不是任何环面的中央化子，且非极大秩。以下证明半单情形的六条等价，其中只有 (ii) 推出 (iii) 的论证需要该假设。

**(i) $\Rightarrow$ (ii)。** 非退化闭二形式使 $n$ 为偶数，并以 $\omega^{n/2}$ 定向整个商空间。此顶次形式处处为正，且 $G/H$ 紧，故其积分非零，所以上同调类也非零。

**(ii) $\Rightarrow$ (iii)。** 由定理 2，选取给定类的 $G$-不变闭二形式 $\omega$。其顶次幂依题非零，而由不变性及传递性，若在一点为零便处处为零，故 $\omega$ 非退化。把 $\omega$ 沿 $G\to G/H$ 拉回。在左不变复形中它闭，由半单性对应的 $H^2(G)=0$，故为 $-d a$，其中 $a\in\mathfrak g^*$。因 $H^1(G)=0$，这个左不变原始形式唯一；又拉回形式在右 $H$ 作用下不变，故 $a$ 也在 $\operatorname{Ad}(H)$ 下不变。取正定不变内积 $B$，令 $a(u)=B(x,u)$。则 $H$ 中央化 $x$，且基点处二形式由
$$
(\bar u,\bar v)\longmapsto B(x,[u,v])=B([x,u],v)
$$
给出。其在 $\mathfrak g$ 中的核是 $\mathfrak z_{\mathfrak g}(x)$；非退化性说明此核正是 $\mathfrak h$。令 $S=\overline{\exp(\mathbb R x)}$，则 $Z_G(S)$ 连通，且与 $H$ 具有相同李代数并包含 $H$，故 $H=Z_G(S)$。

**(iii) $\Rightarrow$ (vi)。** 取 $x\in\operatorname{Lie}S$ 使其非零根值与 $S$ 上的非平凡根恰好对应，可避开有限个根超平面，从而 $Z_G(x)=Z_G(S)=H$（也可取使一参数子群稠密的 $x$）。令 $\mathfrak m=\mathfrak h^\perp$、$D=\operatorname{ad}x|_{\mathfrak m}$。$D$ 反对称且可逆，并与 $H$ 的作用交换。取
$$
J=D(-D^2)^{-1/2},\qquad \omega(u,v)=B(Du,v).
$$
这些数据不变地延拓到 $G/H$。$J^2=-1$；$J$ 正交并与 $D$ 交换，故 $\omega(Ju,Jv)=\omega(u,v)$，且
$\omega(u,Ju)=B(({-D^2})^{1/2}u,u)>0$ 当 $u\ne0$。$\omega$ 的拉回是 $-dB(x,\cdot)$，故它闭。为验证可积性，复化后 $J$ 的 $-i$ 空间由 $\operatorname{ad}x$ 的特征值为 $i a$ 且 $a<0$ 的根空间构成。把它与零特征空间 $\mathfrak h_{\mathbb C}$ 合起来，对括号封闭，因为特征值相加，零与负之和仍非正；由 §4 习题 8 c) 的不变复结构判据，$J$ 可积。若 $\mathfrak m=0$，这些条件在零维商上直接成立。于是得到 (vi)。

**(vi) $\Rightarrow$ (v) $\Rightarrow$ (i)** 直接来自定义和 $\omega(u,Ju)>0$；**(iii) $\Rightarrow$ (iv)** 也已由上面的构造给出，因为环面中央化子包含一个极大环面。

**(iv) $\Rightarrow$ (iii)。** 把 $G/H$ 的不变复结构提升到有限覆盖 $G/H_0$。$H_0$ 连通且极大秩，故由 §4 习题 8 d)、g)，该结构来自复化群 $G_{\mathbb C}$ 的一个抛物子群 $P$，满足 $G\cap P=H_0$。由于不变复结构原来定义于 $G/H$，对应的 $-i$ 分布在基点受 $H$ 的伴随作用保持，所以 $H$ 正规化 $\operatorname{Lie}P$，继而正规化连通的 $P$。抛物子群等于其正规化子，因此 $H\subset G\cap P=H_0$。于是 $H$ 连通，再由习题 8 d) 得它是一个环面的中央化子。

---
