## 题面

设 C 为一个复形，并设 s 为 C 的一个分裂， $\delta: \mathbf{C} \to \mathbf{C}$ 为一个次数为 -1 的分次同态，使得 $(d + \delta) \circ (d + \delta) = 0$ 。用 $\mathbf{C}'$ 表示复形 $(\mathbf{C}, d + \delta)$ 。假设从 C 到 C 的 A-线性映射 $\theta$ （定义为 $\theta = 1_C + \delta s$ ）是双射。

a) 为了使 $s\theta^{-1}$ 成为 $C'$ 的一个分裂，必要且充分条件是 $\delta(Z(C)) \subset \theta(B(C))$ 。

b) 假设 a) 的条件成立。证明存在直和分解： $\mathbf{C} = \mathbf{B}(\mathbf{C}) \oplus \mathbf{Ker}(ds) = \mathbf{B}(\mathbf{C}') \oplus \mathbf{Ker}(ds)$ 。若 p（相应地， $p'$ ）是像为 $\mathbf{Ker}(ds)$ 且核为 $\mathbf{B}(\mathbf{C})$ （相应地， $\mathbf{B}(\mathbf{C}')$ ）的投影算子，则有 $p' = p\theta^{-1}$ 。

c) 我们进一步假设从 C 到 C 的 A-线性映射 $\lambda$ （定义为 $\lambda = 1_{C} + s\delta$ ）是双射。证明我们有 $Z(C') = \lambda^{-1}(Z(C))$ 与 $C = Z(C) \oplus \operatorname{Im}(sd) = Z(C') \oplus \operatorname{Im}(sd)$ 。若 $q$ （相应地， $q'$ ）是像为 $Z(C)$ （相应地， $Z(C')$ ）且核为 $\operatorname{Im}(sd)$ 的投影算子，则有 $q' = \lambda^{-1} q$ 。

## 解答

记 $D=d+\delta$，$P=ds$。由 $dsd=d$，$P$ 是到 $B(C)$ 上的投影。首先验证
$$
Ds\theta^{-1}D=D \quad\Longleftrightarrow\quad D(C)=\theta B(C)
$$
对 $b\in B(C)$，$Dsb=b+\delta sb=\theta b$，故 $\theta B(C)\subset D(C)$。若 $D(C)\subset \theta B(C)$，则对 $v=\theta b\in D(C)$ 有 $Ds\theta^{-1}v=v$。反之，若这个等式在 $D(C)$ 上成立，令 $w=\theta^{-1}v$，则 $Dsw=\theta w$，即 $dsw=w$，故 $w\in B(C)$。这里一般的恒等式是 $Ds=\theta+(P-1)$。由于 $x=sdx+(1-sd)x$ 且 $(1-sd)x\in Z(C)$，有 $Dx=\theta dx+\delta(1-sd)x$。于是所需的等号恰等价于 a) 的条件。

b) 令 $K=\ker P$。对 $k\in K$，$sk$ 未必为零，但 $\theta k=k+\delta sk$，且 $sk\in Z(C)$。由 a)，$\theta k-k\in\theta B(C)$，故 $k$ 和 $\theta k$ 在模 $\theta B(C)$ 的商中相同。把初始直和 $C=B(C)\oplus K$ 经 $\theta$ 传送，再以 $K$ 替换 $\theta K$，得到所求直和，且两者在商上的坐标相同，所以 $p'=p\theta^{-1}$。

c) 有 $d\lambda x=Dx-(1-P)\delta x$。若 $Dx=0$，则 $\delta x=-dx\in B(C)$，因此 $d\lambda x=0$。反之，若 $d\lambda x=0$，则 $Dx=(1-P)\delta x\in K$，而 $Dx\in D(C)$，由 b) 得 $Dx=0$。对 $z\in Z(C')$，有 $(\lambda-1)z=s\delta z\in\operatorname{Im}(sd)$。因此 $Z(C')=\lambda^{-1}Z(C)$ 到 $Z(C)$ 的投影恰为 $\lambda$ 的限制，是双射。原分解 $C=Z(C)\oplus\operatorname{Im}(sd)$ 立即给出第二个分解及 $q'=\lambda^{-1}q$。

---
