## 题面

设 K 为一个域，f 为 K[X] 中在 K 上可分且次数为 n 的不可约多项式，并设 $\alpha_{i}$ ( $1 \leqslant i \leqslant n$ ) 为其在 K 的一个代数闭包 $\Omega$ 中的根。设 g 为 K[X] 中的一个多项式，且 h 为 K[X] 中多项式 $f(g(\mathbf{X}))$ 的一个不可约因子。证明 h 的次数是 n 的倍数 rn，并且 h 与每个多项式 $g(\mathbf{X}) - \alpha_{i}$ ( $1 \leqslant i \leqslant n$ )（属于 $\Omega[\mathbf{X}]$ ）恰好有 r 个公共根（考虑 h 的一个根在 K 上的共轭）。

## 解答

取 $h$ 的根 $\theta$，则 $g(\theta)$ 是 $f$ 的根，且 $K(g(\theta))\subseteq K(\theta)$。次数塔给出 $\deg h=rn$，其中 $r=[K(\theta):K(g(\theta))]$。在代数闭包中，$K$ 上的自同构传递地置换 $f$ 的根，并保持 $h$ 的根及其重数，所以 $h$ 在 $g(\theta)=\alpha_i$ 的各纤维中的根数按重数均相同。每个根必在一纤维内，总重数为 $rn$，故每纤维为 $r$。

如果题意把“公共根”只计互异根，还须要求 $h$ 可分。反例在 $K=k(t)$（特征 $p>0$）中取 $f=X-t$、$g=X^p$、$h=X^p-t$。此时 $n=1,r=p$ 而只有一个互异根。

---
