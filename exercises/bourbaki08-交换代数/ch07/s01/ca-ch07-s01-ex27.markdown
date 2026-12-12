## 题面

**第 27 题**

在习题 22 中取 $\Gamma$ 为族 $(\Gamma_{\iota})_{\iota\in I}$ 的直和，其中 $\Gamma_{\iota}$ 是加法群 $\mathbf{R}$ 的子群。证明习题 22 (b) 中定义的环 $\mathbf{B}$ 是具有有限特征且为实型的整环，并且是 $\mathbf{B}$ 的一族本性赋值环的交；此外，每个素理想 $\neq 0$ 的 $\mathbf{B}$ 都是极大理想。

## 解答

记 $\phi_\iota$ 为习题 22 的格值映射的坐标。它是相应坐标支集的最小值，故为秩一赋值（零坐标因子可略去）。$B$ 是这些赋值环的交，且每个 $\phi(r)\in\bigoplus_\iota\Gamma_\iota$ 只有有限支集，故有有限特征且为实型。令 $\mathfrak p_\iota=\{x\in B:\phi_\iota(x)>0\}\cup\{0\}$。若 $x$ 在第 $\iota$ 个赋值环内，可取一单项式 $s$，令其指数在 $\iota$ 坐标为零，在另外有限个取负值的坐标恰补足 $x$ 的负值，其余为零。则 $s\in B\setminus\mathfrak p_\iota$ 且 $sx\in B$，所以 $B_{\mathfrak p_\iota}$ 恰是该赋值环。

每个非零 $x\in B$ 等于单位乘以指数 $\phi(x)$ 的单项式；该指数又可按有限支集拆为仅有一个正坐标的指数。故任何非零素理想包含某个只有第 $\iota$ 个值为正的单项式 $u$。对任意 $b\in\mathfrak p_\iota$，取大 $n$ 使 $\phi_\iota(b^n)\ge\phi_\iota(u)$，则其全部坐标也不小于 $\phi(u)$，故 $u\mid b^n$，从而该素理想包含 $\mathfrak p_\iota$。若它严格更大，取其内一个 $\iota$ 值为零的非零元并按坐标分解，就还会得到一个只有第 $j\ne\iota$ 个值为正的单项式 $v$。但 $u+v$ 的每个坐标的最小值为零（两单项式不同，不发生抵消），故 $u+v$ 为单位，矛盾。因此该素理想就是 $\mathfrak p_\iota$，且后者没有更大的真素理想，必为极大。

---
