## 题面

**第 7 题** ¶

设基域 $k$ 的特征为零。

除非另有明确说明，李代数均假定为有限维的。

以下所考虑的所有 g-模都假设为有限维的。

沿用定理2证明中的记号。

**a)** 证明

$$
f _ {\rho} (\mathrm{J} (e ^ {\mu})) = \prod_ {\alpha \in \mathrm{R} _ {+}} (e ^ {(\mu | \alpha) \mathrm{T} / 2} - e ^ {- (\mu | \alpha) \mathrm{T} / 2}).
$$

**b)** 取 $(\cdot |\cdot)$ 为典则双线性形式 $\varPhi_{\mathrm{R}}$（第VI章§1第12节）。证明

$$
f _ {\rho} (\mathrm{J} (e ^ {\mu})) \equiv d _ {\mu} \mathrm{T} ^ {\mathrm{N}} \left(1 + \frac {\mathrm{T} ^ {2}}{48} (\mu | \mu)\right) \pmod {\mathrm{T} ^ {\mathrm{N} + 3} \mathbf {R} [ [ \mathrm{T} ] ]},
$$

其中 $d_{\mu} = \prod_{\alpha \in \mathrm{R}_{+}}(\mu |\alpha)$。

**c)** 由 b) 以及等式 $\mathrm{J}(e^{\lambda+\rho})=\mathrm{ch}(\mathrm{E}).\mathrm{J}(e^{\rho})$，推出公式

$$
\sum_ {\mu \in \mathrm{P}} (\mu | \rho) ^ {2} \dim \mathrm{E} ^ {\mu} = \frac {\dim \mathrm{E}}{24} (\lambda | \lambda + 2 \rho).
$$

$d$ ) 假设 $\mathfrak{g}$ 是单的。证明 $(\rho |\rho) = \dim \mathfrak{g} / 24$。（在 $c$ 为 R 的最高根时应用 $\lambda$，并使用§6的习题3。）

## 解答

**a)** $f_\rho(e^\eta)=\exp((\eta|\rho)T)$。在 $J$ 中把 $w$ 换成 $w^{-1}$，可将 $\mu$ 与 $\rho$ 的角色交换。再对 $J(e^\rho)$ 用分母乘积式，得 $\prod_{\alpha>0}(\exp((\mu|\alpha)T/2)-\exp(-(\mu|\alpha)T/2))$。

**b)** 每个因子为 $aT(1+a^2T^2/24)+O(T^5)$，其中 $a=(\mu|\alpha)$。典则对偶型满足 $\sum_{\alpha\in R}(\mu|\alpha)^2=(\mu|\mu)$，因为 Cartan 上的 Killing 型是根的平方和。对正根只取一半，得到题给二阶项。

**c)** 对 $f_\rho(J(e^{\lambda+\rho}))=f_\rho(\mathrm{ch}\,E)f_\rho(d)$ 比较 $T^N$ 与 $T^{N+2}$。令 $D=\dim E=d_{\lambda+\rho}/d_\rho$。角色的一次项为零，因为权的重数 Weyl 不变。二次项是 $\frac12\sum_\mu(\mu|\rho)^2\dim E_\mu$，由两边展开得 $D(\|\lambda+\rho\|^2-\|\rho\|^2)/48$。

**d)** 伴随模的非零权正好是根，各重数一。故左边为 $(\rho|\rho)$。用 §6 习题 3，右边为 $\dim\mathfrak g/24$。

---
