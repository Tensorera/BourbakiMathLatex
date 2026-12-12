## 题面

**第 3 题**

设基域 $k$ 的特征为零。

除非另有明确说明，李代数均假定为有限维的。

令 $\mathfrak{h}$ 为 $\mathfrak{g}$ 的分裂嘉当子代数，$\mathfrak{b}$ 为 $(\mathfrak{g},\mathfrak{h})$ 的 Borel 子代数，$\mathfrak{n} = [\mathfrak{b},\mathfrak{b}]$，且 $N = \exp \operatorname{ad}_{\mathfrak{g}}\mathfrak{n}$。则

$$
\operatorname{Aut} (\mathfrak {g}) = \mathrm{N}. \operatorname{Aut} (\mathfrak {g}, \mathfrak {h}). \mathrm{N}.
$$

(设 $s \in \operatorname{Aut}(\mathfrak{g})$。将§3第3节的命题10应用于 $\mathfrak{b} \cap s(\mathfrak{b})$，然后应用第VII章§3第4节的定理3。）

## 解答

任取 $s\in\operatorname{Aut}(\mathfrak g)$。由 §3 命题 10，$\mathfrak b\cap s\mathfrak b$ 含有分裂 Cartan $\mathfrak t$。在 $\mathfrak b$ 中，$\mathfrak t,\mathfrak h$ 可由其幂零根基的指数共轭，故取 $n_1\in N$ 使 $n_1\mathfrak t=\mathfrak h$。同样 $s^{-1}\mathfrak t,\mathfrak h$ 均在 $\mathfrak b$，取 $n_2\in N$ 使 $n_2\mathfrak h=s^{-1}\mathfrak t$。于是 $n_1sn_2$ 保持 $\mathfrak h$，写回 $s$ 即所求乘积分解。反向包含显然。

---
