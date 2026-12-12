## 题面

**第 2 题**

设 $\Lambda$ 为维数 $d$ 的局部 Macaulay 环。证明为使 A 是 Gorenstein 环，必须且只需 $\Lambda$-模 $\mathrm{H}_{\mathrm{A}}^{d}(\Lambda)$ 是内射的。

## 解答

记 $E=E_A(k)$，$\widehat A$ 为完备化。由局部上同调的平坦换基及其 $\mathfrak m$-幂挠性，$H_A^d(A)$ 与 $H_{\widehat A}^d(\widehat A)$ 是同一个模，后者给出了其完备化作用。若它在 $A$ 上内射，则作为 $\mathfrak m$-挠内射模是 $E$ 的直和。$E$ 是 $\widehat A$ 的剩余域内射包，Noether 环上的内射直和仍内射，所以它在 $\widehat A$ 上也内射。反之 $\widehat A$ 上内射可由平坦限制标量得到 $A$ 上内射。Gorenstein 性也由完备化保持并下降（比较剩余域的 Bass 数）。因此可假设 $A$ 完备。

此时存在对偶化模 $\omega_A$，记 $D=\operatorname{Hom}_A(-,E)$。局部对偶给 $H_A^d(A)=D(\omega_A)$。Matlis 对偶的 Ext–Tor 公式或 §8 习题 5 说明 $D(\omega_A)$ 内射当且仅当 $\omega_A$ 平坦。有限局部平坦模自由，而 $\operatorname{End}_A(\omega_A)=A$ 迫使自由秩为一。因此等价于 $A$ 本身对偶化，即 Gorenstein。

---
