## 题面

设 A 是 C 上的交换含单位元代数，满足下列条件：

**(i)** 代数 $\mathcal{C}(\mathbf{R})$ 是 A 的含单位元子代数；

**(ii)** 存在导子 $d\colon\mathrm{A}\to\mathrm{A}$ ，它到 $\mathcal{C}^{1}(\mathbf{R})$ 的限制与函数的通常导子一致。

**a)** R 的恒等映射 X 在 A 中可逆。（证明映射 $g: \mathbf{R} \to \mathbf{R}$ （它满足 $g(0) = 0$ ，并且 $g(x) = x(\log(|x|) - 1)$ 对 $x \neq 0$ ）是连续的且满足 $gX = 1$ 。）

**b)** 我们有 $d \circ d(|\mathrm{X}|) = 0$ 。

**c)** 不存在双线性映射 $m\colon\mathcal{D}^{\prime}(\mathbf{R})\times\mathcal{D}^{\prime}(\mathbf{R})\to\mathcal{D}^{\prime}(\mathbf{R})$ 使得 $m(f,g)=fg$ 对每个偶 $(f,g)\in\mathcal{D}(\mathbf{R})^{2}$ 成立，并且使得

$$
m (f, g) ^ {\prime} = m \left(f ^ {\prime}, g\right) + m \left(f, g ^ {\prime}\right)
$$

对所有 $(f,g)\in\mathcal{D}^{\prime}(\mathbf{R})^{2}$ 成立（“广义函数乘法的不可能性”）。

**d)** 给出 R 上试验函数的序列 $(f_{n})$ 与 $(g_{n})$ 的例子，使得 $f_{n} \to \varepsilon_{0}$ 且 $g_{n} \to \varepsilon_{0}$ 在 $\mathcal{D}'(\mathbf{R})$ 中，并且 $f_{n}^{2}$ 与 $g_{n}^{2}$ 在 $\mathcal{D}'(\mathbf{R})$ 中收敛于不同的极限。

## 解答

**(a)** 题中给的 $g$ 连续，但在通常函数乘法下 $gX$ 并非 $1$。正确的关系用到两次求导。$Xg$ 是 $C^1$ 函数，其通常导数（在零点也成立）为 $2g+X$。因 $dX=1$，Leibniz 式给 $Xd(g)=g+X$。再对这条等式用 $d$，得到 $d(g)+Xd^2(g)=d(g)+1$，故 $Xd^2(g)=1$。因此 $X$ 可逆。

**(b)** $|X|^2=X^2$，故 $|X|$ 可逆，并由求导得 $|X|d|X|=X$。于是 $(d|X|)^2=1$。再求导给 $2d|X|\,d^2|X|=0$，乘以逆得到 $d^2|X|=0$。

**(c)** 题面只要求双线性及 Leibniz 式，并要求在两输入都为测试函数时同意点乘；这些条件下反而存在延拓。令 $R=\mathbb C[T]$，在 $\mathcal D'(\mathbb R)$ 上令 $T$ 作用为分布导数。对每个 $\lambda\in\mathbb C$，$D-\lambda$ 满射，因为
$$
(D-\lambda)(e^{\lambda x}v)=e^{\lambda x}Dv
$$
且第 3 题说明 $D$ 满射。因复多项式分裂，每个非零多项式的作用也满射。因此 $\mathcal D'$ 是 PID $R$ 上的可除模，从而内射：Baer 判据中任一理想为 $(p)$，对其给定的映射，只需用可除性为生成元的像选一个 $p$ 倍原像，就能延拓到 $R$。

在 $\mathcal D'\otimes_\mathbb C\mathcal D'$ 上令 $T$ 作用为 $D\otimes1+1\otimes D$。测试函数的张量积是它的 $R$-子模；通常点乘从该子模到 $\mathcal D'$ 是 $R$-线性的。借助上述内射性，它延拓为整个张量积的 $R$-线性映射。所对应的双线性映射满足题写的全部条件，故字面断言为假。由 (a)、(b) 真正可以排除的是把 $\mathcal D'$ 赋予一个交换、结合的含幺乘法，使 $\mathcal C(\mathbb R)$ 保持为含幺子代数且使分布导数成为导子。否则 (b) 便与分布恒等式 $D^2|x|=2\delta_0$ 矛盾。

**(d)** 取实值偶测试函数 $\rho$，支撑在 $(-1/4,1/4)$，且积分为 $1$。设 $a=(1+i)/2,\ b=(1-i)/2$，
$$
\psi(t)=a\rho(t+1)+b\rho(t-1),\qquad \widetilde\psi(t)=\psi(-t).
$$
两项支撑不交，$a+b=1$、$a^2+b^2=0$。故 $\int\psi=1$、$\int\psi^2=0$，且 $\int t\psi(t)^2\,dt=-i\int\rho^2=-ic$，其中 $c>0$。反射后这一阶矩为 $ic$。令 $f_n(x)=n\psi(nx)$，$g_n(x)=n\widetilde\psi(nx)$，两者按测试函数配对都趋 $\delta_0$。而
$$
\langle f_n^2,\phi\rangle=n\int\psi(t)^2\phi(t/n)\,dt
\longrightarrow -ic\,\phi'(0)
$$
由 Taylor 展开，常数项因零阶矩为零而消去，二阶余项为 $O(1/n)$。故 $f_n^2\to ic\,\delta_0'$，同理 $g_n^2\to-ic\,\delta_0'$，极限不同。

---
