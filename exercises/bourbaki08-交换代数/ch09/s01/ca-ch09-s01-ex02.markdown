## 题面

**第 2 题**

在习题 1 至 27 中，p 表示一个固定的素数。若 A 是一个环，则维特向量环 W(A) 指的是依附于素数 p 的那个维特向量环。

设 A 为环 $\mathbf{Z}[(X_n)_{n\in\mathbb{N}}, (Y_n)_{n\in\mathbb{N}}]$，即关于两个未定元族 $(X_n)$ 与 $(Y_n)$ 的多项式所成的环；又设 B 为环 $\mathbf{Z}[X, Y]$，即关于两个未定元 $X$ 与 $Y$ 的多项式所成的环。对每个多项式 $R$（属于 $B$），存在唯一的多项式序列 $(R_n)_{n\in\mathbb{N}}$（各项属于 $A$），使得对每个 $n\in\mathbb{N}$，

$$
\mathrm{R} \left(\Phi_ {n} \left(\mathrm{X} _ {0}, \dots , \mathrm{X} _ {n}\right), \Phi_ {n} \left(\mathrm{Y} _ {0}, \dots , \mathrm{Y} _ {n}\right)\right) = \Phi_ {n} \left(\mathrm{R} _ {0}, \dots , \mathrm{R} _ {n}\right).
$$

我们有 $R_{0} = \mathrm{R}(X_{0}, Y_{0})$，且 $R_{n}$ 与 $X_{i}$、$Y_{i}$（当 i > n 时）无关。若 R 关于 X 是 r 次齐次的（相应地，关于 Y、关于 (X, Y) 是 r 次齐次的），并且对每个 $i \in \mathbf{N}$ 赋予权重 $p^{i}$ 于 $X_{i}$ 与 $Y_{i}$，则 $R_{n}$ 是权为 $rp^{n}$ 的等权多项式——这里指关于 $(X_{i})_{i \in \mathbb{N}}$（相应地，关于 $(Y_{i})_{i \in \mathbb{N}}$，分别关于 $((X_{i})_{i \in \mathbb{N}}, (Y_{i})_{i \in \mathbb{N}})$）。若 R 是常数，则 $R_{n}$ 是常数。试考察 R = 0, 1, -1, X + Y, XY, -X 诸情形。

## 解答

设 $w_n(\mathbf a)=\sum_{i=0}^n p^i a_i^{p^{n-i}}$。先用一个递推判据：在无 $p$-挠的环 $C$ 中，若端同态 $\sigma$ 模 $p$ 为 Frobenius，则序列 $(u_n)$ 是唯一一列 Witt 坐标的鬼像，当且仅当
$$
u_n\equiv\sigma(u_{n-1})\pmod {p^n C}\quad(n\ge1).
$$
事实上，若已求得 $z_0,\ldots,z_{n-1}$，再用 $x\equiv y\bmod p\Rightarrow x^{p^a}\equiv y^{p^a}\bmod p^{a+1}$，得
$$
\sigma(u_{n-1})\equiv\sum_{i<n}p^i z_i^{p^{n-i}}\pmod{p^nC}.
$$
所以递推所需的剩余项可除 $p^n$，且无挠保证唯一。这也证明了必要性。

在题中的 $A$ 上取 $\sigma(X_i)=X_i^p,\ \sigma(Y_i)=Y_i^p$，它固定整数。两组鬼像满足判据，因此对它们施同一个整系数多项式 $R$ 仍满足。逐次解所给等式，得到 $R_0=R(X_0,Y_0)$ 且 $R_n$ 只用到指标不超过 $n$ 的变量。若 $R$ 是所说的某种 $r$ 次齐次多项式，则左端对同一组变量有权 $rp^n$，递推相减的每项因归纳亦有该权，所以 $R_n$ 同样齐次。常数时递推中无变量。

$R=0,1$ 给全零和 $(1,0,\ldots)$。$R=-1$ 在奇素数时给 $(-1,0,\ldots)$，在 $p=2$ 时给 $(-1,-1,\ldots)$，逐项代入鬼多项式即知。$R=X+Y,XY,-X$ 分别给 Witt 加法、乘法、负元。其第 $0$ 坐标分别为 $X_0+Y_0,X_0Y_0,-X_0$，第 $1$ 坐标分别为
$$
X_1+Y_1+\frac{X_0^p+Y_0^p-(X_0+Y_0)^p}{p},
\qquad X_0^pY_1+X_1Y_0^p+pX_1Y_1,
\qquad -X_1+\frac{-X_0^p-(-X_0)^p}{p}.
$$
更高坐标全由同一递推唯一决定。

---
