## 题面

A-模的一个谱序列定义为 A-复形的一个序列 $(\mathrm{E}_r, d_r)_{r \geqslant 2}$ 以及一族映射 $\alpha_r: \mathrm{H}(\mathrm{E}_r) \to \mathrm{E}_{r+1}$ ，使得：

(i) 复形 $E_r$ 的分次是与一个双分次相关联的全分次

$$
\mathrm{E} _ {r} = \bigoplus_ {p, q \in \mathbf {Z}} \mathrm{E} _ {r} ^ {p, q} (r \geqslant 2);
$$

我们有 $d_r(E_r^{pq}) \subset E_r^{p + r,q - r + 1}$ 。

(ii) 映射 $\alpha_{r}$ 是双分次 A-模之间的同构。

我们还将使用 $E_{r}$ 的下降双分次：记 $E_{pq}^{r} = E_{r}^{-p, -q}$ 。

a) 这里我们用 $Z_{r+1}(E_r)$ （相应地， $B_{r+1}(E_r)$ ）表示双分次 A-模 Ker $d_r$ （相应地，Im $d_r$ ）。设

$$
p _ {r}: \mathrm{E} _ {r} \rightarrow \mathrm{E} _ {r} / \mathrm{B} _ {r + 1} (\mathrm{E} _ {r})
$$

商映射以及 $i_{r}: \mathbf{E}_{r+1} \to \mathbf{E}_{r}/\mathbf{B}_{r+1}(\mathbf{E}_{r})$ 为 $\alpha_{r}^{-1}$ 与自然单射的复合映射。对每个 $r \geqslant 2$ ，我们通过对 $k$ 的归纳，如下定义双分次子模 $\mathbf{Z}_{r+k}(\mathbf{E}_{r})$ 与 $\mathbf{B}_{r+k}(\mathbf{E}_{r})$ （它们是 $\mathbf{E}_{r}$ 的子模）：

$$
\mathbf {Z} _ {r + k} (\mathrm{E} _ {r}) = p _ {r} ^ {- 1} \left(i _ {r} \left(\mathbf {Z} _ {r + k} (\mathrm{E} _ {r + 1})\right)\right); \quad \mathbf {B} _ {r + k} (\mathrm{E} _ {r}) = p _ {r} ^ {- 1} \left(i _ {r} \left(\mathbf {B} _ {r + k} (\mathrm{E} _ {r + 1})\right)\right).
$$

证明我们有以下包含关系：

$$
0 \subset \mathrm{B} _ {r + 1} (\mathrm{E} _ {r}) \subset \mathrm{B} _ {r + 2} (\mathrm{E} _ {r}) \subset \dots \subset \mathrm{Z} _ {r + 2} (\mathrm{E} _ {r}) \subset \mathrm{Z} _ {r + 1} (\mathrm{E} _ {r}) \subset \mathrm{E} _ {r}
$$

并且 $\mathbf{E}_k$ 同构于 $\mathbf{Z}_k(\mathbf{E}_r) / \mathbf{B}_k(\mathbf{E}_r)$ （对 $k\geqslant r + 1$ ）。

我们设 $Z_{\infty}(E_2) = \bigcap_{r \geqslant 3} Z_r(E_2), B_{\infty}(E_2) = \bigcup_{r \geqslant 3} B_r(E_2)$ 与 $E_{\infty} = Z_{\infty}(E_2)/B_{\infty}(E_2)$ 。我们称谱序列是正则的，如果递减序列 $(Z_r(E_2^{pq}))_{r \geqslant 2}$ 对每一对 $(p, q)$ 都是平稳的。

b) 设 $E = (E_r, d_r, \alpha_r)_{r \geqslant 2}$ 与 $E' = (E_r', d_r', \alpha_r')_{r \geqslant 2}$ 为两个 A-模的谱序列；从 E 到 $E'$ 的一个态射是一列 A-复形的态射 $u_r : E_r \to E_r'$ ，它与双分次相容，使得 $\alpha_r' \circ H(u_r) = u_{r+1} \circ \alpha_r$ 对所有 $r \geqslant 2$ 成立。证明对于每一个 $r \geqslant 2$ 以及每个 $k \geqslant r + 1$ , $u_r$ 诱导出从 $Z_k(E_r)$ （相应地， $B_k(E_r)$ ）到 $Z_k(E_r')$ （相应地， $B_k(E_r')$ ）的一个同态。特别地， $u_2$ 诱导出同态 $Z_\infty(u_2) : Z_\infty(E_2) \to Z_\infty(E_2')$ , $B_\infty(u_2) : B_\infty(E_2) \to B_\infty(E_2')$ 与 $u_\infty : E_\infty \to E_\infty'$ ；所有这些同态都与双分次相容。

c) 我们假设 $u_2$ 是一个同构。证明此时 $u_r$ 对所有 $r \geqslant 2$ 以及 $\mathbf{B}_{\infty}(u_2)$ 都是同构。此外，若序列 E 和 E' 是正则的，则 $\mathbf{Z}_{\infty}(u_2)$ 与 $u_{\infty}$ 都是同构。

d) 设 $G = \bigoplus_{n \in Z} G^n$ 为一个分次 A-模，配备分次子 A-模的一个递减序列 $(F^p G)_{p \in \mathbb{Z}}$

使得 $\bigcap_{p} F^{p} G = 0$ 且 $\bigcup_{p} F^{p} G = G$ 。我们说谱序列 E 逼近 $(G, (F^{p} G)_{p \in \mathbb{Z}})$

（或简称为 G），如果存在同构 $\beta^{pq}: E_{\infty}^{pq} \to (F^p G)^{p+q}/(F^{p+1} G)^{p+q}$ 对所有

$$
(p, q) \in \mathbf {Z} \times \mathbf {Z}.
$$

称谱序列 E 收敛于 G，如果它逼近 G 并且此外：

(i) 谱序列 E 是正则的；

(ii) 对于每个整数 n，存在一个整数 p，使得 $(\mathbf{F}^{p}\mathbf{G})^{n}=0$ 。

假设 E（相应地 E′）收敛于 G（相应地 G′）。设 $u: \mathrm{E} \to \mathrm{E}'$ 为谱序列的一个态射， $v: \mathrm{G} \to \mathrm{G}'$ 为一个次数为 0 的分次同态，使得 $v(\mathrm{F}^p \mathrm{G}) \subset \mathrm{F}^p \mathrm{G}'$ 对所有 $p$ 成立，并且诱导的同态 $\bar{v}^{p,n}: (\mathrm{F}^p \mathrm{G})^n / (\mathrm{F}^{p+1} \mathrm{G})^n \to (\mathrm{F}^p \mathrm{G}')^n / (\mathrm{F}^{p+1} \mathrm{G}')^n$ 满足 $\bar{v}^{p,p+q} \circ \beta^{p,q} = \beta'^{p,q} \circ u_{\infty}^{p,q}$ 对每一对 $(p, q)$ 成立。证明如果 $u_2^{pq}$ 对每一对 $(p, q)$ 都是同构的，则 $v$ 是一个同构。

## 解答

a) 初始有 $B_{r+1}\subset Z_{r+1}$，且 $p_r^{-1}i_r(E_{r+1})=Z_{r+1}$，$p_r^{-1}i_r(0)=B_{r+1}$。沿满射 $Z_{r+1}\to E_{r+1}$ 取原像保持包含关系，并保持各对原像的商。因此归纳给出所有包含关系以及 $Z_k(E_r)/B_k(E_r)\simeq E_k$。

b) $u_r$ 与微分交换，故保持最初的循环与边界。它诱导的商映射与 $i_r$ 交换，因为经 $\alpha_r$ 传递的同调映射等于 $u_{r+1}$。按取原像的定义归纳，得所列全部限制，继而得到交、并及其商上的映射。

c) $u_{r+1}=\alpha'_r H(u_r)\alpha_r^{-1}$，所以各页都是同构。逆族也是谱序列的态射，把 b) 应用到正逆两族可知各有限层、其交和并及其商均为同构；这里正则性是足够的，即使省略也不影响该结论。

d) 每个相关分次上的伴随分次映射都是同构。固定 $n$，取 $P$ 使两个过滤在 $P$ 都为零。用短正合列 $0\to F^{p+1}G^n\to F^pG^n\to\operatorname{gr}^p G^n\to0$，从 $P$ 向下有限归纳，得每个 $F^pG^n\to F^pG'^n$ 同构。取穷尽并即可。

---
