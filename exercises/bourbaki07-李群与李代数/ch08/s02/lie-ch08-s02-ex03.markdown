## 题面

**第 3 题**

设基域 $k$ 的特征为零。

除非另有明确说明，李代数均假定为有限维的。

设 $(\mathfrak{g},\mathfrak{h})$ 是一个分裂半单李代数，R 是其根系，K 是 $\mathfrak{g}$ 的 Killing 型在 $\mathfrak{h}$ 上的限制。采用第 VI 章 §1 第 12 节的记号，有 $K = B_{R^{\vee}}$，且当 R 不可约时有 $K = 4\gamma(R)\varPhi_{R^{\vee}}$；此外，如果 R 的所有根长度相同，则

$$
\mathrm{K} (H _ {\alpha}, H _ {\alpha}) = 4 h \quad \text { for   all } \alpha \in \mathrm{R},
$$

其中 $h$ 是 $\mathrm{W}(\mathbb{R})$ 的 Coxeter 数。

例如，如果 $\mathfrak{g}$ 是 $\mathrm{E}_6, \mathrm{E}_7$ 或 $\mathrm{E}_8$ 型的单李代数，则 $\mathrm{K}(H_{\alpha}, H_{\alpha})$ 等于 48、72 或 120。

## 解答

根分解在 $\mathfrak h$ 上给
$$
K(h_1,h_2)=\sum_{\beta\in R}\beta(h_1)\beta(h_2),
$$
这正是 $B_{R^\vee}$。第 VI 章 §1 第 12 节的恒等式 $B_{R^\vee}=4\gamma(R^\vee)\Phi_{R^\vee}$，并有 $\gamma(R^\vee)=\gamma(R)$，给第二式。等长不可约时，典则根长平方为 $1/h$，$\gamma(R)=h^2$；对偶亦然，所以 $K(H_\alpha,H_\alpha)=4h$。可约时这最后一式逐不可约分量使用各自的 Coxeter 数。$E_6,E_7,E_8$ 的 Coxeter 数分别为 $12,18,30$，代入即得所列 $48,72,120$。

---
