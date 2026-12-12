## 题面

**第 23 题**

设 B 是 Krull 整环，E 是其分式域，$\Delta$ 是 E 的一个导子，满足 $\Delta(\mathbf{B}) \subset \mathbf{B}$，K 是 E 中 $\Delta$ 的核所成的子域，A 是 Krull 整环 $B \cap K$；假设 K 的特征为 p > 0；则 $E^{p} \subset K$ 且 $B^{p} \subset A$，因此 B 是 A 在 E 中的整闭包，且典范同态 $\vec{i}: C(A) \to C(B)$ 有定义（$\S 1$，第 10 节）。记 U 为 B 的可逆元素群。

**(a)** 若  满足  是  中某个除子的典范像，证明 （注意，对  的每个高度为 1 的素理想 ，存在 ，使得 ，并注意  在  下不变）。令  为  的加法子群，由属于  的 （“对数导数”）组成（对于  或 ，这两者等价，且 ），并令  为  的子群，由 （其中 ）组成。证明：对于每个 ，若 d 的像是  中的主除子，则对所有满足  的 b， 在模  下的类只取决于 d 在  中的类，并导出从  到  的典范单射同态 。
$b \in \mathbf{E}$若  满足$\mathrm{div}_{\mathbf{B}}(b)$  是  中某个除子的典范像$\mathbf{D}(\mathbf{A})$，证明 $\Delta b / b \in \mathbf{B}$（注意，对  的每个高度$\mathfrak{P}$为 $\mathbf{B}$1 的素理想 ，存$b' \in \mathbf{K}$在 ，使$v_{\mathfrak{P}}(b) = v_{\mathfrak{P}}(b')$得 ，并注意$\mathbf{B}_{\mathfrak{P}}$  在  下不$\Delta$变）。$\mathbf{L}$令  为  的加法子$\mathbf{B}$群，由属于  $\Delta b / b$的 （“对数导数”）组成（对于 $\mathbf{B}$ 或$b \in \mathbf{E}$ ，$b \in \mathbf{B}$这两者等价，且 ），并令$b \neq 0$  为$\mathbf{L}'$  的子群，由$\mathbf{L}$ （其中 ）组$\Delta u / u$成。证$u \in \mathbf{U}$明：对于每个 ，若 d$d \in \mathbf{D}(\mathbf{A})$ 的像是  中的主$d$除子，则对所有满足$\mathbf{D}(\mathbf{B})$  的 b， $\mathbf{L}'$在$\Delta b / b$模  $b$下的类只$i(d) = \mathrm{div}_{\mathbf{B}}(b)$取决于 d 在  中的$d$类$\mathbf{C}(\mathbf{A})$，并导出从  到  的典范单射$\phi$同态$\operatorname{Ker}(\bar{i})$ $\mathbf{L} / \mathbf{L}'$。

**(b)** 证明：若$\Delta(B)$  不包含于 B 的任何$B$高度为 1 $[E: K] = p$的$\phi$素理想，且 ，则  是双射。（化为$b \in E$证明：若 $\Delta b / b \in B$ 满$\mathfrak{P}$足 ，且  是$B$ B 的高度为 $v_{\mathfrak{P}}(b)$1 的素理想，使$p$得  $e(\mathfrak{P} / \mathfrak{p}) = 1$不是 $\mathfrak{p} = \mathfrak{P} \cap A$p 的倍数，则 ，其中 ；为此，由假$t$设推出：若 t$B_{\mathfrak{P}}$ 是 $\Delta t / t \in B_{\mathfrak{P}}$ 的一致$\mathfrak{P}B_{\mathfrak{P}}$化元，则 ，从$\Delta$而  在$\Delta$  下不变，因而  通过取商在剩余域$\overline{\Delta}$  上定义一个导$k = B_{\mathfrak{P}} / \mathfrak{P}B_{\mathfrak{P}}$子；证明 $\overline{\Delta} \neq 0$，并推出 。$f(\mathfrak{P} / \mathfrak{p}) = p$)

**(c)** $k$设 k 是特征 2 的域，B 是多项$k[\mathbf{X}, \mathbf{Y}, \mathbf{Z}]$式环$\Delta$ ， 是  $\mathbf{E} = k(\mathbf{X}, \mathbf{Y}, \mathbf{Z})$的导子$\Delta(\mathbf{X}) = \mathbf{Y}^4$，$\Delta(\mathbf{Y}) = \mathbf{X}^2$满$\Delta(\mathbf{Z}) = \mathbf{XYZ}$足 、、；$\mathbf{K}$域  是 $\Delta$ 的核，$[\mathbf{E} : \mathbf{K}] = 4$并满足$\Delta(\mathbf{Z}) / \mathbf{Z} \in \mathbf{B}$ 。于是 $\mathrm{div}_{\mathbf{B}}(\mathbf{Z})$，但证明  不是  中某个除子$\mathrm{D}(\mathbf{A})$的典范像。（反证，假设对于 、，$e(\mathfrak{P} / \mathfrak{p}) = 1$有$\mathfrak{P} = \mathbf{B}\mathbf{Z}$ $\mathfrak{p} = \mathfrak{P} \cap \mathbf{A}$；那么  中会有 $\mathbf{A}$ 的一致化元$\mathrm{B}_{\mathfrak{P}}$，它必为  的形式$a(\mathbf{X}, \mathbf{Y}, \mathbf{Z})\mathbf{Z}$，其$b = a(\mathbf{X}, \mathbf{Y}, 0) \neq 0$中 ；推出$\Delta b / b = -\mathbf{X}\mathbf{Y}$ ，并通过计算  得到矛盾。$\Delta(-\mathbf{X}\mathbf{Y})$）

## 解答

**(a)** 在纯不可分整扩张 $A\subset B$ 中，每个素理想上方恰有一个素理想，因为元素的 $p$ 次方属于 $A$。对任一高度一素理想 $\mathfrak P$，记 $\mathfrak p=\mathfrak P\cap A$，则 $v_{\mathfrak P}$ 在 $K^\times$ 上的值群为 $e(\mathfrak P/\mathfrak p)\mathbf Z$。若 $\operatorname{div}_B(b)$ 来自 $A$ 的除子，取 $b'\in K^\times$ 与 $b$ 在 $\mathfrak P$ 处有同一赋值。$b/b'$ 是 $B_{\mathfrak P}$ 的单位，该局部环由商法则可知被 $\Delta$ 保持，故
$$
\frac{\Delta b}{b}=\frac{\Delta(b/b')}{b/b'}\in B_{\mathfrak P}.
$$
对所有 $\mathfrak P$ 相交，得 $\Delta b/b\in B$。任意 $b=u/v\in E^\times$ 也可替为 $bv^p\in B$ 而不改变对数导数。

若 $\operatorname{div}_B(b)$ 固定，换另一个 $b$ 只相差 $B$ 的单位，所以对数导数的类模 $L'$ 不变。在 $A$ 中改变原除子一个主除子，则 $b$ 只需乘以 $K^\times$ 元素，不改导数。乘积的对数导数相加，故得到同态。若像为零，则有 $u\in B^\times$ 使 $\Delta(b/u)=0$，即 $b/u\in K^\times$。$A$ 的除子向 $B$ 的除子映射是单射（每个素除子乘其正分歧指数），故原除子主，证明 $\phi$ 单射。

**(b)** 假设 $\Delta b/b\in B$。对 $\mathfrak P$，若 $v_{\mathfrak P}(b)=n$ 不被 $p$ 整除，写 $b=t^n u$，$t$ 为一致化元、$u$ 为局部单位。由 $\Delta b/b=n\Delta t/t+\Delta u/u$，得到 $\Delta t/t\in B_{\mathfrak P}$。因而局部极大理想在 $\Delta$ 下稳定，$\Delta$ 诱导剩余域上的导数。这个导数非零，因为存在 $g\in B$ 使 $\Delta g\notin\mathfrak P$。它在 $\kappa(\mathfrak p)$ 上为零，故剩余扩张非平凡，且为纯不可分指数一扩张，剩余次数至少 $p$。由 $ef\le [E:K]=p$，知 $e=1$。对于 $n$ 被 $p$ 整除的情况，$e$ 只能是 $1$ 或 $p$，所以同样 $e\mid n$。因此 $\operatorname{div}_B(b)$ 总来自 $A$，得到满射。

**(c)** 在特征 $2$ 时 $\Delta^2$ 也是导数，且
$$
\Delta^2(X)=\Delta^2(Y)=0,\qquad
\Delta^2(Z)=(Y^5+X^3+X^2Y^2)Z.
$$
故其核为 $E_0=k(X,Y,Z^2)$，并且 $[E:E_0]=2$。$\Delta$ 在 $E_0$ 上非零且平方为零。选 $u\in E_0$ 使 $\Delta u\ne0$，则对任何 $a\in E_0$，$\Delta a/\Delta u$ 和 $a-u\Delta a/\Delta u$ 都在 $K$ 中，所以 $[E_0:K]=2$，得 $[E:K]=4$。

现 $\Delta Z/Z=XY\in B$。若 $\operatorname{div}_B(Z)$ 来自 $A$，则在 $\mathfrak P=(Z)$ 的分歧指数必为 $1$，于是存在 $A$ 中的元素 $Za(X,Y,Z)$ 在 $\mathfrak P$ 处赋值为 $1$，其中 $b=a(X,Y,0)\ne0$。由 $\Delta(Za)=0$ 并模 $Z$，得到 $\Delta b=(XY)b$。但 $\Delta^2 b=0$，而再次求导给出 $\Delta^2 b=(Y^5+X^3+X^2Y^2)b\ne0$，矛盾。

---
