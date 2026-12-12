## 题面

**第 2 题**

设基域 $k$ 的特征为零。

除非另有明确说明，李代数均假定为有限维的。

记 $\mathfrak{s}$ 为李代数 $\mathfrak{sl}(2,k)$。

设 $\lambda \in k$，设 $Z(\lambda)$ 为具有基 $(e_n)$ 的向量空间，其中 $n = 0,1,\ldots$，并设 $X_{+}, X_{-}, H$ 为由命题 1 的公式 (2) 定义的 $Z(\lambda)$ 的自同态。

**a)** 验证这给出一个$\mathfrak{s}$-模结构，作用于$Z(\lambda)$。

**b)** 假设 $\lambda$ 不是一个 $\geq 0$ 的整数。证明 $\mathfrak{s}$-模 $Z(\lambda)$ 是单的。

**c)** 假设 $\lambda$ 是一个 $\geq 0$ 的整数。令 $Z'$ 为 $Z(\lambda)$ 的子空间，由 $e_{n}$（$n > \lambda$）生成。证明 $Z'$ 是 $Z(\lambda)$ 的 s-子模，同构于 $Z(-\lambda - 2)$，且商 $Z(\lambda)/Z'$ 同构于单 s-模 $V(\lambda)$。证明 $Z(\lambda)$ 的 s-子模只有 0、$Z'$ 和 $Z(\lambda)$。

## 解答

重标基 $v_n=(-1)^n n!\,e_n$ 后，公式 (2) 为
$$
Fv_n=v_{n+1},\qquad Hv_n=(\lambda-2n)v_n,\qquad
Ev_n=n(n-1-\lambda)v_{n-1}
$$
（$v_{-1}=0$）。

**a)** 权的变化直接给 $[H,E]=2E,\ [H,F]=-2F$；在 $v_n$ 上，$EF-FE$ 的系数为 $(n+1)(n-\lambda)-n(n-1-\lambda)=2n-\lambda$，即 $-H$。

**b)** 各 $H$ 权互异，任一子模中的有限支撑向量可用 $H$ 的插值多项式抽出每个非零权分量。$\lambda\notin\mathbf Z_{\ge0}$ 时所有 $n\ge1$ 的下降系数非零，从任一 $v_n$ 可回到 $v_0$，再生成全部，故单。

**c)** 若 $\lambda=m\ge0$，唯一额外的零下降系数出现在 $n=m+1$。其尾部为最高权 $-m-2$ 的模，以 $v_{m+1+j}$ 为基，下降系数 $(m+1+j)j$ 正是 $Z(-m-2)$ 的公式；由 b) 它单。商由前 $m+1$ 个权组成，是 $V(m)$。任何含某个 $v_n$（$n\le m$）的子模都含 $v_0$，故为全模；否则在单的尾部内。

---
