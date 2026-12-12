## 题面

**第 50 题**

设 A 是准λ-环。所谓 A 的 λ-理想，是指 A 的理想 a，使得对所有 n ∈ J 有 λ $_{n}$ (a) ⊂ a。

**a)** 设 a 是 A 的 λ-理想。证明在 A/a 上存在唯一的准λ-环结构 λ : A/a → Λ(A/a)，使得典范投影 A → A/a 是 λ-态射。

**b)** A 的 λ-理想恰好是由 A 到其他准λ-环中的 λ-态射的核。

**c)** 设 $(\mathfrak{a}_i)_{i\in I}$ 是 A 的一族 $\lambda$-理想。则 $\bigcap \mathfrak{a}_i$ 与 $\sum \mathfrak{a}_i$ 都是 A 的 $\lambda$-理想。

**d)** 设 A 是 λ-环。若 α 与 α′ 是 A 的 λ-理想，则 αα′ 是 λ-理想。

**e)** 设 A 是 $\lambda$-环，且 $a \in \mathbf{A}$。A 的理想 $\alpha$，若由 $a, \lambda_2(a), \lambda_3(a), \ldots$ 生成，则是 $\lambda$-理想。

## 解答

**a)** 若 $j\in\mathfrak a$，则 $\lambda(j)\equiv1$ 系数模 $\mathfrak a$，故 $\lambda(a+j)=\lambda(a)\lambda(j)\equiv\lambda(a)$。所以把 $\lambda_n(a)$ 模 $\mathfrak a$ 作为 $\lambda_n(\bar a)$ 定义良好。预 $\lambda$ 的三条等式在商中保持，且商映射满，故结构唯一。

**b)** 若 $\rho$ 是预 $\lambda$-态射，则 $\rho(a)=0$ 蕴涵 $\rho(\lambda_n(a))=\lambda_n(0)=0$ 对 $n\ge1$ 成立。反过来 a) 将每个 $\lambda$-理想实现为商态射的核。

**c)** 交集显然被每个 $\lambda_n$ 保持。和里的每个元素可写成有限个来自各理想的元素之和；用 $\lambda$ 的加法公式取第 $n>0$ 系数，每项至少有一个正次因子在对应理想，故整个系数属于和。

**d)** 若 $x\in\alpha,y\in\alpha'$，则 $\lambda_n(xy)$ 由习题 46 的 $P_n$ 给出。$n>0$ 时每个单项在两个输入族都有正权，故含 $\alpha$ 与 $\alpha'$ 中各一个因子，因此落在 $\alpha\alpha'$。任意元素是这样的积的有限和，用 c) 的同一加法论证，得 $\alpha\alpha'$ 被所有 $\lambda_n$ 保持。

**e)** 令 $I=(\lambda_q(a):q\ge1)$。对每个生成元 $x_q=\lambda_q(a)$，$\lambda_r(x_q)=Q_{q,r}(\lambda_1(a),\ldots,\lambda_{qr}(a))$ 在 $r\ge1$ 时为正权多项式，故在 $I$ 中。对任意 $b\in A$，$P_n$ 在第一个输入族有正权，从而 $\lambda_n(x_qb)$ 也在 $I$。对这些积的有限和再用加法公式，即 $I$ 是 $\lambda$-理想。

---
