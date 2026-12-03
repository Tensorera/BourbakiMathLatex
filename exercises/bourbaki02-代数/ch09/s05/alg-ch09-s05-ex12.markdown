## 题面

\* 设 A 是一个交换域，E 是 A 上偶数维 $n=2m$ 的向量空间，$\Phi$ 是 E 上的一个非退化交错双线性型。证明：对每个相似变换 $u$ （关于型 $\Phi$ ； $\S 6$ ，第 5 小节），若其乘子为 $\alpha$ ，我们有 det $u=\alpha^{m}$ （利用公式 (7)）。\*

## 解答

令 $R$ 为 $\Phi$ 的 Gram 矩阵、$U$ 为 $u$ 的矩阵。相似条件为 $U^{\mathsf T}RU=\alpha R$，所以用齐次性及 (7) 得
$$
(\det U)\operatorname{Pf}(R)=\operatorname{Pf}(\alpha R)=\alpha^m\operatorname{Pf}(R).
$$
因 $R$ 非退化，$\operatorname{Pf}(R)^2=\det R\ne0$，消去即得 $\det u=\alpha^m$。

---
