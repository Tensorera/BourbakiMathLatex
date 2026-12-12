## 题面

**第 4 题**

设 $\mathbf{K}$ 是 $\mathbf{Q}_p$ 的二次扩张，且 $\omega \in \mathbf{K} - \mathbf{Q}_p$。令 $\mathrm{G} = \mathbf{Q}_p + \mathbf{Z}_p\omega$，将其视为 $\mathbf{K}$ 上的李群。 $\mathrm{G}$ 的自同构全是 $(x,y)\mapsto (\lambda x,y)$，其中 $\lambda$ 在 $\mathbf{Z}_p$ 中可逆。这些自同构不能在 $\mathbf{K}$ 上被赋予具有定理 1 所述性质的李群结构。

## 解答

$G=\mathbb Q_p+\mathbb Z_p\omega$ 是 $K$ 的开加法子群，$L(G)=K$。设 $f$ 是 $K$-解析自同构，则其微分为乘某个 $\lambda\in K^\times$。加性给出 $f(z)=\lambda z$ 在单位邻域成立：解析展开的导数由加性为常数，故只有一次项。对任意 $z$，在 $p^nz$ 足够小时用 $p^nf(z)=f(p^nz)$，推出该式全局成立。写 $\lambda=a+b\omega$，$a,b\in\mathbb Q_p$。$\lambda\mathbb Q_p\subset G$ 强制 $b\mathbb Q_p\subset\mathbb Z_p$，故 $b=0$。再用 $\lambda G=G$，得 $\lambda\mathbb Z_p=\mathbb Z_p$，即 $\lambda\in\mathbb Z_p^\times$；反之每个这样的乘法都是自同构。若 $(x,y)$ 表示 $x+y\omega$，正确公式是 $(x,y)\mapsto(\lambda x,\lambda y)$；题面保留第二坐标的公式除 $\lambda=1$ 外不具 $K$-线性微分。

若存在定理 1 中的 $K$-李群结构，则由解析作用，在 $1\in G$ 求值给出解析映射 $\operatorname{Aut}(G)\to K$，它单射，且像为 $\mathbb Z_p^\times\subset\mathbb Q_p$。任何像包含在 $\mathbb Q_p$ 中的 $K$-解析函数都局部常值：沿任意切方向用 $\mathbb Q_p$ 中趋零的参数求导，因 $\mathbb Q_p$ 闭而知微分的像仍在 $\mathbb Q_p$；但微分是 $K$-线性的，只能为零。特征零下由局部幂级数可知函数局部常值。单射性于是迫使自同构群离散。另一方面，定理 1(vi) 的紧收敛拓扑在此正是 $\mathbb Z_p^\times$ 的通常拓扑：在 $1$ 处求值连续，反过来标量及其逆的收敛保证在每个紧集上一致收敛。这一拓扑非离散，矛盾。

---
