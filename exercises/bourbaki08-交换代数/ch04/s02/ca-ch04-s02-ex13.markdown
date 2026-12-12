## 题面

**第 13 题**

**(a)** 设 $u: \mathbf{M} \to \mathbf{M}'$ 是满的 A-模同态。证明：若 $\mathbf{N}'$ 是 $\mathbf{M}'$ 中的准素子模，则 $\mathbf{N} = \bar{u}^{-1}(\mathbf{N}')$ 在 $\mathbf{M}$ 中是准素的，且 $\mathfrak{r}_{\mathbf{M}}(\mathbf{N}) = \mathfrak{r}_{\mathbf{M}'}(\mathbf{N}')$ 。

**(b)** A-模 M 中 p-准素子模组成的非空有限族的交仍是 M 中的 p-准素子模。该命题能否推广到任意交？

**(c)** 要使 A-模 M 满足 $\{0\}$ 在 M 中是 p-准素的，必须且只需对 M 的每个子模 $N \neq 0$ 有 $\operatorname{Supp}(N) = V(p)$ 。（注意对所有 $x \in M$ ，M 含有一个同构于 $A/\operatorname{Ann}(x)$ 的子模。）

## 解答

**(a)** $M/u^{-1}(N')\simeq M'/N'$，故弱伴随集合和模根不变，立即得结论。

**(b)** 若 $Q_i$ 为有限个 $\mathfrak p$-准素子模，$M/\bigcap_iQ_i$ 嵌入各商的有限直和。$\mathfrak p$ 外的倍乘在各商上单射，而 $\mathfrak p$ 内的倍乘在每个元素上幂零，有限个指数可取共同上界。非空族使商非零，因此交准素。无限不能推广：$\mathbb Z$ 中的 $(p^n)$ 都为 $(p)$-准素，但其交为 $0$，是 $0$-准素，而不是 $(p)$-准素。

**(c)** 假设 $M\ne0$（否则右边为空真的条件，而 $0=M$ 不准素）。若 $0$ 为 $\mathfrak p$-准素，每个非零子模的弱伴随素只能是 $\mathfrak p$，故支撑为 $V(\mathfrak p)$，由 §1 第 17 题。反过来，对任意 $x\ne0$，应用于 $Ax\simeq A/\operatorname{Ann}(x)$，得 $V(\operatorname{Ann}x)=V(\mathfrak p)$，因此 $\sqrt{\operatorname{Ann}x}=\mathfrak p$。这说明每个非零元素只给出同一弱伴随素 $\mathfrak p$。

---
