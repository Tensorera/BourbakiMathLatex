## 题面

设 $\rho: A \to B$ 是环同态，M, N 为两个左 B-模，P 为右 B-模。

a) 设 $L_{B}$ （相应地， $L_{A}$ ）是 B-模（相应地，A-模）M 的一个投射分解。证明存在一个 A-线性的分解态射 $L_{A} \rightarrow L_{B}$ ，在同伦意义下唯一；由此推出零次的分次 k-同态

$$
\alpha : \operatorname{Tor} ^ {\mathrm{A}} (\mathrm{P}, \mathrm{M}) \rightarrow \operatorname{Tor} ^ {\mathrm{B}} (\mathrm{P}, \mathrm{M}) \quad \beta : \operatorname{Ext} _ {\mathrm{B}} (\mathrm{M}, \mathrm{N}) \rightarrow \operatorname{Ext} _ {\mathrm{A}} (\mathrm{M}, \mathrm{N}).
$$

b) 考虑典范同态（X，第 109 页）

$$
\begin{array}{l l} \lambda : \operatorname{Tor} ^ {\mathsf {A}} (\mathsf {P}, \mathsf {M}) \to \operatorname{Tor} ^ {\mathsf {B}} (\mathsf {P} \otimes_ {\mathsf {A}} \mathsf {B}, \mathsf {M}) & \mu : \operatorname{Tor} ^ {\mathsf {A}} (\mathsf {P}, \mathsf {M}) \to \operatorname{Tor} ^ {\mathsf {B}} (\mathsf {P}, \mathsf {B} \otimes_ {\mathsf {A}} \mathsf {M}) \\ v: \operatorname{Ext} _ {\mathsf {B}} (\mathsf {B} \otimes_ {\mathsf {A}} \mathsf {M}, \mathsf {N}) \to \operatorname{Ext} _ {\mathsf {A}} (\mathsf {M}, \mathsf {N}) & \rho : \operatorname{Ext} _ {\mathsf {B}} (\mathsf {M}, \operatorname{Hom} _ {\mathsf {A}} (\mathsf {B}, \mathsf {N})) \to \operatorname{Ext} _ {\mathsf {A}} (\mathsf {M}, \mathsf {N}). \end{array}
$$

设 $m: \mathbf{B} \otimes_{\mathbf{A}} \mathbf{M} \to \mathbf{M}$ , $p: \mathbf{P} \otimes_{\mathbf{A}} \mathbf{B} \to \mathbf{B}$ 和 $n: \mathbf{N} \to \operatorname{Hom}_{\mathbf{A}}(\mathbf{B}, \mathbf{N})$ 为由 $m(b \otimes x) = bx$ , $p(y \otimes b) = yb$ 和 $n(z)(b) = bz$ （对 $b \in \mathbf{B}$ , $x \in \mathbf{M}$ , $y \in \mathbf{P}$ , $z \in \mathbf{N}$ ）定义的 B-同态。证明下列等式

$$
\begin{array}{l} \alpha = \operatorname{Tor} (1 _ {\mathrm{P}}, m) \circ \mu = \operatorname{Tor} (p, 1 _ {\mathrm{M}}) \circ \lambda \\ \beta = v \circ \operatorname{Ext} (m, 1 _ {\mathrm{N}}) = \rho \circ \operatorname{Ext} (1 _ {\mathrm{M}}, n). \end{array}
$$

## 解答

**(a)** 把 $L_B$ 限制到 $A$，它仍是正合增广复形。由 $L_A$ 的逐项投射性，递推提升恒等映射 $M\to M$ 得到 A-线性比较映射 $f:L_A\to L_B$；同样的提升对两个比较映射之差给出链同伦。$\alpha$ 由复合
$$
P\otimes_A L_A\longrightarrow P\otimes_A L_B\longrightarrow P\otimes_B L_B
$$
诱导，$\beta$ 由限制线性后预合成 $f$ 诱导。构造保持同伦，故不依赖 $f$。

**(b)** 按 $p(y\otimes b)=yb$，其余域是 $P$。令 $U_B$ 为 $B\otimes_A M$ 的投射分解。由逐项投射性将 $B\otimes_A L_A$ 的增广提升为 $B\otimes_A L_A\to U_B$。将 $m$ 提升为 $U_B\to L_B$；这两个比较映射的复合经伴随得到 $L_A\to L_B$，提升 $1_M$，故与 $f$ 同伦。应用 $P\otimes_B-$ 及 $\operatorname{Hom}_B(-,N)$，并用张量和 Hom 的伴随同构，给出 $\operatorname{Tor}(1,m)\mu=\alpha$ 及 $\nu\operatorname{Ext}(m,1)=\beta$。用右模 $P$ 的投射分解作同一比较，将 $R_A(P)\otimes_A B$ 先映入 $P\otimes_A B$ 的 $B$-投射分解，再提升 $p$，给出 $\operatorname{Tor}(p,1)\lambda=\alpha$。左右两种比较计算同一 $\alpha$，因为它们都由双分解张量的比较映射在相应增广后诱导。

最后，$\operatorname{Hom}_B(L_B,\operatorname{Hom}_A(B,N))\simeq\operatorname{Hom}_A(L_B,N)$ 的同构是求值于 $1$。$\rho$ 由此同构后预合成 $f$ 给出。因 $n(z)(1)=z$，先应用 $\operatorname{Ext}(1,n)$ 再作此比较，得到的正是 (a) 的 $\beta$。

---
