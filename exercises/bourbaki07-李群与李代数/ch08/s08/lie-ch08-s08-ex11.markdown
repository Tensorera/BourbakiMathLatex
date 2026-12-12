## 题面

**第 11 题**

设基域 $k$ 的特征为零。

除非另有明确说明，李代数均假定为有限维的。

令 $\lambda \in \mathfrak{h}^*$，令 $V$ 为 $\mathfrak{g}$ 的子模且包含于 $Z(\lambda)$。证明存在 $\mu \in \mathfrak{h}^*$，使得 $V$ 包含一个简单的 $\mathfrak{g}$-子模，它同构于 $Z(\mu)$。

（令 A 为满足 V 包含一个同构于 $\nu \in \mathfrak{h}^*$ 的 $\mathfrak{g}$-子模的 $Z(\nu)$ 的集合。使用第6节的命题6，先证明 $A \neq \varnothing$。然后证明 A 是有限的，并取 A 中满足 $\mu$ 的元素 $(\mu - Q_{+}) \cap A = \{\mu\}$。）

## 解答

给 $Z(\lambda)$ 选一个非零真子模时，下降高度最小的权向量总是最高权向量；同样做法适用于任意给定非零子模 $V$。非零最高权向量 $z=uv_\lambda$ 生成一个 Verma 模：$Z(\lambda)$ 与 $U(\mathfrak n^-)$ 一一对应，而在 $U(\mathfrak n^-)$ 中用 PBW 和无零因子的伴随分次可知右乘 $u\ne0$ 是单射。故题中的 $A$ 非空，并由中心角色定理包含在有限集合 $W(\lambda+\rho)-\rho$。取 $A$ 的根序极小元 $\mu$，若相应 $Z(\mu)$ 有非零真子模，重复上述过程便在 $V$ 中嵌入更低的 $Z(\nu)$，矛盾。

---
