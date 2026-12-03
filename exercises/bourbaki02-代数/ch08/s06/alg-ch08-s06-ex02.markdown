## 题面

设 M、N 是 A-模，m、n 是 $\geqslant 1$ 的整数。设 M 是 $N^{n}$ 的一个直因子，N 是 $M^{m}$ 的一个直因子；证明环 $\operatorname{End}_{\mathrm{A}}(\mathrm{M})$ 与 $\operatorname{End}_{\mathrm{A}}(\mathrm{N})$ 是森田等价的。

## 解答

令 $R=\operatorname{End}_A(M\oplus N)$，$e,f$ 分别为到 $M,N$ 的投影幂等元。因为 $N$ 是有限个 $M$ 的直和的直因子，$N$ 上的恒等映射是有限个经过 $M$ 的复合映射之和，将它们扩展为 $M\oplus N$ 上的映射得到 $f\in ReR$。再由 $e+f=1$ 知 $ReR=R$。同理 $RfR=R$。满幂等元的角环与原环森田等价：$Re$ 是投射有限生成左 $R$-模，且 $1$ 写成有限和 $\sum r_i e s_i$ 说明它是生成模，右作用环为 $eRe$。对 $e,f$ 应用此结论，得到 $eRe\simeq\operatorname{End}_A(M)$ 与 $fRf\simeq\operatorname{End}_A(N)$ 森田等价。

---
