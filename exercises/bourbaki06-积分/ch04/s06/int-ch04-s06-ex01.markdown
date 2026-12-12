## 题面

设 $f$ 与 $g$ 是两个可测数值函数，使得 $a = \mathrm{M}_{\infty}(f)$ 与 $b = \mathrm{M}_{\infty}(g)$ 有限；证明：为使 $\mathrm{M}_{\infty}(f + g) = \mathrm{M}_{\infty}(f) + \mathrm{M}_{\infty}(g)$，必要且充分的是，对每对实数 $\alpha, \beta$（满足 $\alpha < a$、$\beta < b$），由 $x \in X$（使 $\alpha \leqslant f(x)$ 且 $\beta \leqslant g(x)$ 同时成立者）组成的集不是局部可忽略的。

## 解答

记 $M_\infty$ 为关于局部几乎处处不等式的上确界。局部几乎处处有 $f\le a,\ g\le b$，故 $M_\infty(f+g)\le a+b$。若每个交集 $\{f\ge\alpha\}\cap\{g\ge\beta\}$ 都非局部可忽略，则在该交集上 $f+g\ge\alpha+\beta$，所以 $M_\infty(f+g)\ge\alpha+\beta$。令 $\alpha\uparrow a,\ \beta\uparrow b$，即得等号。

反之，若某个这样的交集局部可忽略，则在其外至少有一个严格不等式 $f<\alpha$ 或 $g<\beta$。因此局部几乎处处有 $f+g\le\max(\alpha+b,a+\beta)<a+b$，与等号矛盾。

---
