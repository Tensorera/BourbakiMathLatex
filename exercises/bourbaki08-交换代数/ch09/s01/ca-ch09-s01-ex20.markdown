## 题面

**第 20 题**

在习题 1 至 27 中，p 表示一个固定的素数。若 A 是一个环，则维特向量环 W(A) 指的是依附于素数 p 的那个维特向量环。

我们保留前一习题的假设与记号。

**a)** 对 K 在 $\Omega$ 中的每个扩张 L，考虑 $\bar{Z}_{p}$ -模

$$
\mathfrak {W} (\mathrm{L}) = \left(\mathrm{W} (\mathrm{L}) / p \mathrm{W} (\mathrm{L})\right) \otimes_ {\mathbf {Z} _ {p}} \left(\mathbf {Q} _ {p} / \mathbf {Z} _ {p}\right)
$$

以及对每个整数 $n \geqslant 0$，其子模

$$
\mathcal {W} _ {n} (\mathrm{L}) = \left(\mathrm{W} (\mathrm{L}) / \wp \mathrm{W} (\mathrm{L})\right) \otimes_ {\mathbf {Z} _ {p}} \left(p ^ {- n} \mathbf {Z} _ {p} / \mathbf {Z} _ {p}\right).
$$

证明 $\mathcal{W}(\mathbf{L})$ 等同于其子模 $\mathcal{W}_{n}(\mathbf{L})$ 关于下列包含映射的归纳极限：

$$
i _ {n}: \mathcal {W} _ {n} (\mathrm{L}) \rightarrow \mathcal {W} _ {n + 1} (\mathrm{L}).
$$

**b)** 对每个整数 $n \geqslant 0$，设 $\psi_n$ 是从 $\mathfrak{W}_n(L)$ 到 $\mathrm{W}_n(L)/p\mathrm{W}_n(L)$ 的、把 $x \otimes p^{-n}$ 映为 $x$ 的类的映射。证明 $\psi_n$ 是同构且有

$$
\mathrm{V} _ {n} \circ \psi_ {n} = \psi_ {n + 1} \circ i _ {n},
$$

其中 $V_{n}$ 是由位移 V 诱导的、从 $\mathbf{W}_{n}(\mathbf{L})/\wp\mathbf{W}_{n}(\mathbf{L})$ 到 $\mathbf{W}_{n+1}(\mathbf{L})/\wp\mathbf{W}_{n+1}(\mathbf{L})$ 的映射。由此推出 $\mathfrak{W}(\mathbf{L})$ 可与群 $\mathbf{W}_{n}(\mathbf{L})/\wp\mathbf{W}_{n}(\mathbf{L})$ 沿映射 $V_{n}$ 的归纳极限等同。

**c)** 设 $a \in \mathcal{W}(\mathbf{K})$。若 $n$ 是使 $a$ 属于 $\mathcal{W}_n(\mathbf{K})$ 的整数，则我们在习题 19, c) 中已经构造了扩张 $\mathbf{K}(\wp^{-1}(\psi_n(a)))$。这一扩张不依赖于整数 $n$ 的选取；我们把它记作 $\mathbf{K}(\wp^{-1}(a))$。若 A 是 $\mathcal{W}(\mathbf{K})$ 的一个子集，我们以 $\mathbf{K}(\wp^{-1}(\mathbf{A}))$ 表示由诸域 $\mathbf{K}(\wp^{-1}(a))$（当 $a$ 取遍 A 时）生成的扩张。证明 $\mathbf{K}(\wp^{-1}(\mathbf{A}))$ 是 K 的一个交换扩张。在此情形下证明与习题 19, c) 中断言 (i) 至 (iv) 类似的断言。

## 解答

**a)、b)** 为使题中的自然映射有这些性质，两个写成 $pW$ 或 $pW_n$ 的分母均应为 $\wp W$ 或 $\wp W_n$。例如 $L=\mathbf F_p$ 时，按 a) 字面，$(\mathbf Z_p/p)\otimes(\mathbf Q_p/\mathbf Z_p)=0$，但有限层是 $\mathbf Z/p^n$，故无法作题示识别。

记 $C=W(L)/\wp W(L)$。特征 $p$ 下 $p^n=V^nF^n$，且 $F$ 在 $C$ 上为恒等，故 $p^n C$ 正是 $V^nW(L)$ 的像。因此
$$
C\otimes_{\mathbf Z_p}(p^{-n}\mathbf Z_p/\mathbf Z_p)
\simeq C/p^nC\simeq W_n(L)/\wp W_n(L).
$$
两相邻张量层的过渡由 $p^{-n}=p\,p^{-n-1}$ 给乘 $p$，即在末项上由 $V$ 给 $V_n$。习题 19(b) 表明它单射，所以是子模包含。张量与归纳极限交换，便得 $\mathcal W(L)$ 等于这些层的并，且相容式和 $\psi_n$ 的公式均如题意。

**c)** 若把第 $n$ 层的方程 $\wp x=a$ 换为第 $n+1$ 层 $\wp y=Va$，可取 $y=Vx$；其他解只与它差常值，生成域相同。故每个 $a$ 的扩张定义无关截断，任意一族的合成是交换 pro-$p$ 扩张。

严格的类似断言中靶是 $\mathbf Q_p/\mathbf Z_p$。在第 $n$ 层配对取 $p^{-n}(\sigma x-x)$ 模 $\mathbf Z_p$，它与上一层相容，因为 $V$ 在常数群上对应乘 $p$。用习题 19(ii) 并取所有层，得到对任一 Galois 扩张 $L/K$ 的单射：定义域是 $\mathcal W(K)$ 中坐标解可取于 $L$ 的类，像是 $\operatorname{Hom}_c(\operatorname{Gal}(L/K),\mathbf Q_p/\mathbf Z_p)$。连续特征像有限，故确实都出自有限层。

对绝对 Galois 群的最大交换 pro-$p$ 商应用同一个有限群对偶及紧致性论证，$\mathcal W(K)$ 的子群与 K 的交换 pro-$p$ 扩张由共同零化子互相对应，逆取在该扩张中可解的类之群。对应 Galois 群与 $\operatorname{Hom}(D_0,\mathbf Q_p/\mathbf Z_p)$ 在逐点收敛拓扑下同胚：对每个 $a\in D_0$，评价只能落在由其阶决定的有限循环群，故与习题 19(iv) 相同的有限延拓与紧致性给满射、连续性及同胚。

---
