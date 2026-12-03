## 题面

设 P 是右 A-模的复形，Q 是左 A-模的复形。假设 P 和 Q 都下有界，或者存在一个整数 d，使得每个左或右 A-模都有长度为 $\leqslant d$ 的投射分解。

a) 证明存在两个谱序列（X，第 175 页，习题 14）'E 和 ``E，收敛到同一个分次 k-模，使得

$$
^ {\prime} \mathrm{E} _ {p q} ^ {2} = \mathrm{H} _ {p} (\operatorname{Tor} _ {q} ^ {\mathbf {A}} (\mathrm{P}, \mathrm{Q})); \quad^ {\prime \prime} \mathrm{E} _ {p q} ^ {2} = \bigoplus_ {q ^ {\prime} + q ^ {\prime \prime} = q} \operatorname{Tor} _ {p} ^ {\mathbf {A}} \left(\mathrm{H} _ {q ^ {\prime}} (\mathrm{P}), \mathrm{H} _ {q ^ {\prime \prime}} (\mathrm{Q})\right)
$$

$(\mathrm{where}\ \mathrm{Tor}_{q}^{\mathrm{A}}(\mathrm{P},\mathrm{Q})\ \mathrm{denotes}\ \mathrm{the}\ \mathrm{complex}\ \mathrm{associated}\ \mathrm{with}\ \mathrm{the}\ \mathrm{bicomplexe}\ \oplus\ \mathrm{Tor}_{q}^{\mathrm{A}}(\mathrm{P}_{r},\mathrm{Q}_{s}))$

（考虑 P 和 Q 的投射分解 $\mathcal{P}$ 和 $\mathcal{Q}$ （X，第 183 页，习题 17），以及满足 $C_{p,q} = \bigoplus (\mathcal{P}_{p'q'} \otimes \mathcal{Q}_{p''q''})$ 的双复形 C。）

b) 如果 P 是平坦的，证明谱序列 ``E 收敛到 H(P ⊗\_A Q)。如果 H(P) 是平坦的，序列 'E 收敛到 H(P) ⊗\_A H(Q)。

## 解答

**(a)** 取题引的 Cartan–Eilenberg 投射分解 $\mathcal P,\mathcal Q$。这样的分解同时逐项分解 $P_i,Q_j$、其循环、边界及同调。固定分解次数时，沿原复形次数的复形分裂为其投射同调加上可缩复形。取双复形
$$
C_{p,q}=\bigoplus_{p'+p''=p,\;q'+q''=q}
\mathcal P_{p',q'}\otimes_A\mathcal Q_{p'',q''}.
$$
先沿 $p$ 取同调，固定 $q',q''$ 的张量分解给出 $\operatorname{Tor}_p^A(P_{q'},Q_{q''})$；再沿 $q$ 取同调，即得题列第一式（交换这两个过滤下标）。先沿 $q$ 取同调时，张量上述分裂复形，因可缩张量项仍可缩，得到逐项为分解中同调的张量。沿 $p$ 再取同调得到
$$
\bigoplus_{q'+q''=q}\operatorname{Tor}_p^A(H_{q'}(P),H_{q''}(Q)).
$$
若原复形均下有界，令分解在低于同一下界的各次为零；则两个过滤在每个总次数有限。若有全局投射维数界 $d$，对边界与同调选长度至多 $d$ 的分解，再用马蹄引理构造循环与原各项的分解，得到分解次数有界的 Cartan–Eilenberg 分解。故双复形的 $p$ 范围有限，各全次数的两个过滤仍有限。两者收敛到共同的 $H(\operatorname{Tot}C)$。

**(b)** 当 $P$ 逐项平坦，第一式仅在 Tor 次数零有项，且对应增广 $\operatorname{Tot}C\to P\otimes_A Q$ 给出同构。因此共同极限（特别是第二个序列的极限）是 $H(P\otimes_A Q)$。当 $H(P)$ 平坦，第二式仅在 Tor 次数零有项，剩下的分次模是 $H(P)\otimes_A H(Q)$；这也是第一个序列的极限。

---
