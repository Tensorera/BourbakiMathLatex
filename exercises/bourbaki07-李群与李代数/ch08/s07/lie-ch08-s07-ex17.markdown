## 题面

**第 17 题**

设基域 $k$ 的特征为零。

除非另有明确说明，李代数均假定为有限维的。

所考察的所有 g-模（习题14和15中的模除外）均假定为有限维的。

令 $\lambda, \mu \in \mathrm{P}_{++}$ 和 $\alpha \in \mathrm{B}$ 满足 $\lambda(H_{\alpha}) \geq 1$ 且 $\mu(H_{\alpha}) \geq 1$。令 $\mathrm{F} = \mathrm{E}(\lambda) \otimes \mathrm{E}(\mu)$。

**a)** 证明 $\dim \mathrm{F}^{\lambda +\mu} = 1$，且 $\dim \mathrm{F}^{\lambda +\mu -\alpha} = 2$。

**b)** 证明 $X_{\alpha}: F^{\lambda+\mu-\alpha} \to F^{\lambda+\mu}$ 是满射，且其核中的非零元素是本原元（注意，若 $\beta \in B$ 异于 $\alpha$，则 $\lambda + \mu - \alpha + \beta$ 不是 F 的权）。

**c)** 推出 $\mathrm{E}(\lambda)\otimes\mathrm{E}(\mu)$ 含有唯一一个同构于

$$
\mathrm{E} (\lambda + \mu - \alpha).
$$

**d)** 证明 $\mathbf{S}^{2}(\mathrm{E}(\lambda))$（分别地，$\bigwedge^{2}\mathrm{E}(\lambda)$）含有唯一一个同构于 $\mathrm{E}(2\lambda)$（分别地，同构于 $\mathrm{E}(2\lambda-\alpha)$）的子模。

## 解答

**a)** 两因子的权下降都是非负单根和。因此最高权只由两个最高权相加，此处一维；下降恰一条 $\alpha$ 时只有两个分配方式，各处秩一权空间一维，维数为二。

**b)** 对基 $X_{-\alpha}v_\lambda\otimes v_\mu$、$v_\lambda\otimes X_{-\alpha}v_\mu$，$X_\alpha$ 的两个系数为 $-\lambda(H_\alpha)$、$-\mu(H_\alpha)$，故满射。其核的一维被其他正单根算子杀掉，因为相应目标不是权。

**c)** 这条原始线给出唯一该最高权的单子模；唯一性由最高权重数一得出。

**d)** $\lambda=\mu$ 时翻转因子。最高权线为对称，下降 $\alpha$ 的原始线由两个基向量之差张成，为交替。

---
