## 题面

**第 14 题** ¶

设基域 $k$ 的特征为零。

除非另有明确说明，李代数均假定为有限维的。

所考察的所有 g-模（习题14和15中的模除外）均假定为有限维的。

令 $\lambda \in \mathrm{P}_{++}$，令 $\mathrm{F}_{\lambda}$ 为 $Z(\lambda)$ 的最大真子模，令 $v$ 为 $Z(\lambda)$ 中权为 $\lambda$ 的本原元，参见~§6第3节。证明

$$
\mathrm{F} _ {\lambda} = \sum_ {\alpha \in \mathrm{B}} \mathrm{U} (\mathfrak {g}) X _ {- \alpha} ^ {\lambda (H _ {\alpha}) + 1} v = \sum_ {\alpha \in \mathrm{B}} \mathrm{U} (\mathfrak {n} _ {-}) X _ {- \alpha} ^ {\lambda (H _ {\alpha}) + 1} v.
$$

## 解答

置 $m_\alpha=\lambda(H_\alpha)$。由秩一公式，$X_{-\alpha}^{m_\alpha+1}v$ 被 $X_\alpha$ 杀掉；它也被其余正单根算子杀掉，因为它们与 $X_{-\alpha}$ 交换。这些向量都是最高权向量，故由 PBW 它们生成的各子模可只用 $U(\mathfrak n^-)$ 生成。其和 $N$ 在单商中为零，由秩一最高权链可见。

在 $Z(\lambda)/N$ 中，正、负单根算子都局部幂零：在生成元上如此，在 $uv$ 上使用 $\operatorname{ad}(X_{\pm\alpha})$ 在 $U$ 上局部幂零及反复交换的公式。每个单根秩一作用因此局部有限，其指数反射表明权集合 Weyl 不变。它包含在 $\lambda-Q_+$ 的所有 Weyl 变换之交，按习题 1 的支撑泛函论证此交有界。每个权空间由有限多个 PBW 单项式给出，故商有限维。完全可约性与此商由唯一一维最高权空间生成，给出其为 $E(\lambda)$。因而 $N=F_\lambda$。

---
