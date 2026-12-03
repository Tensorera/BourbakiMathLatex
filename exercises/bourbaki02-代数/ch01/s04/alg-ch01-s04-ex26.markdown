## 题面

¶ 设 G, G' 是两个群， $f: G \to G'$ 是一个映射，使得对 G 的任意两个元素 $x, y$ ， $f(xy) = f(x)f(y)$ 或 $f(xy) = f(y)f(x)$ 。我们打算证明： $f$ 是 G 到 G' 中的一个同态，或是 G 到反群 G'0 中的一个同态（换言之，或者 $f(xy) = f(x)f(y)$ 对每个有序对 $(x, y)$ 成立，或者 $f(xy) = f(y)f(x)$ 对每个有序对 $(x, y)$ 成立）。

(a) 证明集合 $N = f(e')$ （ $e'$ 是 $G'$ 的单位元）是 G 的一个正规子群，并且 f 通过 $G \xrightarrow{p} G/N \xrightarrow{g} G'$ 分解，其中 g 是单射。因此可以只考虑 f 为单射的情形，下文中将始终作此假定。

(b) 证明：如果 $xy = yx$ 那么 $f(x)f(y) = f(y)f(x)$ （考虑 $f(x^2y)$ 和 $f(x^2y^2)$ ，以多种方式表达它们）。

(c) 证明：如果 $f(xy) = f(x)f(y)$ 那么 $f(yx) = f(y)f(x)$ 。（借助 (b) 证明，可以只考虑 $xy \neq yx$ 的情形。）

(d) 证明 $f(xyx) = \hat{f}(x)f(y)f(x)$ 。（依 $xy = yx$ 或 $xy \neq yx$ 而使用 (a) 或 (b)；在第二种情形，考虑 $f(x^2y)$ 与 $f(yx^2)$ 。）

(e) 设 A 为这样的 $x \in G$ 所成的集合：$f(xy) = f(x)f(y)$ 对所有 $y \in G$ 成立；设 B 为这样的 $x \in G$ 所成的集合：$f(xy) = f(y)f(x)$ 对所有 $y \in G$ 成立。证明 $A \neq G$ 、 $B \neq G$ 与 $A \cup B = G$ 是不可能的情形。（根据 (b)，此时将存在 A 中的 $x, y$ ，使得 $f(xy) = f(x)f(y) \neq f(y)f(x)$ ，以及 B 中的 $u, v$ ，使得 $f(uv) = f(v)f(u) \neq f(u)f(v)$ 。依次考虑 $xu \in A$ 、 $xu \in B$ 两种可能性，由此推出矛盾；第一种情形考虑 $f(xuv)$ ，第二种情形考虑 $f(yxu)$ 。）

证明的其余部分在于用归谬法证明 $\mathbf{A} \cup \mathbf{B} \neq \mathbf{G}$ 是不可能的。若 $\mathbf{A} \cup \mathbf{B} \neq \mathbf{G}$ ，则存在 $a, b, c$ （属于 $\mathbf{G}$ ），使得

$$
f (a b) = f (a) f (b) \neq f (b) f (a) \quad \text { and } \quad f (a c) = f (c) f (a) \neq f (a) f (c).
$$

(f) 证明 $f(c)f(a)f(b) = f(b)f(a)f(c)$ 。（依 $bc \neq cb$ 或 $bc = cb$ 分两种情形考虑。第一种情形考虑 $f(bac)$ ；第二种情形利用 (b) 与 (c)，并考虑 $f(abc), f(bca)$ 与 $f(bac)$ 。）

(g) 考虑 $f(abac)$ 并得出矛盾。

## 解答

**(a)** 由 $f(e)^2=f(e)$ 得 $f(e)=e'$，再将假设用于 $xx^{-1}$ 得 $f(x^{-1})=f(x)^{-1}$。因此 $N=f^{-1}(\{e'\})$ 是子群。对 $n\in N$，$f(xn)=f(x)$，进而 $f(xnx^{-1})=e'$，故 $N$ 正规。又有
$$
f(x)=f(y)\quad\Longleftrightarrow\quad f(x^{-1}y)=e',
$$
因为后一个像是 $f(x)^{-1}f(y)$ 或 $f(y)f(x)^{-1}$。故 $f$ 通过 $G/N$ 分解为具有同一二择性质的单射。下文使用这个单射，记 $X=f(x),Y=f(y)$。

**(b)** 若 $xy=yx$，可交换 $x,y$ 以设 $f(xy)=XY$。若 $X,Y$ 不交换，比较 $x(xy)$ 与 $x^2y$ 得
$$
f(x^2y)\in\{X^2Y,XYX\}\cap\{X^2Y,YX^2\}=\{X^2Y\}.
$$
于是 $f(x^2y^2)\in\{X^2Y^2,YX^2Y\}$，但它也是 $f((xy)^2)=XYXY$。与任一候选相等都迫使 $X,Y$ 交换，矛盾。反过来，若 $X,Y$ 交换，则 $f(xy)=f(yx)$，由单射性可得 $xy=yx$。

**(c)** 若 $xy=yx$，由 (b) 即得。否则 $f(yx)$ 不可能取与 $f(xy)$ 相同的乘积，因此当 $f(xy)=XY$ 时必有 $f(yx)=YX$。同样，选择反序乘积时，交换 $x,y$ 后也取反序乘积。

**(d)** 若 $xy=yx$，两个像交换，直接得到 $f(xyx)=XYX$。否则可在反群中计算以设 $f(xy)=XY$。由 (c) 得 $f(yx)=YX$，所以比较 $x(yx)$ 与 $(xy)x$ 得
$$
f(xyx)\in\{XYX,YX^2\}\cap\{XYX,X^2Y\}.
$$
若取值不是 $XYX$，必有 $f(xyx)=YX^2=X^2Y$。而 $f(x^2y)$ 也只能是这个公共值，单射性迫使 $xyx=x^2y$，矛盾。故公式成立，其中题面的 $\hat f(x)$ 读作 $f(x)$。

**(e)** $A$、$B$ 都是子群。以 $A$ 为例，若 $x,z\in A$，则
$f((xz)y)=f(x)f(zy)=f(x)f(z)f(y)=f(xz)f(y)$。
由 $f(y)=f(x)f(x^{-1}y)$ 又得到 $x^{-1}\in A$。对 $B$ 在反群中重复即可。两个真子群的并不能为全群。若 $x\in A\setminus B$、$u\in B\setminus A$，则 $xu$ 属于其中任一子群都会迫使另一个因子也属于该子群，矛盾。

**(f)** 假定 $A,B$ 都不等于 $G$。由 (e) 可取 $a\notin A\cup B$，继而取 $b,c$ 满足题中的两条严格不等式。记 $P=f(a),Q=f(b),R=f(c)$，则 $PQ\ne QP$、$PR\ne RP$，并由 (c) 得 $f(ba)=QP$、$f(ca)=PR$。

当 $bc\ne cb$ 时，$QR\ne RQ$。用 $(ba)c$ 与 $b(ac)$ 计算 $f(bac)$，候选值分别为 $\{QPR,RQP\}$ 与 $\{QRP,RPQ\}$。$RQP$ 与后一集合的任一值相等会分别迫使 $RQ=QR$ 或 $QP=PQ$。而 $QPR\ne QRP$，故 $QPR=RPQ$。

当 $bc=cb$ 时，$QR=RQ$。用 $a(bc)$ 与 $(ab)c$ 计算 $f(abc)$，候选值分别为 $\{PQR,QRP\}$ 与 $\{PQR,RPQ\}$。由于 $QRP=RPQ$ 会迫使 $QP=PQ$，故 $f(abc)=PQR$。再用 $(bc)a$ 与 $b(ca)$ 得
$$
f(bca)\in\{QRP,PQR\}\cap\{QPR,PRQ\}=\{PQR\},
$$
因为 $QRP\ne QPR$ 且 $PRQ=PQR$。另一方面，对 $(a,bc)$ 用 (c) 得 $f(bca)=QRP$。因 $bac\ne bca$，所以 $f(bac)\ne QRP=RQP$。它在前面的两个候选集合中，故 $f(bac)=QPR=RPQ$。

**(g)** 由 (d)，将 $abac$ 看作 $(aba)c$，其像属于 $\{PQPR,RPQP\}$。看作 $(ab)(ac)$ 时，其像属于 $\{PQRP,RPPQ\}$。$PQPR=PQRP$ 会推出 $PR=RP$，而 $RPQP=RPPQ$ 会推出 $QP=PQ$。余下两种比较用 (f)：$PQPR=PRPQ$，故 $PQPR=RPPQ$ 会推出 $PR=RP$；$RPQP=QPRP$，故 $RPQP=PQRP$ 会推出 $QP=PQ$。所有可能均矛盾。因此 $A=G$ 或 $B=G$，分别给出同态或反同态，和 (a) 中的商映射复合仍有相同性质。

第 (f)–(g) 问的乘积次序核对参考了 [W. R. Scott, Half-Homomorphisms of Groups](https://doi.org/10.1090/S0002-9939-1957-0095890-3)。

---
