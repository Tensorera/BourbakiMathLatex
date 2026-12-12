## 题面

**第 15 题**

设基域 $k$ 的特征为零。

除非另有明确说明，李代数均假定为有限维的。

以下所考虑的所有 g-模都假设为有限维的。

置 $\mathrm{N} = \mathrm{Card}(\mathrm{R}_{+})$，$c = \prod_{\alpha \in \mathrm{R}_{+}} \langle \rho, H_{\alpha} \rangle$，并置 $d(\lambda) = \dim \mathrm{E}(\lambda)$（对 $\lambda \in \mathrm{P}_{++}$）。证明对任意实数 $s > 0$，

$$
\sum_ {\lambda \in \mathrm{P} _ {+ +}} d (\lambda) ^ {- s} \leq \frac {1}{c} \left(\sum_ {m = 1} ^ {\infty} m ^ {- s}\right) ^ {\mathrm{N}}.
$$

由此推出 $\sum_{\lambda \in \mathrm{P}_{+ + }}d(\lambda)^{-s} <   + \infty$，若 $s > 1$

## 解答

题给 $1/c$ 的常数一般不成立。若 $c>1$（例如 $A_2$），当 $s\to+\infty$ 时右边趋于 $1/c<1$，左边仅零最高权就贡献 $1$。可从维数公式得到更直接的收敛界：
$$
d(\lambda)=\prod_{\alpha>0}
\frac{(\lambda+\rho)(H_\alpha)}{\rho(H_\alpha)}
\ \ge\ \prod_{\alpha\in B}(\lambda(H_\alpha)+1).
$$
因为每个因子都至少为一，而单根的分母为一。对独立的各非负整数 $\lambda(H_\alpha)$ 求和，得到 $\sum_\lambda d(\lambda)^{-s}\le\zeta(s)^{|B|}\le\zeta(s)^N$，故 $s>1$ 时收敛。保留所有正根的分子并用坐标映射的单射性，也得原式常数改为 $c^s$ 后的版本。

---
