## 题面

设 x 是 A 中的一个左可消的元素。

a) 证明该理想 $x\mathbf{A}$ 是双侧的，当且仅当存在 $\sigma$ ——环 $\mathbf{A}$ 的一个自同态——使得 $ax = x\sigma(a)$ 对所有 $a \in \mathbf{A}$ 。

b) 我们现在假设 a) 的条件成立。设 M 是一个 A-模，使得 xM = 0。证明等式 dp\_A(M) = dp\_{A/xA}(M) + 1（可以利用第 188 页习题 6，d) 的谱序列）。

c) 我们假设 $x$ 属于 $\mathbf{A}$ 的根，并且 $\mathbf{A}$ 是诺特的。设 $\mathbf{N}$ 是一个有限生成的 $\mathbf{A}$ -模，使得比为 $x$ 的位似变换在 $\mathbf{N}$ 上是单射的。证明我们有 $\mathrm{dp}_{\mathbf{A}}(\mathbf{N}) = \mathrm{dp}_{\mathbf{A}/\mathbf{A}x}(\mathbf{N}/x\mathbf{N})$ 。d) 在 $c$ ) 的条件下，证明有 $\mathrm{dh}(\mathbf{A}) = \mathrm{dh}(\mathbf{A}/\mathbf{A}x) + 1$ 。

## 解答

**a)** 若 $xA$ 双侧，每个 $ax$ 唯一写成 $x\sigma(a)$，唯一性来自左消去。加法、乘法和单位公式分别由
$$
(a+b)x=x(\sigma(a)+\sigma(b)),\qquad
(ab)x=ax\sigma(b)=x\sigma(a)\sigma(b),\qquad 1x=x
$$
及左消去得出。反之，若此同态存在，则 $a(xb)=x\sigma(a)b$，故 $xA$ 左稳定，因而双侧。

**b)** 印本的等式在所给条件下不成立。取 $A=k[[t]]$，其中 $k$ 是域，$x=t^2$，$M=k=A/(t)$。则 $\operatorname{dp}_A k=1$，而 $B=A/(t^2)$ 上的循环模 $k$ 有自由分解各项皆为 $B$、每步乘 $t$。此分解在与 $k$ 张量后微分全零，所以 $\operatorname{dp}_B k=\infty$。

**c)** 由 a) 条件自然定义的商是 $B=A/xA$。若印本的 $A/Ax$ 指按左理想 $Ax$ 取商，要将其写作商环还须 $Ax=xA$；若指 $Ax$ 生成的双侧理想，则它正是 $xA$。作为右模，$B$ 有分解 $0\to A\xrightarrow{x\cdot}A\to B\to0$。对任一 $x$ 作用单射的左模 $L$，便有 $\operatorname{Tor}_{>0}^A(B,L)=0$，故投射分解约化到 $B$ 后仍正合，给出 $\operatorname{dp}_B(L/xL)\le\operatorname{dp}_A L$。

设 $L$ 有限生成且 $L/xL$ 投射。取有限秩自由模满射 $F\to L$，核 $K$ 有限生成，约化后仍短正合。取 $\overline F\to\overline K$ 的收缩，利用 $F$ 自由提升为 $v:F\to K$。$v|_K$ 模 $x$ 为恒等，故其余核由 Nakayama 引理为零；因 $K$ 诺特，满射自同态 $v|_K$ 可逆。于是 $K$ 在 $F$ 中分裂，$L$ 投射。若 $\operatorname{dp}_B(N/xN)=n<\infty$，在 $N$ 的有限秩自由分解中取第 $n$ 个合冲模 $L$。它有限生成，且因嵌入自由模，$x$ 仍作用单射；当 $n=0$ 直接取 $L=N$。约化分解显示 $L/xL$ 投射，故 $L$ 投射，得到反向不等式。

**d)** b) 的同一反例满足 c) 的环条件，且 $\operatorname{dh}(k[[t]])=1$，而 $\operatorname{dh}(k[[t]]/(t^2))=\infty$。因此最后的等式也需额外条件。

---
