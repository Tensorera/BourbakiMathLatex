## 题面

¶ 设 F 是从 $\mathbf{M}_{n}(\mathrm{K})$ 到一个集合 E 中的映射，其中 K 是一个交换域，使得对每三个矩阵 $X$ , $Y$ , $Z$ （属于 $\mathbf{M}_{n}(\mathrm{K})$ ），

$$
\mathbf {F} (X Y Z) = \mathbf {F} (X Z Y).
$$

我们排除 $\mathbf{M}_{2}(\mathbf{F}_{2})$ 的情形；然后证明存在一个从 K 到 E 中的映射 $\Phi$ ，使得 $\mathrm{F}(X)=\Phi(\det(X))$ 。（利用命题 17（第 9 号）的推论，首先证明，对于 $U\in\mathbf{SL}_{n}(\mathrm{K})$ ，有 $\mathrm{F}(X)=\mathrm{F}(XU)$ ；由此推出，在 $\mathbf{GL}_{n}(\mathrm{K})$ 中， $\mathrm{F}(X)$ 仅依赖于 $\det(X)$ 。另一方面，若对于 $r\leqslant n-1$ ，我们记

$$
X _ {r} = \left( \begin{array}{c c} I _ {r} & 0 \\ 0 & 0 \end{array} \right)
$$

，证明存在一个矩阵 $Y$ （秩为 $r$ ），使得 $X_{r-1} = YX_r$ 且 $Y = X_rY$ ，并由此推出 $F(X)$ 对所有秩 $< n$ 的矩阵取相同的值。

## 解答

由题设，当 $Y,Z$ 可逆时取左边的首因子为 $X(ZY)^{-1}$，得 $F(X(ZY)^{-1}YZ)=F(X)$。所以 $F$ 在右乘 $\operatorname{GL}_n(K)$ 的互换子生成群下不变。该群包含 $\operatorname{SL}_n(K)$：对 $n\ge3$，用互异指标有 $[I+aE_{ik},I+E_{kj}]=I+aE_{ij}$；对 $n=2$、$|K|>2$，取对角阵使共轭将 $E_{ij}$ 缩放以 $c\ne1$，其与 $I+(a/(c-1))E_{ij}$ 的互换子即为 $I+aE_{ij}$。这些初等矩阵生成 $\operatorname{SL}_n(K)$，由高斯消元可见。$n=1$ 时该子群平凡。故同一非零行列式的两个矩阵相差右乘这个子群，$F$ 取同值。

若 $X$ 奇异，它有非零核，故可取可逆 $D$ 在核的一条直线上按任意指定的非零比例缩放，在选定的补空间上恒等，并满足 $XD=X$。给定可逆 $U$，选其比例为 $(\det U)^{-1}$，得 $F(XU)=F(XDU)=F(X)$。由题设取一个因子为恒等还知 $F(UX)=F(XU)$。因此 $F$ 在奇异矩阵上只依赖于秩，因为可用左右可逆变换化为 $X_r$。对 $1\le r<n$，令 $Y=X_{r-1}+E_{r,r+1}$，则秩为 $r$，且 $X_rY=Y$、$YX_r=X_{r-1}$。于是 $F(X_r)=F(Y)=F(X_{r-1})$，所有奇异矩阵取同值。定义 $\Phi(d)$ 为行列式 $d$ 的矩阵的这个公共值，即得所求。

---
