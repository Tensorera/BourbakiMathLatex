## 题面

¶ 设 A 是一个交换环，a 是 A 的一个理想。理想 a 的里斯代数是单未定元多项式代数 A[T] 的由形如 $c_{0} + c_{1}\mathrm{T} + \cdots + c_{n}\mathrm{T}^{n}$ 的多项式组成的子代数 R(a)，其中 $c_{0} \in \mathbf{A}$ ，且 $c_{k} \in \mathfrak{a}^{k}$ （对每个整数 $k \geqslant 1$）。

(a) 证明存在且仅存在一个满射 A-代数同态 $r: \mathsf{S}(\mathfrak{a}) \to \mathsf{R}(\mathfrak{a})$ ，使得 $r$ 在 $\mathfrak{a}$ 上的限制是 A-线性映射 $x \to x\mathbb{T}$ 。

(b) 设环 A 是整环。令 $a_1, \ldots, a_n$ 是 A 的元素，且 $a_n \neq 0$ ；考虑 A-代数同态

$$
u: \mathrm{A} [ \mathrm{X} _ {1}, \dots , \mathrm{X} _ {n} ] \rightarrow \mathrm{A} [ \mathrm{T} ]
$$

，使得 $u(\mathbf{X}_i) = a_i\mathrm{T}$ 。核 $\mathfrak{r} = \operatorname{Ker}(u)$ 是一个分次理想，其齐次分量 $\mathfrak{r}_m$ （次数为 $m$ ）由齐次多项式 $f$ （次数为 $m$ 且满足 $f(a_1, \ldots, a_n) = 0$ ）组成。若 $\mathfrak{r}' \subset \mathfrak{r}$ 是 $\mathrm{A}[\mathrm{X}_1, \ldots, \mathrm{X}_n]$ 中由齐次分量 $\mathfrak{r}_1$ （属于 $\mathfrak{r}$）生成的理想，证明 A-模 $\mathfrak{r}/\mathfrak{r}'$ 是一个挠 A-模。（为验证：对所有 $f \in \mathfrak{r}_m$ ，存在 A 中的 $c \neq 0$ 使得 $cf \in \mathfrak{r}'$ ，对 $m$ 作归纳论证，写出

$$
f \left(\mathrm{X} _ {1}, \dots , \mathrm{X} _ {n}\right) = \mathrm{X} _ {1} f _ {1} \left(\mathrm{X} _ {1}, \dots , \mathrm{X} _ {n}\right) + \mathrm{X} _ {2} f _ {2} \left(\mathrm{X} _ {2}, \dots , \mathrm{X} _ {n}\right) + \dots + \mathrm{X} _ {n} f _ {n} \left(\mathrm{X} _ {n}\right)
$$

其中 $f_{j}$ 是次数 $m - 1$ 的齐次多项式；考虑多项式 $g(\mathbf{X}_1, \ldots, \mathbf{X}_n) = \mathbf{X}_1 f_1(a_1, \ldots, a_n) + \mathbf{X}_2 f_2(a_2, \ldots, a_n) + \cdots + \mathbf{X}_n f_n(a_n)$ ，观察到 $g \in \mathfrak{r}_1 \subset \mathfrak{r}'$ ，并作差 $a_n^{m-1} f - \mathbf{X}_n^{m-1} g$ 。

(c) 从 (b) 推断，当 A 是整环时，(a) 中同态 r 的核是 S(a) 的挠模。由此推断，为使 S(a) 是整环，必须且只需 S(a) 是无挠 A-模。特别地，若理想 a 是投射 A-模，则 S(a) 是整环且同构于 R(a)。

## 解答

**(a)** 由对称代数的泛性质，$x\mapsto xT$ 唯一延伸为代数同态。$\mathfrak a^k$ 由 $k$ 个 $\mathfrak a$ 中元素的积所生成，故 $\mathfrak a^k T^k$ 全在像内，包括常数在内得到满射。

**(b)** 齐次的 $f$ 在代入 $X_i=a_iT$ 后成为 $f(a_1,\ldots,a_n)T^m$，故核分次且具有所述齐次分量。在分式域 $K$ 上，线性关系 $X_i-(a_i/a_n)X_n$（$i<n$）已生成全部核：商环是 $K[X_n]$，到 $K[T]$ 的剩余映射以非零常数作变量缩放，故为同构。每条关系可由 $a_nX_i-a_i X_n\in\mathfrak r_1$ 除以 $a_n$ 得到，所以局部化后的 $\mathfrak r'$ 与 $\mathfrak r$ 相同。故其商是挠模。

**(c)** 对任意理想扩标到分式域：若 $\mathfrak a\ne0$，则 $\mathfrak a\otimes_A K$ 典范识别为 $K$，而 $R(\mathfrak a)\otimes_A K=K[T]$。由于对称代数与扩标相容，$r$ 扩标后为同构，故其核由挠元组成。反向任何挠元都映到无挠的 $R(\mathfrak a)\subset A[T]$ 中的零。若 $\mathfrak a=0$，同样结论由两侧都为 $A$ 直接得到。于是 $\mathsf S(\mathfrak a)$ 无挠时与 $R(\mathfrak a)$ 同构，为整环。若有非零挠元，则非零系数 $a\in A$ 把它消去，故不是整环。投射的 $\mathfrak a$ 是自由模的直因子，由对称代数对分裂单射的函子性，它的对称代数嵌入自由模的多项式代数，因而无挠。

---
