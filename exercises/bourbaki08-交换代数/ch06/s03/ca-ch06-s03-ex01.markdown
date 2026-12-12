## 题面

**第 1 题** ¶

(a) 设 L 为域，T 为不定元；在形式幂级数域 L((T)) 中，考察级数

$$
s = c _ {0} + c _ {1} \mathrm{T} ^ {1!} + c _ {2} \mathrm{T} ^ {2!} + \dots + c _ {n} \mathrm{T} ^ {n!} + \dots
$$

其中 $c_{i} \in L$ 均 $\neq 0$。证明 s 在 $\mathrm{L}(\mathrm{T})$ 上超越；$\mathrm{L}((\mathrm{T}))$ 是其扩域。（反证，假设存在关系 $a_{0}(\mathrm{T}) + a_{1}(\mathrm{T})s + \cdots + a_{q}(\mathrm{T})s^{q} = 0$，其中 $a_{i}(\mathrm{T})$ 是 $\mathrm{L}(\mathrm{T})$ 中的多项式且 $a_{q} \neq 0$；构造下述元素所满足的方程

$$
s ^ {\prime} = s - c _ {0} - c _ {1} \mathrm{T} ^ {1!} - \dots - c _ {n - 1} \mathrm{T} ^ {(n - 1)!}
$$

并证明当 $n$ 足够大时，其常数项是次数 $< n!$ 的多项式，从而矛盾。）

**(b)** 设 $k$ 为域，$\mathbf{X}, \mathbf{Y}, \mathbf{Z}$、$\mathrm{T}$ 为四个不定元，$\mathbf{K} = k(\mathbf{X}, \mathbf{Y}, \mathbf{Z})$，$\mathbf{E}$ 为 $k(\mathbf{X})$ 的代数闭包；在 $\mathbf{E}$ 中，对所有 $n$，令 $x_{n}$ 表示满足 $x_{n}^{n} = \mathbf{X}$ 的元素。在形式幂级数域 $\mathrm{E}((\mathrm{T}))$ 中，考察元素

$$
s = x _ {1} \mathrm{T} + x _ {2} \mathrm{T} ^ {2!} + \dots + x _ {n} \mathrm{T} ^ {n!} + \dots
$$

由 (a)，元素 $s$ 和 $\mathbf{T}$ 在 $\mathbf{E}$ 上代数独立。考察同态 $f\colon \mathbf{K} \to \mathbf{E}((\mathbf{T}))$，满足 $f(\mathbf{X}) = \mathbf{X}, f(\mathbf{Y}) = \mathbf{T}, f(\mathbf{Z}) = s$。若 $v$ 是 $\mathbf{E}((\mathbf{T}))$ 上由形式幂级数的阶定义的离散赋值（第 3 节例 3），则 $v \circ f$ 是 $\mathbf{K}$ 上的离散赋值；证明 $v \circ f$ 的剩余域是子域 $k(x_1, x_2, \ldots, x_n, \ldots)$，它属于 $\mathbf{E}$，因而在 $k$ 上是无限的。

## 解答

**(a)** 设 $P(T,s)=0$，清分母后可取 $0\ne P\in L[T,Z]$。令 $s_{n-1}=\sum_{i<n}c_iT^{i!}$，其中常数项按题意为 $c_0$。则 $P(T,s_{n-1})$ 被 $T^{n!}$ 整除，因为 $s-s_{n-1}$ 有阶 $n!$。但该多项式的次数至多为 $\deg_T P+(\deg_Z P)(n-1)!$，当 $n$ 足够大时小于 $n!$，故必为零。因此 $P(T,Z)$ 在 $L(T)$ 中有无穷多个不同的根 $s_{n-1}$，矛盾。

**(b)** 由 (a)，$f$ 为单射，而 $f(Y)=T$ 的值为 $1$，故诱导值群为 $\mathbb Z$。令 $E_0=k(x_1,x_2,\ldots)$、$K_0=k(X)$，并令 $H$ 是 $f(K)$ 在 $E_0((T))$ 中的闭包。$H$ 是完备离散赋值域，且剩余域与 $f(K)$ 相同，因为单位的充分近似具有同一剩余。它们的剩余域显然包含于 $E_0$。以下证明每个 $x_i$ 作为常数序列都属于 $H$。

先记录：若 $\alpha\in E_0$ 在某个已包含于 $H$ 的常数子域上可分代数，且已是 $H$ 某个元素的剩余，则 $\alpha$ 本身属于 $H$。对其最小多项式，因剩余根单，Hensel 法在 $H$ 中产生同剩余的根。在 $E_0((T))$ 中这个根唯一（同剩余的两根之差乘以一个单位为零），而常数 $\alpha$ 就是这个根。特征零时，现在按 $i$ 归纳：减去 $s$ 的前 $i-1$ 项，再除以 $T^{i!}$，得剩余 $x_i$，用此法提升为准确常数，即得结论。

若特征为 $p>0$，写 $\alpha_r=X^{1/p^r}$，这是唯一的相应纯不可分根。证明所有 $\alpha_r$ 在 $H$ 中。$\alpha_0=X$ 已在。假设 $\alpha_r\in H$，对任意 $e\ge r$ 取 $j=p^{e+1}$、$h=e-r$，考察
$$
s^{p^h}=\sum_{i\ge1}x_i^{p^h}T^{p^h i!}.
$$
对 $i<j$，写 $i=p^a b$、$p\nmid b$，则 $a\le e$，且 $(x_i^{p^h})^b$ 属于 $k(\alpha_r)$，因为其纯不可分深度至多 $\max(0,a-h)\le r$。所以 $x_i^{p^h}$ 在 $k(\alpha_r)$ 上可分。像特征零情形一样，从该级数逐项取剩余并准确提升，知 $i<j$ 的这些常数属于 $H$。于是
$$
T^{-p^h j!}\left(s^{p^h}-\sum_{i<j}x_i^{p^h}T^{p^h i!}\right)\in H.
$$
此元素的常数项为 $x_j^{p^h}=\alpha_{r+1}$，其余项的阶至少为 $p^h((j+1)!-j!)$。令 $e\to\infty$，这些元素趋于准确常数 $\alpha_{r+1}$，故由闭性 $\alpha_{r+1}\in H$。归纳完毕。现在每个 $x_i$ 在已包含于 $H$ 的 $\bigcup_r k(\alpha_r)$ 上可分，再直接用原级数 $s$ 逐项取剩余和准确提升，即得每个 $x_i\in H$。

所以剩余域恰为 $E_0$。它在 $k$ 上为无限扩张，因为已含超越元 $X$；事实上在 $k(X)$ 上次数也无限：$U^n-X$ 在 $k[X]$ 上对素元 $X$ Eisenstein，故 $[k(x_n):k(X)]=n$，无统一界。

---
