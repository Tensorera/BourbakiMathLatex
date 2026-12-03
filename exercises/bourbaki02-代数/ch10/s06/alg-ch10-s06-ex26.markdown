## 题面

我们用 $\mathbf{A}^e$ 表示 $k$ -代数 $\mathbf{A} \otimes_k \mathbf{A}^0$ ；每个 $(\mathbf{A}, \mathbf{A})$ -双模自然带有左 $\mathbf{A}^e$ -模结构和右 $\mathbf{A}^e$ -模结构。设 M 为一个 $(\mathbf{A}, \mathbf{A})$ -双模， $n$ 为一个整数 $\geqslant 0$ ；我们设：

$$
\mathrm{H} _ {n} (\mathrm{A}, \mathrm{M}) = \operatorname{Tor} _ {n} ^ {\mathrm{A} ^ {e}} (\mathrm{M}, \mathrm{A}) \quad \mathrm{H} ^ {n} (\mathrm{A}, \mathrm{M}) = \operatorname{Ext} _ {\mathrm{A} ^ {e}} ^ {n} (\mathrm{A}, \mathrm{M}).
$$

a) $k$ -模 $\mathbf{H}_0(\mathbf{A}, \mathbf{M})$ 同构于 $\mathbf{M}$ 关于子 $k$ -模（由元素 $(am - ma)$ （对 $a \in \mathbf{A}, m \in \mathbf{M}$ ）生成）的商； $k$ -模 $\mathbf{H}^0(\mathbf{A}, \mathbf{M})$ 同构于子 $k$ -模（$\mathbf{M}$ 的，由元素 $m$ （满足 $am = ma$ ，对所有 $a \in \mathbf{A}$ ）组成的）。$k$ -模 $\mathbf{H}^1(\mathbf{A}, \mathbf{M})$ 被等同于导子 $k$ -模 $\mathbf{D}_k(\mathbf{A}, \mathbf{M})$ 关于内导子所构成的子 $k$ -模的商，内导子即那些导子 $d_m$ （对 $m \in \mathbf{M}$ ），定义为 $d_m(a) = am - ma$ （对所有 $a \in \mathbf{A}$ ）（参见III，第132页）。

b) 假设A是一个投射k-模。证明标准分解B(A)（X，第58页）定义了左 $\mathbf{A}^{e}$ 模A的一个投射分解。由此推出k-模H $^{n}$ (A, M) 同构于复形 C(A, M) 的同调模，其中，对于 $p \geqslant 0$ ，C $^{p}$ (A, M) 是从 A $^{p}$ 到 M 的 k-多重线性映射构成的 k-模，C $^{p}$ (A, M) = 0 当 $p < 0$ ，其微分由以下公式给出：

当 $f \in \mathbf{C}^p(\mathbf{A}, \mathbf{M})$ , $x_0, \ldots, x_p \in \mathbf{A}$ .

给出 $H_{n}(A, M)$ 的 k-模的类似表达式。

c) 在 $b$ ) 的假设下，设 $\rho : k \to k'$ 为交换环的一个同态，A' 为 $k'$ -代数 $k' \otimes_k \mathbf{A}$', $\mathbf{M}'$ 为一个 $(\mathbf{A}', \mathbf{A}')$ -双模。证明 $k$ -模 $\mathrm{H}_n(\mathbf{A}, \mathbf{M}')$ 和 $\mathrm{H}_n(\mathbf{A}', \mathbf{M}')$ （相应地， $\mathrm{H}^n(\mathbf{A}, \mathbf{M}')$ 和 $\mathrm{H}^n(\mathbf{A}', \mathbf{M}')$ ）是同构的。

d) 此后假设 k 是一个域。设 B 为第二个 k-代数（结合且含幺），M 为一个 (A, A)-双模，N 为一个 (B, B)-双模。对每一个 $n \geqslant 0$ ，定义 k-模的同构

$$
\mathrm{H} _ {n} (\mathrm{A} \otimes_ {k} \mathrm{B}, \mathrm{M} \otimes_ {k} \mathrm{N}) \rightarrow \bigoplus_ {p + q = n} \left(\mathrm{H} _ {p} (\mathrm{A}, \mathrm{M}) \otimes_ {k} \mathrm{H} _ {q} (\mathrm{B}, \mathrm{N})\right).
$$

若再假设 A 与 B 在 k 上是有限维的，证明同样存在一个 k-同构

$$
\mathrm{H} ^ {n} (\mathrm{A} \otimes_ {k} \mathrm{B}, \mathrm{M} \otimes_ {k} \mathrm{N}) \rightarrow \bigoplus_ {p + q = n} \left(\mathrm{H} ^ {p} (\mathrm{A}, \mathrm{M}) \otimes_ {k} \mathrm{H} ^ {q} (\mathrm{B}, \mathrm{N})\right) \quad \text { for   every } \quad n \geqslant 0
$$

（利用 X，第 76 页，定理 3）。

e) 设 M，N 为两个左 A-模，P 为右 A-模，使得 k-模 $\operatorname{Hom}_{k}(\mathbf{M}, \mathbf{N})$ 和 $M \otimes_{k} P$ 具有自然的 (A, A)-双模结构。对每个 $n \geqslant 0$ 定义 k-模的同构：

$$
\mathrm{H} ^ {n} (\mathrm{A}, \operatorname{Hom} _ {k} (\mathrm{M}, \mathrm{N})) \rightarrow \operatorname{Ext} _ {\mathrm{A}} ^ {n} (\mathrm{M}, \mathrm{N}) \quad \text { and } \quad \mathrm{H} _ {n} (\mathrm{A}, \mathrm{M} \otimes_ {k} \mathrm{P}) \rightarrow \operatorname{Tor} _ {n} ^ {\mathrm{A}} (\mathrm{P}, \mathrm{M}).
$$

## 解答

令 $A^e=A\otimes_k A^{\rm op}$。在系数双模上，左作用为 $(a\otimes b^{\rm op})m=amb$，右作用为 $m(a\otimes b^{\rm op})=bma$。

**(a)** $A$ 作为左 $A^e$-模由 $1$ 生成，关系为 $(a\otimes1-1\otimes a^{\rm op})1=0$，故张量后为交换子商，Hom 后为与各 $a$ 交换的元素。令 $\Omega=\ker(A^e\to A)$，其中映射为乘法。$\delta(a)=a\otimes1-1\otimes a$ 是万有 $k$-导子到 $\Omega$：对导子 $d:A\to M$，相应双模映射在 $\sum_i a_i\otimes b_i\in\Omega$ 上取值 $-\sum_i a_i d(b_i)$，利用 $\sum_i a_i b_i=0$ 和 Leibniz 公式验证右线性。唯一性来自 $\Omega$ 由 $\delta(a)$ 作为双模生成。对 $0\to\Omega\to A^e\to A\to0$ 取 Hom，由 $A^e$ 左投射，$\operatorname{Ext}^1$ 是导子模除去来自 $\operatorname{Hom}_{A^e}(A^e,M)$ 的像；该像正是 $d_m(a)=am-ma$。

**(b)** 乘法的标准分解的 $p$ 次为 $A^{\otimes_k(p+2)}\simeq A^e\otimes_k A^{\otimes_k p}$，微分交替地把相邻两因子相乘，增广为乘法。插入首因子 $1$ 给出增广复形在 $k$ 上的收缩，因而正合。$A$ 在 $k$ 上投射，故各中间张量幂在 $k$ 上投射；由标量延拓，每项是投射左 $A^e$-模。

应用 Hom 后，第 $p$ 次为 $\operatorname{Hom}_k(A^{\otimes p},M)$，微分为
$$
(df)(a_0,\ldots,a_p)
=a_0 f(a_1,\ldots,a_p)
+\sum_{i=0}^{p-1}(-1)^{i+1}f(a_0,\ldots,a_i a_{i+1},\ldots,a_p)
+(-1)^{p+1}f(a_0,\ldots,a_{p-1})a_p .
$$
应用 $M\otimes_{A^e}-$ 后，第 $p$ 次为 $M\otimes_k A^{\otimes p}$，微分在 $p>0$ 为
$$
\begin{aligned}
b(m\otimes a_1\otimes\cdots\otimes a_p)
={}&ma_1\otimes a_2\otimes\cdots\otimes a_p\\
 &+\sum_{i=1}^{p-1}(-1)^i m\otimes a_1\otimes\cdots
\otimes a_i a_{i+1}\otimes\cdots\otimes a_p\\
 &+(-1)^p a_p m\otimes a_1\otimes\cdots\otimes a_{p-1}.
\end{aligned}
$$
因此两个复形分别计算题设的上同调和同调。

**(c)** $A'=k'\otimes_k A$ 在 $k'$ 上投射，因为投射直因子在标量延拓后仍是直因子。由 $A'^{\otimes_{k'}p}=k'\otimes_k A^{\otimes_k p}$，作用于 $M'$ 的两套链项分别以张量结合律、标量延拓伴随识别；识别与上面的微分相容。故得到所需同构，无须 $k'$ 在 $k$ 上平坦。

**(d)** 在域上，把 $A$ 和 $B$ 的标准双模分解张量，得到 $A\otimes_k B$ 在 $(A\otimes B)^e\simeq A^e\otimes B^e$ 上的投射分解。正合性由域上的 Künneth 同构，投射性由各项是自由模的直因子。与 $M\otimes N$ 在包络环上张量，得分别计算 $H(A,M)$、$H(B,N)$ 的两个复形在 $k$ 上张量；Künneth 同构给出所求。若 $A,B$ 有限维，其标准分解逐项有限自由，故对系数 $M\otimes N$ 取 Hom 也识别为两个 Hom 复形的张量（逐项先对有限自由基验证）。再应用 Künneth 同构。

**(e)** 仍在域上，$B(A)\otimes_A M$ 为 $M$ 的标准左 $A$-自由分解：各项为 $A\otimes_k A^{\otimes p}\otimes_k M$，而增广复形由插入 $1$ 收缩。逐项有伴随同构
$$
\operatorname{Hom}_{A^e}(B(A),\operatorname{Hom}_k(M,N))
\simeq
\operatorname{Hom}_A(B(A)\otimes_A M,N),
$$
其公式是 $\phi(b)(m)$。双模结构是 $(a\phi b)(m)=a\phi(bm)$，恰给出平衡性。又有
$$
(M\otimes_k P)\otimes_{A^e} B(A)
\simeq P\otimes_A (B(A)\otimes_A M),
\qquad (m\otimes p)\otimes b\longmapsto p\otimes b\otimes m .
$$
两映射都是复形同构，取同调得到所求。

---
