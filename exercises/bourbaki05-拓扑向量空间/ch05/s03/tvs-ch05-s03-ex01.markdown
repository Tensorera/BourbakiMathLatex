## 题面

设 E 是希尔伯特空间。证明双线性映射 $(u, v) \mapsto uv$（从 $\hat{\mathbf{S}}^{m}(\mathrm{E}) \times \hat{\mathbf{S}}^{n}(\mathrm{E})$ 到 $\hat{\mathbf{S}}^{m+n}(\mathrm{E})$ 中）是连续的，且其范数等于 $\left(\frac{(m+n)!}{m! n!}\right)^{1/2}$。（为看出这个范数以 $\left(\frac{(m+n)!}{m! n!}\right)^{1/2}$ 为上界，按外代数的情形论证（V, p. 35）。由此推出：当 E 不恰好是 0 时，$\mathbf{S}(\mathrm{E})$ 中的乘法不能连续地延拓到 $\hat{\mathbf{S}}(\mathrm{E})$。

## 解答

在次数 $j$ 的对称张量中，将普通 Hilbert 张量的对称投影记为 $\operatorname{Sym}_j$。本书的对称幂内积约定使代数积映入普通对称张量的等距识别带因子 $\sqrt{j!}$（可在对任一标准正交基的单项式上核对）。因此在这些等距坐标下，乘法为
$$
(U,V)\longmapsto
\sqrt{\frac{(m+n)!}{m!\,n!}}\operatorname{Sym}_{m+n}(U\otimes V).
$$
正交投影是收缩，张量范数为乘积，给上界并延拓。取一个单位向量 $e$，令 $U=e^{\otimes m}$、$V=e^{\otimes n}$，对称化不变，故这个上界恰取到。若 $E=0$ 且存在正次数，零双线性映射的范数为零，等号须作此平凡例外（零次取标量）。当 $E\ne0$，令 $m=n\to\infty$，这些范数无界；若总 Hilbert 直和上的乘法连续，其统一双线性界也适用于各齐次分量，矛盾。

---
