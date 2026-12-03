## 题面

**第 19 题**

在习题 1 至 27 中，p 表示一个固定的素数。若 A 是一个环，则维特向量环 W(A) 指的是依附于素数 p 的那个维特向量环。

设 K 是特征为 p 的域，P 是它的素子域，Ω 是 K 的一个代数闭包。我们以 $\wp$ 表示自同态 $x \mapsto Fx - x$（群 $\mathrm{W}(\Omega)$ 的自同态），并且对每个整数 $n \geqslant 1$，也以它表示该自同态通过过渡到商而在 $\mathrm{W}_{n}(\Omega)$ 上诱导的自同态。

**a)** 我们固定一个整数 $n \geqslant 1$。$\wp$ 作为 $\mathrm{W}(\Omega)$（相应地，$\mathrm{W}_{n}(\Omega)$）的自同态，保持 $\mathrm{W}(\mathrm{K})$（相应地，$\mathrm{W}_{n}(\mathrm{K})$）稳定，其核为 $\mathrm{W}(\mathrm{P})$（相应地，$\mathrm{W}_{n}(\mathrm{P})$）。

在本习题的余下部分，我们将把 $\mathbf{W}(\mathbf{P})$ 与 $\mathbf{Z}_p$、$\mathbf{W}_n(\mathbf{P})$ 与 $\mathbf{Z}/p^n\mathbf{Z}$ 等同看待（$\S 1$，第 7 目，例 3）。

**b)** 设 $\boldsymbol{a} \in W_n(\mathbf{K})$。以 V 表示位移同态 $W_n(\mathbf{K}) \to W_{n+1}(\mathbf{K})$，证明 $\boldsymbol{a} \in \wp W_n(\mathbf{K})$ 当且仅当 $Va \in \wp W_{n+1}(\mathbf{K})$。若 K 是可分闭的，则有 $\wp W_n(\mathbf{K}) = W_n(\mathbf{K})$。

**c)** 设 $\pmb{a} \in \mathbf{W}_n(\Omega)$ 满足 $\wp \pmb{a} \in \mathbf{W}_n(\mathbf{K})$。我们以 $\mathbf{K}(\pmb{a})$ 表示 $\Omega$ 的由 $\mathbf{K}$ 与分量 $a_0, \ldots, a_{n-1}$（$\pmb{a}$ 的分量）生成的子域。若 $\mathbf{A}$ 是 $\mathbf{W}_n(\mathbf{K})$ 的一个子集，则以 $\mathbf{K}(\wp^{-1}(\mathbf{A}))$ 表示 $\Omega$ 的由诸域 $\mathbf{K}(\pmb{a})$（其中 $\pmb{a}$ 取遍 $\mathbf{W}_n(\Omega)$ 中满足 $\wp \pmb{a} \in \mathbf{A}$ 的元素）生成的子扩张。

仿照 A, V, 第 87 页的推理并利用前一习题，证明以下断言：

**(i)** 设 L 是 K 在 Ω 中的伽罗瓦扩张。存在唯一的映射 $(\sigma, a) \mapsto [\sigma, a]$，它从 $\operatorname{Gal}(\mathrm{L}/\mathrm{K}) \times (\wp W_{n}(\mathrm{L}) \cap W_{n}(\mathrm{K}))/\wp W_{n}(\mathrm{K})$ 映到 $Z/p^{n}Z$ 中，使得对每个 $\sigma \in \operatorname{Gal}(\mathrm{L}/\mathrm{K})$ 与每个 $x \in W_{n}(\mathrm{L})$（满足 $\wp(x) \in W_{n}(\mathrm{K})$），若以 $\wp(x)$ 表示 $\wp(x)$ 模 $\wp W_{n}(\mathrm{K})$ 的类，则有

$$
[ \sigma , \overline {{\wp (x)}} \rangle = \sigma x - x.
$$

若 $\sigma, \sigma' \in \operatorname{Gal}(\mathbf{L} / \mathbf{K})$ 且 $a, a' \in (\wp \mathrm{W}_n(\mathbf{L}) \cap \mathrm{W}_n(\mathbf{K})) / \wp \mathrm{W}_n(\mathbf{K})$，则有

$$
[ \sigma \sigma^ {\prime}, a \rangle = [ \sigma , a \rangle + [ \sigma^ {\prime}, a \rangle
$$

以及

$$
[ \sigma , a + a ^ {\prime} \rangle = [ \sigma , a \rangle + [ \sigma , a ^ {\prime} \rangle .
$$

**(ii)** 对 K 在 Ω 中的每个伽罗瓦扩张 L，记

$$
a _ {\mathrm{L}}: (\wp \mathrm{W} _ {n} (\mathrm{L}) \cap \mathrm{W} _ {n} (\mathrm{K})) / \wp \mathrm{W} _ {n} (\mathrm{K}) \rightarrow \operatorname{Hom} (\operatorname{Gal} (\mathrm{L} / \mathrm{K}), \mathbf {Z} / p ^ {n} \mathbf {Z})
$$

与

$$
a _ {\mathrm{L}} ^ {\prime}: \operatorname{Gal} (\mathrm{L} / \mathrm{K}) \rightarrow \operatorname{Hom} ((\wp \mathrm{W} _ {n} (\mathrm{L}) \cap \mathrm{W} _ {n} (\mathrm{K})) / \wp \mathrm{W} _ {n} (\mathrm{K}), \mathbf {Z} / p ^ {n} \mathbf {Z})
$$

为 (i) 中定义的映射 $(\sigma, a) \mapsto [\sigma, a \rangle$ 所诱导的同态。对 K 在 $\Omega$ 中的任意伽罗瓦扩张 L，同态 $a_{L}$ 是单射，其像是由拓扑群 $\operatorname{Gal}(\mathbf{L}/\mathbf{K})$ 到离散群 $\mathbf{Z}/p^{n}\mathbf{Z}$ 的连续同态所成的群。

**(iii)** 映射 $\mathbf{A} \mapsto \mathbf{K}(\wp^{-1}(\mathbf{A}))$ 是从 $\mathrm{W}_n(\mathbf{K})$ 的包含 $\wp\mathrm{W}_n(\mathbf{K})$ 的子群全体到 $\mathbf{K}$ 在 $\Omega$ 中的、在 $\mathbf{K}$ 上交换且指数整除 $p^n$ 的扩张全体上的双射。其逆映射为 $\mathrm{L} \mapsto \wp\mathrm{W}_n(\mathrm{L}) \cap \mathrm{W}_n(\mathbf{K})$。

**(iv)** 对 $\mathbf{W}_{n}(\mathbf{K})$ 的每个包含 $\wp\mathbf{W}_{n}(\mathbf{K})$ 的子群 A，同态

$$
a _ {\mathrm{K} (\wp ^ {- 1} (\mathrm{A}))} ^ {\prime}: \operatorname{Gal} \left(\mathrm{K} \left(\wp ^ {- 1} (\mathrm{A})\right) / \mathrm{K}\right)\rightarrow \operatorname{Hom} \left(\mathrm{A} / \wp \mathrm{W} _ {n} (\mathrm{K}), \mathrm{Z} / p ^ {n} \mathrm{Z}\right)
$$

是双射的。当给 $\operatorname{Hom}(\mathbf{A}/\wp\mathbf{W}_n(\mathbf{K}), \mathbf{Z}/p^n\mathbf{Z})$ 赋以逐点收敛拓扑时，它是一个同胚。

## 解答

---
