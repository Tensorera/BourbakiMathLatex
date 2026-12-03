## 题面

¶ 设 A 是一个域，B 是 A 上有限秩的代数，具有单位元。

a) 要使 B 是弗罗贝尼乌斯代数，必须且只需存在 B 到 A 中的弗罗贝尼乌斯同态（习题 2）。（利用上文的习题 2 c) 与 e)，以及第 VIII 章 § 13 习题 6 b)。）

b) 设 $\varphi$ 是 B 到 A 中的弗罗贝尼乌斯同态；于是 B 上的每个 A-线性型都可以以唯一方式写成 $x \to \varphi(b'x)$（相应地 $x \to \varphi(xb'')$），其中 $b'$ 与 $b''$ 属于 B；要使此型是弗罗贝尼乌斯同态，必须且只需 $b'$（相应地 $b''$）在 B 中可逆。

c) 对每个 $x \in B$，设 $x^{\sigma}$ 是满足 $\varphi(xy) = \varphi(yx^{\sigma})$（对一切 $y \in B$）的唯一元素（参见 b)）。证明 $x \to x^{\sigma}$ 是 B 的一个 A-自同构。若 $\sigma$ 是 B 的内自同构，则称弗罗贝尼乌斯代数 B 是对称的；此时存在 B 到 A 中的一个弗罗贝尼乌斯同态，使 $\sigma$ 为恒等（参见 b)）。这等价于说 (B, B)-双模 B 与 $^{s}B^{*} = ^{d}B^{*}$（记作 B\*）同构（习题 2 c)）。

d) 设 E 是有限长度的左 B-模，E' 是它的对偶，E'\* 是把 E' 视为 A 上向量空间时的对偶；对 $x' \in \mathrm{E}', x'' \in \mathrm{E}*$，$b \in \mathrm{B}$，令 $\langle x', bx'' \rangle = \langle x'b, x'' \rangle$，便给 E'\* 配备了一个左 B-模结构（第 III 章，第 2 版，附录 II，第 7 小节）。对每个 $x \in \mathrm{E}$，设 $f_{\mathrm{E}}(x)$（或简记 $f(x)$）为 E'\* 中满足 $\langle x', f(x) \rangle = \varphi(\langle x, x' \rangle)$（对一切 $x' \in \mathrm{E}'$）的元素；证明 $f$ 是关于自同构 $\sigma$ 的半线性双射，从左 B-模 E 映到左 B-模 E'\* 上（利用第 VIII 章 § 4 习题 10）。对 $\mathrm{E} = \mathrm{B}_s$，有（用习题 2 b) 的记号）$d_{\Phi}(x^{\sigma}) = f_{\mathrm{B}_s}(x)$，对一切 $x \in \mathrm{B}$。

## 解答

以下 $B^\vee=\operatorname{Hom}_A(B,A)$ 是域上的线性对偶。

**a)** 若存在 Frobenius 同态 $\varphi$，习题 2 给出左 $B$-模同构 $B\simeq B^\vee$，且 $B$ 自内射。对任一简单左或右 $B$-模 $S$，通过将 $B$-对偶中的函数与 $\varphi$ 复合，可将其识别为 $S$ 的 $A$-线性对偶。以左模为例，任一 $A$-线性型 $h$ 使 $s\mapsto [x\mapsto h(xs)]$ 成为到 $B^\vee$ 的 $B$-线性映射，再用 $B\simeq B^\vee$ 得到唯一的 $B$-线性函数；右侧同理。因此 $S$ 及其 $B$-对偶的 $A$-维数相同。两者的自同态体反同构（第 VIII 章 §3 习题 7），故除以相同的自同态体维数得到相等余长度。于是 $B$ 为 Frobenius 代数。

反过来，若 $B$ 为 Frobenius 代数，则对每个简单左模 $S$，$\operatorname{Hom}_B(S,B)$ 的 $A$-维数等于 $\dim_A S$（第 VIII 章 §3 习题 9）。而 $\operatorname{Hom}_B(S,B^\vee)\simeq\operatorname{Hom}_A(S,A)$ 也有该维数，由刚才的伴随计算可知。因此 $B$ 与 $B^\vee$ 的左底座中各简单模的重数相同。$B^\vee$ 为内射左模，因为 $\operatorname{Hom}_B(-,B^\vee)\simeq\operatorname{Hom}_A(-,A)$ 是正合的。将 $B$ 的底座同构到 $B^\vee$ 的底座并延拓为 $B\to B^\vee$，该映射单射，因为任何非零核都会含简单子模。两边 $A$-维数相同，故为同构。对域的中心嵌入应用习题 2 c)，得到 Frobenius 同态。

**b)** 两种表示的存在与唯一性分别来自配对的左右伴随同构。比如 $\psi(x)=\varphi(b'x)$ 时，$\psi(xy)$ 的左伴随是原左伴随与左乘 $b'$ 的复合。所以非退化要求左乘 $b'$ 单射；在有限维代数中这等价于 $b'$ 可逆（满射给一个右逆，单射再给左逆）。若 $b'$ 可逆，组合的两侧都非退化。右乘版本同理。

**c)** 由两侧伴随同构，$\sigma$ 为 $A$-线性双射，且 $\sigma(1)=1$。有
$$
\varphi(xx'y)=\varphi(x'y\sigma(x))=\varphi(y\sigma(x)\sigma(x'))
$$
对所有 $y$ 成立，故 $\sigma(xx')=\sigma(x)\sigma(x')$。若以 $\varphi_u(x)=\varphi(xu)$（$u$ 可逆）替换 $\varphi$，由同一等式得 $\sigma_u(x)=u\sigma(x)u^{-1}$。所以 $\sigma$ 为内自同构恰允许将它变成恒等，此时 $\varphi(xy)=\varphi(yx)$。

这样的 $\varphi$ 给出双模同构 $b\mapsto[x\mapsto\varphi(xb)]$：左线性如习题 2 b)，右线性来自 $\varphi(xbc)=\varphi(cxb)$。反过来若有双模同构，取 $1$ 的像 $\varphi$，左右同时生成给出 $\varphi(xb)=\varphi(bx)$，且由 b) 或习题 2 c)，它是 Frobenius 同态。故等价。

**d)** 令 $g\in E'=\operatorname{Hom}_B(E,B)$，则 $f(x)(g)=\varphi(g(x))$，并且
$$
f(bx)(g)=\varphi(b\,g(x))=\varphi(g(x)\sigma(b))=(\sigma(b)f(x))(g).
$$
故 $f$ 为 $\sigma$-半线性。与 $\varphi$ 复合给出 $E'\simeq E^\vee$，正如 a) 的伴随论证。$E$ 有限长度所以有限生成，从而有限 $A$-维。因此取 $A$-对偶再用求值 $E\simeq E^{\vee\vee}$，便得到 $f$ 为双射。若 $E=B_s$，把 $g$ 写成右乘 $y$，则 $f(x)(g)=\varphi(xy)=\varphi(y\sigma(x))$，正是 $d_\Phi(\sigma(x))$。

---
