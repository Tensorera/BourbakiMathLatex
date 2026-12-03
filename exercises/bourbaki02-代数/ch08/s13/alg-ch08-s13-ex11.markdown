## 题面

a) 设 f 是 $\mathrm{C}^{2}(\mathrm{A},\mathrm{P})$ 的一个元素（VIII, 第 239 页）。证明我们在 K-模 $A \oplus P$ 上通过令 $(a,x)(a',x') = (aa',ax' + xa' + f(a,a'))$ 来定义一个代数结构。典范单射 $i: P \to A \oplus P$ 与典范满射 $p: A \oplus P \to A$ 是环同态，且三元组 $(\mathrm{A} \oplus \mathrm{P}, i, p)$ 是 A 的一个经 P 的扩张（注意我们有 $f(a,1) = af(1,1)$ 与 $f(1,a) = f(1,1)a$（对每个 $a \in A$））。

b) 证明这个扩张的同构类只依赖于 f 在 $\mathrm{H}^{2}(\mathrm{A},\mathrm{P})$ 中的类。于是 a) 中的构造定义了一个从 $\mathrm{H}^{2}(\mathrm{A},\mathrm{P})$ 到 $\mathrm{Ex}_{\mathrm{K}}(\mathrm{A},\mathrm{P})$ 的由作为 K-模的扩张为平凡的 A 的经 P 的扩张组成的 K-子模上的 K-模同构。

c) 假设环 A 是交换的；用 $\mathrm{C}^{2}(\mathrm{A},\mathrm{P})^{s}$ 表示 $\mathrm{C}^{2}(\mathrm{A},\mathrm{P})$ 的由满足 $f(x,y)=f(y,x)$（对 A 中所有 x, y）的元素 f 组成的 K-子模，并用 $\mathrm{H}^{2}(\mathrm{A},\mathrm{P})^{s}$ 表示 $\mathrm{C}^{2}(\mathrm{A},\mathrm{P})^{s}$ 在 $\mathrm{H}^{2}(\mathrm{A},\mathrm{P})$ 中的象。证明 b) 中的同构诱导一个从 $\mathrm{H}^{2}(\mathrm{A},\mathrm{P})^{s}$ 到 $\mathrm{Ex}_{\mathrm{K}}^{c}(\mathrm{A},\mathrm{P})$ 的由作为 K-模的扩张为平凡的交换的 A 的经 P 的扩张组成的 K-子模的同构。

## 解答

**(a)** 所给乘法由 $K$ 双线性产生。比较三个乘积的括号，只有 $P$ 坐标的差可能非零，且正是 Hochschild 微分
$$
(\delta f)(a,b,c)=a f(b,c)-f(ab,c)+f(a,bc)-f(a,b)c.
$$
因此须取 $f$ 为 $2$-余循环，即 $\delta f=0$。若 $C^2(A,P)$ 是全体 $2$-余链，原题的「任取」应限制到 $\ker\delta$。此时代入 $1$ 可得 $f(a,1)=af(1,1)$、$f(1,a)=f(1,1)a$，故乘法的单位是 $(1,-f(1,1))$。典范投影 $p$ 保单位。$i$ 将零乘法的伪环 $P$ 嵌为平方为零的核，且左右作用符合要求，因此得到经 $P$ 的扩张。

**(b)** 设 $B_f,B_g$ 分别由两个余循环给出。保持典范核与商的线性同构一定形如 $\Phi(a,x)=(a,x+h(a))$，其中 $h:A\to P$ 为 $K$ 线性的。计算 $\Phi$ 的乘法条件，得到
$$
f(a,b)-g(a,b)=a h(b)-h(ab)+h(a)b=(\delta h)(a,b).
$$
所以扩张同构当且仅当两个余循环代表同一个 $H^2$ 类。

反过来，若一个扩张作为 $K$ 模分裂，取 $K$ 线性截面 $s:A\to B$。在 $B=s(A)\oplus i(P)$ 下，令 $i(f(a,b))=s(a)s(b)-s(ab)$。结合律给出 $\delta f=0$，且原乘法恰为 (a) 的形式。更换线性截面只改变一个余边界。Baer 和在两侧用截面的配对作截面，其核坐标相加，因而对应于两个 $f$ 相加；标量融合和则使核坐标乘以标量。于是构造是到题述 $K$ 子模的同构。

**(c)** 这里须如上一题 (h) 取对称双模 $P$。在 $A$ 交换且 $P$ 的两侧作用相同时，比较 $(a,x)(b,y)$ 与 $(b,y)(a,x)$，可知代数交换当且仅当 $f(a,b)=f(b,a)$。对称的 $2$-余循环在 $H^2$ 中的像，因而在 (b) 的同构下正好对应于底层 $K$ 模分裂的交换扩张。若 $C^2(A,P)^s$ 表示全体对称余链，只能将其中的余循环送入 $H^2$。

---
