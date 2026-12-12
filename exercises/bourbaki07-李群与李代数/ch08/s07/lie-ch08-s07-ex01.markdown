## 题面

**第 1 题**

设基域 $k$ 的特征为零。

除非另有明确说明，李代数均假定为有限维的。

所考察的所有 g-模（习题14和15中的模除外）均假定为有限维的。

令 $\omega \in \mathrm{P}_{++}$；以 $\mathrm{S}(\omega)$ 表示 $\mathrm{E}(\omega)$ 的权集，换言之，它是包含 $\omega$ 的最小 R-饱和子集（命题5）。若 $\lambda \in \mathrm{S}(\omega)$，则有 $\lambda \equiv \omega$（mod. Q）。反之，令 $\lambda \in \mathrm{P}$ 满足 $\lambda \equiv \omega$（mod. Q)；证明下列性质等价：

**(i)** $\lambda \in S(\omega);$

**(ii)** $\omega - w\lambda \in Q_{+}$ 对所有 $w \in W$ 均成立；

**(iii)** $\lambda$ 属于 W 的 $\omega$ 在 $\mathfrak{h}_{\mathbf{R}}^{*}$ 中的凸包。

（为证明 (iii) $\Longrightarrow$ (ii)，注意 $\omega - w\omega$ 是 $\mathrm{R}_{+}$ 中元素的系数 $\geq 0$ 的线性组合；由凸性推出 $\omega - w\lambda$ 也有同样的性质；由于 $\omega - w\lambda$ 属于 Q，这意味着 $\omega - w\lambda \in \mathrm{Q}_{+}$。为证明 (ii) $\Longrightarrow$ (i)，选取 $w$ 使得 $w\lambda \in \mathrm{P}_{++}$，并应用命题3的推论2。(i) $\Longrightarrow$ (iii) 的蕴含是直接的。）

## 解答

由权的 Weyl 不变性和最高权性质，(i) 蕴涵 (ii)。取 $w$ 使 $w\lambda$ 占优，(ii) 给 $w\lambda\le\omega$，占优权的饱和定理给 $w\lambda$ 是权，故 $\lambda$ 也是权。对任何 $w$，$\omega-w\omega$ 属于正单根锥，因此对凸包内的 $\lambda$，$\omega-w\lambda$ 也属于此锥；它又在 $Q$ 内，故属于 $Q_+$。最后，令 $x$ 为任意实线性泛函，可用 Weyl 群把 $x$ 送入占优对偶室。在那里由 (ii) 有 $x(w\lambda)\le x(\omega)$。故在原坐标 $x(\lambda)\le\max_w x(w\omega)$，由分离定理得 (iii)。

---
