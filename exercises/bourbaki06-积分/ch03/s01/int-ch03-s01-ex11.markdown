## 题面

**a)** 试证：当 $\mathcal{M}(\mathrm{X};\mathbf{C})$ 赋以拟强拓扑（相应地，严格紧收敛拓扑；相应地，淡拓扑）时，双线性型 $(f,\mu)\mapsto\langle f,\mu\rangle$ 是 $(\mathfrak{S},\mathfrak{T})$ -亚连续的，其中 $\mathfrak{T}$ 是 $\mathcal{M}(\mathrm{X};\mathbf{C})$ 的淡有界子集所成之集，而 $\mathfrak{S}$ 是 $\mathcal{H}(\mathrm{X};\mathbf{C})$ 中含于某个 $\mathcal{H}(\mathrm{X},\mathrm{K};\mathbf{C})$ （K 为适当的紧集）的有界子集所成之集（相应地，$\mathcal{H}(\mathrm{X};\mathbf{C})$ 的严格紧子集所成之集；相应地，$\mathcal{H}(\mathrm{X};\mathbf{C})$ 的有限子集所成之集）（参见 TVS, III, §5, 习题 12）。

**b)** 对每个紧子集 $\mathbf{K}$ ⊂ $\mathbf{X}$ ，试证：双线性型 $(f, \mu) \mapsto \langle f, \mu \rangle$ 在 $\mathcal{H}(\mathbf{X}, \mathbf{K}; \mathbf{C}) \times \mathcal{M}(\mathbf{X}; \mathbf{C})$ 上连续（当 $\mathcal{M}(\mathbf{X}; \mathbf{C})$ 赋以拟强拓扑时）；它在 $\mathcal{H}(\mathbf{X}, \mathbf{K}; \mathbf{C}) \times \mathcal{M}_{+}(\mathbf{X})$ 上连续（当 $\mathcal{M}_{+}(\mathbf{X})$ 赋以淡拓扑时）（利用习题 10）。

**c)** 假设 $X$ 是仿紧且非紧的。试证：双线性型 $(f, \mu) \mapsto \langle f, \mu \rangle$ 在 $\mathcal{K}(X; \mathbf{C}) \times \mathcal{M}_{+}(X)$ 上不连续（当 $\mathcal{M}_{+}(X)$ 赋以强拓扑时，此处强拓扑与拟强拓扑相同）。

**d)** 举一个例子：X 是紧的，且双线性型 $(f,\mu)\mapsto\langle f,\mu\rangle$ 在 $\mathcal{C}(\mathrm{X};\mathbf{C})\times\mathcal{M}(\mathrm{X};\mathbf{C})$ 上不连续（当 $\mathcal{M}(\mathrm{X};\mathbf{C})$ 赋以紧收敛拓扑时）（TVS, IV, §1, 习题 11）。

## 解答

这里 $\mathcal H$ 是本节正文记作 $\mathcal K$ 的紧支集连续函数空间。

**(a)** 分别连续来自各测度的直极限连续性及各指定的测度拓扑均包含淡拓扑。对淡有界的 $\mathfrak T$ 中任一族，在每个固定紧支集的 Banach 阶段，其成员逐点有界，Banach–Steinhaus 定理给一致算子范数界。因此 $p(f)=\sup_{\mu\in T}|\mu(f)|$ 在每个阶段连续，故在 $\mathcal K$ 的直极限上连续，给沿 $T$ 一致的连续性。沿 $S$ 一致的连续性即各相应测度拓扑的定义（共同紧支集上的有界集、严格紧集或有限集）。

**(b)** 写差为 $\mu(f-f_0)+(\mu-\mu_0)(f_0)$。后项淡连续。对第一项，在拟强拓扑中，$\mu$ 在固定阶段 $\mathcal K(X,K)$ 上的算子范数局部有界，所以被常数倍 $\|f-f_0\|$ 控制。正锥的淡拓扑中，同样的局部界来自习题 10 的一个固定截断测试函数。因此两情形都联合连续。

**(c)** 任一正锥的拟强零邻域只需控制有限个以共同紧集 $K$ 为支集的测试条件。取 $x\notin K$，则每个 $t\delta_x$（$t\ge0$）都在这个邻域内。任一测试函数零邻域吸收某个在 $x$ 非零的测试函数的正倍数，故可在其中取 $f(x)\ne0$。使 $t$ 任意大，配对不能在这两个邻域上有界。仿紧时拟强等于强，因此得所求非连续性。

**(d)** 取 $X=[0,1]$，$\mu_n=\delta_0-\delta_{1/n}$。它们淡趋零且一致范数有界，故也在任何范数紧的测试集合上一致趋零（用其有限范数网）。然而每个 $n$ 都可取 $\|f_n\|_\infty\le1$、$f_n(0)=1$、$f_n(1/n)=-1$，故 $\mu_n(f_n)=2$。任一函数零邻域都含一个范数球，将 $f_n$ 统一乘一个足够小的正常数放入该球，取值仍固定为非零。于是配对在原点不联合连续。

---
