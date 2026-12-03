## 题面

设 $\mathbf{K}$ 是特征为 $p, q$ 一个素数 $\neq p$ ，使得 $\mathbf{K}$ 包含 $q$ 次单位根，并设 $\zeta$ 是一个本原 $q$ 次单位根。

a) 设 E 是 K 的循环扩张，次数为 $q^e$ ，且 $\sigma$ 是 E 的一个生成 Gal(E/K) 的 K-自同构。设 F 是 K 上次数为 $q^{e-1}$ 的域，使得 $K \subset F \subset E$ ；存在 $\theta \in E$ ，为某个不可约多项式 $X^q - \alpha$ （在 F[X] 中）的一个根，使得 $E = F(\theta)$ 且 $\theta^{\sigma^m} = \zeta\theta$ （其中 $m = q^{e-1}$ ）。证明同样有 $E = K(\theta)$ 且 $\theta^\sigma = \beta\theta$ ，其中 $\beta \in F$ 使得 $\alpha^{\sigma-1} = \beta^q$ 且 $N_{F/K}(\beta) = \zeta$ （观察到 $\theta^\sigma = \beta\theta^k$ ，其中 $0 < k < q$ 且 $\beta \in F$ ，由习题 1；通过计算 $\theta^{\sigma^{mq}}$ ，证明 $k^{mq} - 1 \equiv 0 \pmod{q}$ ）并推断出 $k = 1$ ).

b) 反之，设 F 是 K 的一个次数为 $q^{e-1}$ 的循环扩张，其中 $e \geqslant 2$ ，并且令 $\sigma$ 是 F 的一个生成 Gal(F/K) 的 K-自同构。若存在一个元素 $\beta \in F$ 使得 $N_{F/K}(\beta) = \zeta$ ，并且 $\alpha \in F$ 使得 $\alpha^{\sigma-1} = \beta^q$ ，证明对每一个 $c \in K^*$ ，多项式 $X^q - c\alpha$ 在 F[X] 中不可约。若 $\theta$ 是该多项式在 F 的一个代数闭包 $\Omega$ 中的一个根，证明存在一个 K-同态 $\bar{\sigma}$ ，它把 $E = F(\theta)$ 映到 $\Omega$ 内，扩张 $\sigma$ ，并且满足 $\theta^{\sigma} = \beta\theta$ ；由此推出 E 是 K 的次数为 $q^e$ 的循环扩张，元素 $\bar{\sigma}$ 生成 Gal(E/K)，并且 $E = K(\theta)$ 。最后证明 K 的每个包含 F 的次数为 $q^e$ 的循环扩张都是某个多项式 $X^q - c\alpha$ （在 F[X] 中的，取适当的 $c \in K^*$ ）的根域（利用 V 中第 85 页的定理 3）。

c) 令 K 为有理数域 Q。多项式 $X^{2} + 1$ 在 Q[X] 中不可约；如果 i 是它的一个根，则 $F = \mathbf{Q}(i)$ 是 Q 的 2 次循环扩张，但不存在包含 F 的 Q 的 4 次循环扩张。

## 解答

**(a)** 令 $\rho=\sigma^m$，其中 $m=q^{e-1}$。由库默尔定理，可取 $\theta$ 使 $\theta^q=\alpha\in F$ 且 $\rho(\theta)=\zeta\theta$。$\rho$ 与 $\sigma$ 交换，且 $\sigma$ 固定 $\zeta$，所以 $\sigma(\theta)$ 也具有同一个 $\rho$ 特征值。因此 $\beta=\sigma(\theta)/\theta$ 被 $\rho$ 固定，属于 $F^\times$。取 $q$ 次幂得 $\sigma(\alpha)/\alpha=\beta^q$，而迭代 $m$ 次得

$$
\sigma^m(\theta)=\left(\prod_{j=0}^{m-1}\sigma^j(\beta)\right)\theta,
$$

故 $N_{F/K}(\beta)=\zeta$。此外循环 $q$ 群的每个非平凡子群都包含唯一的 $q$ 阶子群 $\langle\rho\rangle$，而 $\rho$ 不固定 $\theta$。因此 $\theta$ 的稳定子平凡，得到 $E=K(\theta)$。

**(b)** 若 $c\alpha=t^q$ 对某个 $t\in F^\times$ 成立，则 $\beta/(\sigma(t)/t)$ 是 $q$ 次单位根，在 $K$ 中。故 $N_{F/K}(\beta)$ 是该单位根的 $m$ 次幂，即 $1$，与其为 $\zeta$ 矛盾。因为 $F$ 包含 $q$ 次单位根，$X^q-c\alpha$ 的根所生成的分裂域在 $F$ 上的群嵌入 $C_q$，所以若没有 $F$ 中的根，它必不可约且次数为 $q$。

由于 $(\beta\theta)^q=c\sigma(\alpha)$，映射 $\theta\mapsto\beta\theta$ 确定 $\sigma$ 向 $E$ 的延拓 $\bar\sigma$，其像仍在 $E$ 内，因次数有限而为自同构。迭代 $m$ 次，$\bar\sigma^m(\theta)=\zeta\theta$，故 $\bar\sigma$ 的阶为 $mq=q^e$。这等于 $[E:K]$，故 $E/K$ 为循环扩张，由该元生成。与 (a) 相同的稳定子论证给出 $E=K(\theta)$。

反过来，给定另一个包含 $F$ 的 $q^e$ 次循环扩张，取一个限制为 $\sigma$ 的生成元并应用 (a)，得到 $\alpha',\beta'$，其中 $N_{F/K}(\beta')=\zeta$。由乘法希尔伯特 90，存在 $t\in F^\times$ 使 $\beta'/\beta=\sigma(t)/t$。因此 $\alpha'/(\alpha t^q)$ 被 $\sigma$ 固定，是某个 $c\in K^\times$。将原来的库默尔根除以 $t$，相应扩张就是 $X^q-c\alpha$ 的分裂域。

**(c)** $\mathbf Q(i)/\mathbf Q$ 为二次循环扩张，因为 $X^2+1$ 在 $\mathbf Q$ 无根。若它嵌在四次循环扩张中，由 (a) 必存在 $\beta\in\mathbf Q(i)$ 使其范数为 $-1$。但 $N_{\mathbf Q(i)/\mathbf Q}(a+bi)=a^2+b^2$，不可能等于 $-1$。

---
