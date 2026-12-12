## 题面

**第 2 题**

设基域 $k$ 的特征为零。

除非另有明确说明，李代数均假定为有限维的。

以下所考虑的所有 g-模都假设为有限维的。

证明 $d$ 上存在唯一的多项式函数 $\mathfrak{h}^*$，使得对所有 $d(\lambda) = \dim \mathrm{E}(\lambda)$，都有 $\lambda \in \mathrm{P}_{++}$；其次数为 $\operatorname{Card}(\mathrm{R}_+)$。有

$$
d (w \lambda - \rho) = \varepsilon (w) d (\lambda - \rho) \quad \text { if } w \in W, \lambda \in \mathfrak {h} ^ {*}.
$$

特别地，函数 $\lambda \mapsto d(\lambda - \rho)^2$ 在 W 下不变。推出 $u$ 的中心中存在唯一元素 $\mathrm{U}(\mathfrak{g})$，使得对所有 $\chi_{\lambda}(u) = d(\lambda)^2$，都有 $\lambda \in \mathfrak{h}^*$（应用§8第5节的定理2）。当 $\mathfrak{g} = \mathfrak{sl}(2,k)$ 时，有 $u = C + 1$，其中 $C$ 是§1习题1中定义的元素。

## 解答

所求多项式是
$$
d(\lambda)=\prod_{\alpha>0}\frac{(\lambda+\rho)(H_\alpha)}{\rho(H_\alpha)}.
$$
占优整格点稠密，故唯一。用 Weyl 群置换全部逆根，正根乘积每经过一个单反射变号，故 $d(w\lambda-\rho)=\epsilon(w)d(\lambda-\rho)$。平方后不变，由 Harish–Chandra 同构存在唯一题述中心元。对秩一，令 $m=\lambda(H)$，则 $d(\lambda)^2=(m+1)^2$；§1 习题 1 的 $C$ 的标量是 $m(m+2)$，所以该元为 $C+1$。

---
