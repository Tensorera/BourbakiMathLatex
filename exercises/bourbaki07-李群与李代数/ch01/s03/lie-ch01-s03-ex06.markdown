## 题面

**第 6 题**

设$\mathbf{K}$是一个域。令$\mathfrak{g}$为李 K-代数，$x \mapsto x_{\mathbf{M}}$是$\mathfrak{g}$的有限维表示，$(e_1, \ldots, e_n)$是$\mathbf{M}$的一组基，而$(e_1^*, \ldots, e_n^*)$是对偶基。

**(a)** 若$f$是定义在$\bigotimes^{r} \mathbf{M}$上的线性形式，则：

$$
f = \sum_ {1 \leqslant i _ {1} \dots , i _ {r} \leqslant n} f (e _ {i _ {1}} \otimes \dots \otimes e _ {i _ {r}}) (e _ {i _ {1}} ^ {*} \otimes \dots \otimes e _ {i _ {r}} ^ {*}).
$$

**(b)** 令$\beta$为定义在$\mathbf{M}$上且在$\mathfrak{g}$下不变的非退化双线性形式。令$(e_1', \ldots, e_n')$为$\mathbf{M}$的一组基，满足$\beta(e_i, e_j') = \delta_{ij}$。令$f$为定义在$\bigotimes^r \mathbf{M}$上的不变线性形式。由 (a) 推出：

$$
\sum_ {1 \leqslant i _ {1}, \dots , i _ {r} \leqslant n} f (e _ {i _ {1}} \otimes \dots \otimes e _ {i _ {r}}) (e _ {i _ {1}} ^ {\prime} \otimes \dots \otimes e _ {i _ {r}} ^ {\prime})
$$

是$\otimes$ M 中的一个不变元，且与基$(e_i)$的选择无关。

**(c)** 令 U 为 g 的包络代数，U* 为 U 的对偶空间。g 的伴随表示可延拓为表示$x \mapsto x_{\mathrm{U}}$：它在 U 上由$x_{\mathrm{U}}u = xu - ux$定义，对所有$u \in U$均成立。因此 U* 具有 g-模结构。对于 U* 中的元素 f，其为不变元的充要条件是$f(uv) = f(vu)$，对 U 中所有 u、v 均成立。

**(d)** 令$\mathfrak{h}$为$\mathfrak{g}$的有限维理想，$\gamma$为定义在$\mathfrak{g}$上的不变双线性形式，且其在$\mathfrak{h}$上的限制非退化。令$(y_i)_{1\leq i\leq n}, (y_j')_{1\leq j\leq n}$为$\mathfrak{h}$的两组基，满足$\gamma(y_i,y_j') = \delta_{ij}$。令$r$为一个$\geqslant 1$的整数。令$f$为 U 上的线性形式，满足$f(w) = f(vu)$，对 U 中所有$u,v$均成立。由 (b) 和 (c) 推出：

$$
\sum_ {1 \leqslant t _ {1}, \dots t _ {r} \leqslant n} f (y _ {t _ {1}} y _ {t _ {2}} \cdot \cdot \cdot y _ {t _ {r}}) y _ {t _ {1}} ^ {\prime} y _ {t _ {2}} ^ {\prime} \cdot \cdot \cdot y _ {t _ {r}} ^ {\prime}
$$

是 U 中心里与基$(y_{i})$的选择无关的元素。特别地，这给出了 Casimir 元。

**(e)** 令$\theta$为$\{1, \ldots, r\}$的一个置换。用类似的论证证明：

$$
\sum_ {1 \leqslant i _ {1}, \dots i _ {r} \leqslant n} f (y _ {i _ {\theta (1)}} y _ {i _ {\theta (2)}} \dots y _ {i _ {\theta (r)}}) y _ {i _ {1}} ^ {\prime} y _ {i _ {2}} ^ {\prime} \dots y _ {i _ {r}} ^ {\prime}
$$

是 U 中心里与基$(y_{i})$的选择无关的元素。

## 解答

**(a)** 两组张量分别组成张量幂及其对偶的对偶基，故线性形式按这些对偶基展开即得公式。

**(b)** $v\mapsto\beta(-,v)$ 是 $M\to M^*$ 的线性同构。它是 $\mathfrak g$-同态，因为 $\beta(xu,v)+\beta(u,xv)=0$。逆同构把 $e_i^*$ 送到 $e_i'$。对（a）施其 $r$ 次张量幂即得所列元素，因此它不变且构造与基无关。

**(c)** 不变等价于 $f(xu)=f(ux)$ 对 $x\in\mathfrak g,\ u\in U$ 成立。因为 $\mathfrak g$ 及 $1$ 生成 $U$，将一个生成元乘积的首字母逐个移至末尾便得 $f(vu)=f(uv)$ 对任意 $u,v\in U$ 成立。反向直接取 $x\in\mathfrak g$ 即可。

**(d)** 题面 $f(w)=f(vu)$ 应为 $f(uv)=f(vu)$。从 $\mathfrak h^{\otimes r}$ 到 $U$ 的乘法映射是 $\mathfrak g$-同态，因为伴随作用满足 Leibniz 法则。将 $f$ 沿此映射拉回，由（c）得不变线性形式，再沿（b）的同构得到不变张量，乘到 $U$ 就是题给元素。不变亦即和各 $x\in\mathfrak g$ 对易，故此元素在中心。取 $r=2$ 且 $f$ 为有限维表示的迹，当 $\gamma(y_i,y'_j)=\delta_{ij}$ 是此迹配对时，公式给出 $\sum_i y_i'y_i$，即相应 Casimir 元。

**(e)** 将乘法映射在前面与 $\theta$ 的置换因子映射复合，仍是 $\mathfrak g$-同态。因而前一问的构造逐字适用，并给出新的题给公式。

---
