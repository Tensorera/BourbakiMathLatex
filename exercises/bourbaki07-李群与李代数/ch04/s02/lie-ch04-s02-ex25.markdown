## 题面

**第 25 题**

沿用习题 8 的记号。另假设对于所有 $s \in S$，指数 $q_s$ 是 $B \cap gBg^{-1}$ 在 $B$ 中的指数，并且对所有 $g \in BsB$ 该指数是有限的。

**a)** 证明对 $(\tilde{\mathbf{G}},\mathbf{B})$ 满足习题 22 的条件 (i) 和 (ii)。

**b)** 证明对于所有 $\gamma \in \Gamma$，映射 $x \mapsto \gamma x \gamma^{-1}$ 定义 Hecke 代数 $\sigma$ 的一个自同态 $\mathrm{H}_k(\mathrm{G}, \mathrm{B})$，且 $\sigma$ 只依赖于 $\omega$ 在 $\gamma$ 中的类 $\Omega = \Gamma / (\Gamma \cap \mathrm{B})$。

**c)** 令 $k[\Omega]$ 为 $\Omega$ 的群代数，$(e_{\omega})$ 为其标准基。证明从 $j$ 到 $k[\Omega] \otimes_k \mathrm{H}_k(\mathbf{G}, \mathbf{B})$ 的线性映射 $\mathrm{H}_k(\tilde{\mathrm{G}}, \mathrm{B})$ 由 $j(e_{\omega} \otimes a_{\mathrm{B}w\mathrm{B}}) = a_{\mathrm{B}\omega w\mathrm{B}}$ 定义（采用习题 22 的记号），对于 $\omega \in \Omega$ 和 $w \in W$，是双射，并且

$$
j ^ {- 1} (j (e _ {\omega} \otimes x) j (e _ {w ^ {\prime}} \otimes y)) = e _ {w w ^ {\prime}} \otimes \sigma_ {\omega} (x) y
$$

其中 $\omega, \omega' \in \Omega$，且 $x, y \in \mathrm{H}_k(\mathrm{G}, \mathrm{B})$。

## 解答

**a)** 先由习题 24 在 $G$ 内有有限性。$\widetilde G$ 的每一双陪集形如 $C(w)\gamma$，其中 $\gamma$ 正规化 $B$，并把左陪集双射到左陪集，所以有限性保持。

**b)** 正规化 $B$ 的共轭在商集上置换左陪集、双陪集，并保第 22 题卷积求和，故给出代数自同构 $\sigma_\omega$。用 $\Gamma\cap B$ 的元素作内共轭时，每个双陪集保持，其指标函数不变，故仅依赖 $\omega$。

**c)** 写 $U_\omega=a_{B\gamma}=a_{\gamma B}$（取代表 $\gamma$）。$U_\omega U_{\omega'}=U_{\omega\omega'}$，且 $U_\omega xU_\omega^{-1}=\sigma_\omega(x)$，由左陪集卷积直接检验。$j(e_\omega\otimes x)=U_\omega x$，特别 $j$ 在两组基间双射。于是按题给的基排列，乘法公式应为
$$
j^{-1}\!\left(j(e_\omega\otimes x)\,j(e_{\omega'}\otimes y)\right)
  = e_{\omega\omega'}\otimes \sigma_{\omega'^{-1}}(x)y,
$$
因为 $xU_{\omega'}=U_{\omega'}\sigma_{\omega'^{-1}}(x)$。若改用把 $e_\omega\otimes x$ 映到 $xU_\omega$ 的基排列，则公式变成 $e_{\omega\omega'}\otimes x\sigma_\omega(y)$。题面把两种顺序混写，非平凡作用时不能互换。

---
