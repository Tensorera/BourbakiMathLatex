## 题面

**第 5 题**

设 K 是一个特征为 0 的域。令 V 为有限维 K-向量空间，$\mathfrak{g} = \mathfrak{sl}(V)$，U 为 $\mathfrak{g}$ 的包络代数，$U_n$ 是 U 中滤子不超过 $\leqslant n$ 的元素集合；$U^n$ 是 U 中阶数为 $n$ 的、在 $\mathfrak{g}$ 上定义的齐次对称张量的像，且$(\alpha_1, \ldots, \alpha_m)$ 是向量空间 g 的一组基。令 $W_{s} = \bigotimes^{s} V$。g 的恒等表示在 $W_{s}$ 上定义了 g 的一个表示，并将其延拓为同态 $\pi_s$，从 U 到代数 $M_s = \mathcal{L}(W_s)$。

**(a)** 令$M_{s}^{\prime}$为由$M_{s}$中形如$\beta_{1} \otimes \beta_{2} \otimes \cdots \otimes \beta_{s}$的元素生成的子空间，其中$\beta_{i} \in \mathcal{L}(V)$，且$\beta_{i} = 1$对至少一个 i 等于 1。令 z 为$U_{s}$中的一个元素，并记其$z_{0} = \sum_{1 \leqslant i_{1}, \ldots, i_{s} \leqslant m} a_{i_{1} \ldots i_{s}} \alpha_{i_{1}} \ldots \alpha_{i_{s}}$为$U^{s}$中的分量；其中$a_{i_{1} \ldots i_{s}}$关于指标置换是对称的。证明

$$
\pi_ {s} (z) \equiv s! \sum_ {1 \leqslant i _ {1}, \dots , i _ {s} \leqslant m} a _ {i _ {1} \dots i _ {s}} \alpha_ {i _ {1}} \otimes \dots \otimes \alpha_ {i _ {s}} \pmod {\mathrm{M} _ {s} ^ {\prime}}.
$$

**(b)** 由 (a) 推出，对任意$z \in \mathbf{U}$，存在一个有限维表示$\pi$，其作用于$\mathbf{U}$满足$\pi(z) \neq 0$不为 0。（关于本题的后续内容，参见 § 7，习题 3。）

## 解答

**(a)** 在 $W_s$ 上，$\alpha_i$ 作用为在各槽位施 $\alpha_i$ 的和。展开长度小于 $s$ 的乘积时，至少有一个槽位未被用到，故落在 $M_s'$。在长度等于 $s$ 的乘积中，只有把 $s$ 个因子双射分配到 $s$ 槽位的项存留。对称系数使这些 $s!$ 个分配都给出同一个张量和，故得所求同余。

**(b)** 设 $z\ne0$，取其最低滤过指标 $s$。PBW 及特征零下的对称化表明，题设的 $z_0$ 是非零的。若 $V\ne0$，则 $\operatorname{End}(V)=KI\oplus\mathfrak{sl}(V)$，因为 $\operatorname{Tr}I=\dim V\ne0$ 于 $K$。张量分解由此给出 $M_s=\mathfrak g^{\otimes s}\oplus M_s'$。所以（a）中存留在 $\mathfrak g^{\otimes s}$ 的非零分量给出 $\pi_s(z)\ne0$。$s=0$ 或 $V=0$ 时，标量用一维平凡表示即可。题面结论当然以 $z\ne0$ 为前提。

---
