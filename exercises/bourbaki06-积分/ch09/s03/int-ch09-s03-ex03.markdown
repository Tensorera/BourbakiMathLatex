## 题面

设 $\mathbf{E}$ 为一个集合，$\mathfrak{T}$ 为 $\mathbf{E}$ 的子集所成的一个 σ-集环。用 $\mathcal{M}$ 表示映射 $f$（$\mathbf{E}$ 到 $\overline{\mathbf{R}}_+$ 中的）所成的集合，这些映射使得 $x \in \mathbf{E}$ 中使 $f(x) \geqslant c$ 的 x 所成的集合属于 $\mathfrak{T}$（对每个 $c \in \overline{\mathbf{R}}_+$）。

**a)** 证明 $\mathcal{M}$ 中元素组成的每个序列的上极限和下极限都属于 $\mathcal{M}$（先研究递增或递减的序列）。

**b)** 证明 $\mathfrak{T}$ 是 $\mathbf{E}$ 中这样的子集所成的集合：其特征函数属于 $\mathcal{M}$。

**c)** 设 $f \in \mathcal{M}$。对每个 $B$（$\overline{\mathbf{R}}_+$ 的 Borel 子集），集合 $f^{-1}(B)$ 属于 $\mathfrak{T}$（子集 $B$（属于 $\overline{\mathbf{R}}_+$）中使 $f^{-1}(B) \in \mathfrak{T}$ 的那些 B 所成的集合是一个 σ-集环，且包含区间 $[c, +\infty]$）。

**d)** 设 $f_1, \ldots, f_n$ 属于 $\mathcal{M}$，$\varphi$ 是 $(\overline{\mathbf{R}}_+)^n$ 到 $\overline{\mathbf{R}}_+$ 中的一个 Borel 映射；证明映射 $x \mapsto \varphi(f_1(x), \ldots, f_n(x))$（E 到 $\overline{\mathbf{R}}_+$ 中的）属于 $\mathcal{M}$。由此推出 $\mathcal{M}$ 包含由 $\mathcal{M}$ 的元素组成的每个级数的和。

**e)** 证明 $\mathcal{M}$ 是有限正 $\mathfrak{T}$ -阶梯函数组成的递增序列的极限所成的集合。

## 解答

这里原书的 tribe 指含 $E$ 的 $\sigma$-代数。若只允许不含 $E$ 的 $\sigma$-环，由 $c=0$ 时 $\{f\ge0\}=E$ 可知 $\mathcal M$ 为空，题述等价便不成立。

**a)** 可测的非负函数的逐点下确界满足 $\{\inf_nf_n\ge c\}=\bigcap_n\{f_n\ge c\}$。逐点上确界的严格上水平集为各相应严格上水平集的并，而严格水平集条件与原条件等价：由可数有理阈值从上方逼近可得 $\{f>c\}$，从下方逼近可得 $\{f\ge c\}$（无穷处取全部整数阈值，零处为 $E$）。故可数上下确界均在 $\mathcal M$ 中。应用于尾族的上下确界，再取一次上下确界，即得两种极限。

**b)** 若 $A\in\mathfrak T$，$\mathbf1_A$ 的上水平集只可能为 $E,A,\varnothing$。反向取阈值 $1$ 即得 $A\in\mathfrak T$。

**c)** 使 $f^{-1}(B)\in\mathfrak T$ 的 $B$ 构成 $\sigma$-代数，包含所有 $[c,\infty]$，这些半直线生成 $\overline{\mathbf R}_+$ 的 Borel $\sigma$-代数，故结论成立。

**d)** $f=(f_1,\ldots,f_n)$ 对每个 Borel 矩形的逆像均可测，由 c) 可知。有限积为第二可数，Borel $\sigma$-代数由这些矩形生成，因此 $f$ 对所有 Borel 集可测。再与 $\varphi$ 复合即证。非负加法是 Borel 映射，故有限部分和可测；由 a) 其递增极限亦可测。

**e)** 使用二进阶梯逼近
$$
s_n(x)=2^{-n}\big\lfloor 2^n(f(x)\wedge n)\big\rfloor.
$$
它有有限值域（包括当 $f$ 取无穷时），各水平块可测，且 $s_n\uparrow f$。反向由 a) 得任何这样的极限在 $\mathcal M$ 中。

---
