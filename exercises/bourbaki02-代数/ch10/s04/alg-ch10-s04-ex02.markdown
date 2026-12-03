## 题面

设 $\rho: A \to B$ 是环同态，M 是 A-模。证明以下性质等价：

α) 对每个右 B-模 P，有 $\operatorname{Tor}_1^{\mathbf{A}}(\rho_*(\mathbf{P}), \mathbf{M}) = 0$ 。

β) 对每个单生成右 B-模 P，有 $\operatorname{Tor}_1^{\mathbf{A}}(\rho_{*}(\mathbf{P}),\mathbf{M}) = 0$ 。

$\gamma)$ B-模 $\mathbf{B} \otimes_{\mathbf{A}} \mathbf{M}$ 是平坦的，且有 $\operatorname{Tor}_{1}^{\mathbf{A}}(\mathbf{B}, \mathbf{M}) = 0$ .

(为了看出 $\gamma$ ）蕴含 $\alpha$ ），考虑右 B-模的正合序列 $0 \to R \to L \to P \to 0$ ，其中 L 是自由的。）

## 解答

$\alpha\Rightarrow\beta$ 只需限制所取的模。假设 $\beta$，先取 $P=B$ 得 $\operatorname{Tor}_1^A(B,M)=0$；再对任意右理想 $J$ 用 $0\to J\to B\to B/J\to0$，得到 $J\otimes_A M\to B\otimes_A M$ 为单射。对任何右 $B$-模 $U$ 有
$$
U\otimes_B (B\otimes_A M)\simeq U\otimes_A M.
$$
平坦性的右理想判据因此给出 $B\otimes_A M$ 是平坦左 $B$-模，即 $\gamma$。

假设 $\gamma$，写 $0\to R\to L\to P\to0$，其中 $L$ 为自由右 $B$-模。$\operatorname{Tor}_1^A(-,M)$ 与直和交换，故 $\operatorname{Tor}_1^A(L,M)=0$。由上述张量同构及 $B\otimes_A M$ 的平坦性，$R\otimes_A M\to L\otimes_A M$ 为单射。长正合列遂给出 $\operatorname{Tor}_1^A(P,M)=0$，即 $\alpha$。

---
