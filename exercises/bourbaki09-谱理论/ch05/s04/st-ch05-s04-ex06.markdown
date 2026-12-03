## 题面

设 G 为紧群，$\varrho$ 为 G 的一个不可约表示。存在中心函数 $f \in \Theta(G^{\sharp})$ ，使得

$$
f = \sum_ {\pi \in \widehat {\mathrm{G}}} c (\pi) \chi_ {\pi}
$$

其中整数 $c(\pi)$ 满足

**(i)** 有 $c(\pi) \geqslant 0$ （对所有 $\pi \in \widehat{G}$ ）；

**(ii)** $c(1) \leqslant c(\varrho)$ ，且除 $\varrho$ 是一维的并满足 $\varrho^{2} = 1$ 的可能情形外，该不等式是严格的；

**(iii)** $\mathcal{R}(f) \geqslant 0.$

## 解答

令 $\chi=\chi_\rho$、$d=\dim\rho$。对整数 $N\ge1$，置
$$
F_N=(1+\chi)^N(1+\bar\chi)^N=|1+\chi|^{2N}.
$$
它是实际表示的特征标，故其各不可约重数均为非负整数；同时它实而非负。记 $c_N(\pi)$ 为这些重数。函数 $|1+\chi|$ 最大值为 $1+d$，且恰在 $\chi=d$ 时取得，因为 $|\chi|\le d$，三角等号又要求 $\chi$ 为非负实数。因此概率测度 $F_N\,dg/\int F_N\,dg$ 集中到 $\chi=d$ 的集合：任一与该集合分离的紧集上的被积式，比取到更高值的非空开集上的被积式按指数比例小，后者具有正 Haar 测度。由连续性，
$$
c_N(\rho)/c_N(1)=\frac{\int F_N\bar\chi\,dg}{\int F_N\,dg}\longrightarrow d .
$$
若 $d>1$，取足够大的 $N$ 并令 $f=F_N$。

若 $d=1$ 且 $\rho\ne\bar\rho$，利用 $F_N$ 为实函数，$c_N(\rho)=c_N(\bar\rho)$。令 $f=F_N+c_N(\rho)(\chi-\bar\chi)$，则只将 $\bar\rho$ 的重数转移给 $\rho$，不影响实部，也不改变平凡重数。比值趋于 $2$，故大 $N$ 时严格大于一。最后，非平凡自对偶一维表示可取 $f=1+\chi$，因为 $\chi$ 只取 $\pm1$；平凡表示本身取 $f=1$。二者均满足允许的等号情形。所有构造都是有限个特征标的线性组合，因而属于所述中心函数空间。

---
