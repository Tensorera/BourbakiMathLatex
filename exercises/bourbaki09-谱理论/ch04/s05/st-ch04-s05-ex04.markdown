## 题面

除非另有说明，以下的希尔伯特空间均假定为复空间。

设 E 为希尔伯特空间，u 为 E 上的一个自伴部分算子。映射 $\sigma\colon f\mapsto f(u)$ （从 $\mathcal{L}_{\mathrm{u}}^{\infty}(\mathrm{Sp}(u))$ 到 $\mathcal{L}(\mathrm{E})$ ）是满足下列三个条件的唯一的对合代数态射：

**(i)** $\| \sigma (f)\| \leqslant \| f\|_{\infty}$ 对所有 $f\in \mathcal{L}_{\mathrm{u}}^{\infty}(\mathrm{Sp}(u))$ 成立

**(ii)** 若 $(f_n)_{n\in \mathbf{N}}$ 是 $\mathcal{L}_{\mathrm{u}}^{\infty}(\mathrm{Sp}(u))$ 中的有界序列，且 $f_{n}(t)\to f(t)$ 对所有 $t\in \mathrm{Sp}(u)$ 成立，则 $\sigma (f_n)\rightarrow \sigma (f)$ 在赋有逐点收敛拓扑的 $\mathcal{L}(\mathrm{E})$ 中成立。

**(iii)** 若 $(f_n)_{n\in \mathbf{N}}$ 是 $\mathcal{L}_{\mathrm{u}}^{\infty}(\mathrm{Sp}(u))$ 中的序列，满足 $|f_n(t)|\leqslant |t|$ 且 $f_{n}(t)\to t$ 对所有 $t\in \mathrm{Sp}(u)$ 成立，则 $u(x) = \lim \sigma (f_n)(x)$ 对所有 $x\in \mathrm{dom}(u)$ 成立。

## 解答

谱积分给出存在性。(i) 是一致范数估计，(ii) 与 (iii) 分别来自对每个向量的谱测度作支配收敛；在 (iii) 中支配函数为 $4|t|^2$，在定义域上的向量测度下可积。

设 $\sigma$ 是另一满足条件的含单位对合代数态射。取 $\lambda\notin\mathbb R$，写 $g(t)=(\lambda-t)^{-1}$、$f_n(t)=t\mathbf1_{[-n,n]}(t)$。$g f_n$ 一致有界，逐点收敛到 $tg=\lambda g-1$。对 $x\in\operatorname{dom}u$，用 (ii)、(iii) 在 $\sigma(g f_n)x=\sigma(g)\sigma(f_n)x$ 两边取极限，得到
$$
\sigma(g)(\lambda-u)x=x.
$$
因 $\lambda-u$ 满射，$\sigma(g)=R(u,\lambda)=g(u)$。这些预解函数及常数所生成的对合代数在谱的一点紧化上分离点，由 Stone–Weierstrass 定理一致稠密，故 $\sigma$ 与谱积分在这些连续函数上一致。

接着，以连续函数的有界逐点逼近取得开集特征函数，并由单调类方法与 (ii) 得到所有 Borel 集的特征函数。具体地，得一致的集合类含开集，且对补集和可数不交并封闭，因此包含 Borel 集。要及于普遍可测集 $T$，对每个 $x$ 比较由 $\langle x,\sigma(\mathbf1_T)x\rangle$ 定义的有限正测度和 $x$ 的谱测度。它们在 Borel 集上一致，而普遍可测的 $T$ 在该 Borel 测度的完备化中，故可夹在两 Borel 集之间且两者相差零测。由单调性可得两二次型相等，再由极化知对应投影相等。最后用简单函数一致逼近任意有界普遍可测函数，并应用 (i)，得到唯一性。

---
