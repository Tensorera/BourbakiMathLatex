## 题面

设 $\mathrm{A}$ 是一个 $k$-代数。$\mathrm{A}$ 的乘子是 (A,A)-伪双模 $\mathrm{A}$ 的一个乘子。乘子所成的 $k$-代数（$\mathrm{A}$ 的）用 $\mathcal{M}(\mathrm{A})$ 表示。

a) 证明映射 $\mu: a \mapsto m_{a}$ 是一个 k-代数同态，且我们有 $am = m_{a}m$ 与 $ma = mm_{a}$（对 $a \in A, m \in \mathcal{M}(A)$）。因此同态 $\mu$ 的像是环 $\mathcal{M}(A)$ 的一个双边理想。

b) k-代数 A 的一个双边理想 b 称为忠实的，如果它的左零化子与右零化子都为零。证明：若 b 在 A 中是忠实的，则同态 $\mu$ 是单射，且理想 $\mu(\mathrm{A})$ 在 $\mathcal{M}(\mathrm{A})$ 中是忠实的。

c) 设 B 是一个包含 A 作为双边理想的有单位元的 k-代数。对 $b \in B$，设 $\sigma_{b}$ 与 $\delta_{b}$ 是从 A 到 A 的映射，使得对 $a \in A$ 有 $\sigma_{b}(a) = ba$ 与 $\delta_{b}(a) = ab$，并置 $\pi(b) = (\sigma_{b}, \delta_{b})$。证明 $\pi(b) \in \mathcal{M}(A)$ 对每个 $b \in B$ 成立，且如此得到的映射 $\pi : B \to \mathcal{M}(A)$ 是一个环同态，它在 A 上的限制是映射 $a \mapsto m_{a}$。证明：若理想 A 在 B 中是忠实的，则 $\pi$ 是单射。

## 解答

乘子的乘法为 $(S,D)(S',D')=(SS',D'D)$。复合分别保持右线性和左线性，且兼容式 $aS(S'(b))=D(a)S'(b)=D'(D(a))b$ 保证乘积仍为乘子。

a) 因 $S_a$ 是左乘、$D_a$ 是右乘，复合公式给 $m_a m_b=m_{ab}$。同公式和兼容式给 $m_a m=m_{D(a)}$、$m m_a=m_{S(a)}$，即左、右伪作用，故像双边。

b) 若 $m_a=0$，$a$ 左右零化 $A$，从而零化忠实理想，故 $a=0$。所以 $\mu$ 单射。若 $m$ 左零化全部 $m_a$，则 $m_{S(a)}=0$ 对所有 $a$ 成立，得 $S=0$。兼容式使 $D(a)A=0$，特别 $D(a)$ 零化忠实理想，故 $D=0$。右零化情形对称。

c) $A$ 双边保证两映射的值在 $A$。结合律给 $\sigma_b,\delta_b$ 的线性与兼容式，再按复合公式得 $\pi(bb')=\pi(b)\pi(b')$，而限制到 $A$ 就是 $a\mapsto m_a$。其核由同时左右零化 $A$ 的元素组成，忠实性使其为零。

---
