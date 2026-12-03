## 题面

设 $\mathbf{K}$ 是特征为 $p > 0$ 的域.

a) 设 E 是 K 的循环扩张，次数为 $p^e$ ，并设 $\sigma$ 是生成群 $\operatorname{Gal}(\mathrm{E} / \mathrm{K})$ 的 K-自同构。设 F 是 K 上次数为 $p^{e - 1}$ 的域，使得 $\mathbf{K} \subset \mathbf{F} \subset \mathbf{E}$ ；如果 $m = p^{e - 1}$ ，证明存在 $\theta \in \mathbf{E}$ ，它是不可约多项式 $\mathbf{X}^p - \mathbf{X} - \alpha$ （ $\mathrm{F}[\mathbf{X}]$ 中的）的一个根，使得 $\mathrm{E} = \mathrm{F}(\theta)$ 且 $\sigma^m (\theta) = \theta + 1$ 。证明我们还有 $\mathrm{E} = \mathrm{K}(\theta)$ 且 $\sigma (\theta) = \theta + \beta$ ，其中 $\beta \in \mathrm{F}$ 使得 $\sigma (\alpha) - \alpha = \beta^p - \beta$ 且 $\mathrm{Tr}_{\mathrm{F} / \mathrm{K}}(\beta) = 1$ .

b) 反之，设 F 是 K 的次数为 $p^{e-1}$ 的循环扩张（其中 e > 1), $\sigma$ 是 F 的一个生成 Gal(F/K) 的 K-自同构。证明存在 F 的两个元素 $\alpha$ , $\beta$ ，使得 $\operatorname{Tr}_{\mathrm{F}/\mathrm{K}}(\beta) = 1$ 且 $\sigma(\alpha) - \alpha = \beta^{p} - \beta$ （利用 V 第 85 页定理 3 及 V 第 49 页命题 1 的推论）。由此推出对所有 $c \in K$ ，多项式 $X^{p} - X - \alpha - c$ 在 F[X] 中不可约；如果 $\theta$ 是该多项式在 F 的一个代数闭包 $\Omega$ 中的一个根，证明存在一个 K-同态 $\bar{\sigma}$ ，它把 E = F( $\theta$ ) 映到 $\Omega$ 内，延拓 $\sigma$ 并且满足 $\bar{\sigma}(\theta) = \theta + \beta$ ；由此得出 E 是 K 的一个次数为 $p^{e}$ 的循环扩张， $\bar{\sigma}$ 生成 Gal(E/K) 且 E = K( $\theta$ )。最后证明，K 的每个包含 F 的 $p^{e}$ 次循环扩张都是多项式 $X^{p} - X - \alpha - c$ （F[X] 中的，取适当的 $c \in K$ ）的分裂域.

## 解答

**a)** 令 $\rho=\sigma^m$。对循环可分扩张，$\rho-1$ 的像等于迹的核。事实上迹非零，因为各个域嵌入线性无关，而 $\rho-1$ 的核是固定域，对维数即可。由于 $\operatorname{Tr}_{E/F}(1)=p=0$，可取 $\theta$ 使 $\rho\theta=\theta+1$。于是 $\alpha=\theta^p-\theta\in F$，且 $\theta$ 的 $F$-共轭恰为 $\theta+j$（$j\in\mathbf F_p$），从而 $E=F(\theta)$，题示多项式不可约。$\operatorname{Gal}(E/K)$ 的每个非平凡子群都包含 $\rho$，故固定 $\theta$ 的子群平凡，$E=K(\theta)$。再置 $\beta=\sigma\theta-\theta$，交换性给出 $\rho\beta=\beta$，故 $\beta\in F$。取 $p$ 次幂再相减以及逐项消去分别给出
$$
\sigma\alpha-\alpha=\beta^p-\beta,\qquad
\sum_{j=0}^{m-1}\sigma^j\beta=\sigma^m\theta-\theta=1.
$$

**b)** 先由迹的非零性取 $\beta\in F$ 使迹为 $1$。$\beta^p-\beta$ 的迹为 $1^p-1=0$，应用上面的像核等式可取所需的 $\alpha$。若 $t^p-t=\alpha+c$ 有 $F$-根，则
$$
(\sigma t-t)-\beta\in\mathbf F_p.
$$
左边的迹为 $-1$，而右边元素的迹为 $m$ 倍该元素，即为零，矛盾。一个根即可生成 $X^p-X-\alpha-c$ 的分裂域，其伽罗瓦群是 $\mathbf F_p$ 的加法子群；既然无 $F$-根，群的阶为 $p$，多项式不可约。$\theta+\beta$ 满足 $\sigma$ 作用后的方程，故所给公式定义 $E$ 的自同构 $\bar\sigma$。且 $\bar\sigma^m\theta=\theta+\operatorname{Tr}_{F/K}(\beta)=\theta+1$，故 $\bar\sigma$ 的阶等于 $pm=[E:K]$。再用 a) 的稳定子论证得 $\theta$ 生成 $E/K$。

任给另一个这样的循环扩张，选一个限制为 $\sigma$ 的生成元，由 a) 取得 $\theta',\alpha',\beta'$。因 $\operatorname{Tr}(\beta'-\beta)=0$，可写 $\beta'-\beta=\sigma u-u$，$u\in F$。把 $\theta'$ 换成 $\theta'-u$，对应的差项变为 $\beta$，故新参数 $\alpha'-(u^p-u)$ 与 $\alpha$ 的差固定于 $\sigma$，即属于 $K$。

---
