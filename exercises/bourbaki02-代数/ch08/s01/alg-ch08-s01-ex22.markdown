## 题面

设 G 是群，H 是 G 的一个正规子群，使得商群 G/H 同构于 Z。设 g 是 G 的一个元素，它在 G/H 中的典范像生成 G/H。设 C 是交换环，A 是 H 在 C 上的代数 C[H]（III, §2, No. 6, p. 446），$(e_{h})_{h\in\mathrm{H}}$ 是其典范基，$\sigma$ 是 A 的把 $e_{h}$ 映到 $e_{ghg^{-1}}$ 的自同构。

a) 证明存在唯一的同态 $u$ ，它从环 $\mathrm{B} = \mathrm{A}[\mathrm{X}]_{\sigma}$ 到环 $\mathrm{C}[\mathrm{G}]$ ，延拓 $\mathrm{A} = \mathrm{C}[\mathrm{H}]$ 到 $\mathrm{C}[\mathrm{G}]$ 中的典范单射，且把 $\mathrm{X}$ 映为元素 $e_g$ ——后者属于 $\mathrm{C}[\mathrm{G}]$ 的典范基。

b) 令 $S = \{X\}$ 。证明 u 扩张为从环 $S^{-1}B$ （参看习题 21）到 C[G]的一个同构。由此推出：若环 C[H]是左诺特的，则环 C[G]亦然。

## 解答

**a)** 在 $C[G]$ 中有 $e_g e_h=e_{ghg^{-1}}e_g$，按 $C$-线性扩展得 $e_g a=\sigma(a)e_g$。由歪多项式环的泛性质，有唯一同态 $u$ 将 $a$ 嵌入、$X$ 送到 $e_g$。

**b)** $e_g$ 可逆，故 $u$ 延拓到 $S^{-1}B$。由于 $d=0$ 且 $\sigma$ 为自同构，由习题 21，这个局部化的加法正规形是有限和 $\sum_{j\in\mathbb Z}a_jX^j$。每个 $G$ 元素唯一写作 $h g^j$，所以 $C[G]$ 的加法分解是 $\bigoplus_{j\in\mathbb Z} C[H]e_{g^j}$，延拓按此分解为双射。若 $C[H]$ 左诺特，由自同构歪多项式环的 Hilbert 基定理（习题 23 d)）可知 $B$ 左诺特；再用习题 19 g) 传给局部化。

---
