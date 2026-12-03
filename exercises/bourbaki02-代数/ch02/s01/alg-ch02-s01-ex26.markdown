## 题面

设 E 是一个自由 A-模，其基至少包含两个元素。

(a) 证明：E到自身的每一个半线性映射（相对于A的一个自同构），若它与E的所有自同构可交换，则它必为一个位似映射 $x \mapsto \alpha x (\alpha \in \mathbf{A})$ .

(b) 由 (a) 推出， $\operatorname{End}_{\mathbf{A}}(\mathbf{E})$ 的中心是中心位似环，同构于 A 的中心。

(c) 由 (a) 推出，群 $\mathbf{GL}(\mathbf{E})$ 的中心是 E 的可逆中心位似的群，它同构于 A 的中心中可逆元素组成的乘法群。

## 解答

设 $(e_i)_{i\in I}$ 是 $E$ 的一组基，以下以左模记法书写。对 $i\ne j$ 和 $c\in A$，令 $T_{ij}(c)$ 为把 $e_j$ 送到 $ce_i$、把其余基元送到零的线性映射。它的平方为零，故 $1+T_{ij}(c)$ 是自同构，逆为 $1-T_{ij}(c)$。

**(a)** 设 $f$ 相对于 $\sigma\in\operatorname{Aut}(A)$ 半线性，并与每个自同构交换。由加法性，它也与每个 $T_{ij}(c)$ 交换。对每个 $i$ 取 $j\ne i$，因 $Ae_i$ 是 $T_{ij}(1)$ 的像，$f$ 保持这个子模。写 $f(e_i)=\alpha_i e_i$。把 $fT_{ij}(1)=T_{ij}(1)f$ 应用于 $e_j$，得到 $\alpha_i=\alpha_j$，记共同值为 $\alpha$。

对一般 $c$ 应用同一交换关系，得到 $\sigma(c)\alpha=\alpha c$。因此

$$
f\Bigl(\sum_i x_i e_i\Bigr)=\sum_i\sigma(x_i)\alpha e_i
=\sum_i\alpha x_i e_i=\alpha\sum_i x_i e_i.
$$

这就是题求位似。

**(b)** 若 $f$ 是 $\operatorname{End}_A(E)$ 的中心元，则由 (a) 是上述位似。此时 $\sigma=\operatorname{id}$，故 $\alpha$ 属于 $A$ 的中心。反过来，中心标量定义线性映射，且与所有线性映射交换。标量的加法、乘法与位似的加法、复合一致，且由基元上的值可恢复标量，故得环同构。

**(c)** 若 $f\in\operatorname{GL}(E)$ 在群中心，仍由 (a) 得 $f(x)=\alpha x$ 且 $\alpha$ 中心。$f^{-1}$ 也在群中心，所以是某中心标量 $\beta$ 的位似。互逆性在基元上给出 $\alpha\beta=\beta\alpha=1$。反过来，中心可逆标量的位似是群中心元，故得到所述乘法群同构。

---
