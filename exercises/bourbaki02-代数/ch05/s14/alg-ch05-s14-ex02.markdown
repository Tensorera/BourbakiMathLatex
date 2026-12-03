## 题面

设 K 为 $\mathbf{Q}(\mathbf{X})$ ，即有理数域 Q 上一个未定元的有理分式域。证明：在环 K[Y] 中，多项式 $Y^{2} + X^{2} + 1$ 不可约；又若 E 是由该多项式的一个根（在

K），则 Q 在 E 中相对代数封闭，但 E 不是 Q 的纯扩张。（要看出 E 中没有在 Q 上代数的元素 $a \notin Q$ ，注意这样一个元素的存在将蕴含关系 $\mathrm{E} = \mathbf{Q}(a)(\mathbf{X})$ ，并注意 $-(\mathbf{X}^{2} + 1)$ 在 $\Omega(\mathbf{X})$ 中不是平方元，其中 $\Omega$ 是 Q 的一个代数闭包。）证明：若 i 是 $X^{2} + 1$ 的一个根，则 $\mathrm{E}(i)$ 是 $\mathbf{Q}(i)$ 的纯超越扩张。

## 解答

在 $\overline{\mathbf Q}(X)$ 中，$-(X^2+1)$ 在 $X=i$ 处有一阶零点，所以不是平方。因此 $Y^2+X^2+1$ 在该域上已经不可约。令 $y$ 为其一个根，$E=\mathbf Q(X,y)$。

若 $\alpha\in E\setminus\mathbf Q$ 在 $\mathbf Q$ 上代数，$X$ 在 $\mathbf Q(\alpha)$ 上超越，故 $[\mathbf Q(\alpha)(X):\mathbf Q(X)]=[\mathbf Q(\alpha):\mathbf Q]$。因 $[E:\mathbf Q(X)]=2$，必有 $E=\mathbf Q(\alpha)(X)$，遂使 $-(X^2+1)$ 在 $\overline{\mathbf Q}(X)$ 中成为平方，矛盾。故 $\mathbf Q$ 在 $E$ 中相对代数闭。

若 $E$ 在 $\mathbf Q$ 上纯超越，则因超越次数为一，$E\simeq\mathbf Q(T)$，而 $\mathbf Q(T)$ 可排序，例如由趋向正无穷时有理函数的符号定义。于是 $X^2+y^2+1=0$ 不可能。最后在 $E(i)$ 中令 $u=X+iy$，则 $X-iy=-u^{-1}$，可由 $u,u^{-1}$ 表示 $X,y$。所以 $E(i)=\mathbf Q(i)(u)$，而该域在 $\mathbf Q(i)$ 上超越，故 $u$ 为超越元。

---
