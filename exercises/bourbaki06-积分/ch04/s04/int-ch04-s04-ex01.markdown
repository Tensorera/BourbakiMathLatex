## 题面

设 H 是可积函数所成的一个集合，按关系 $\leqslant$ 有向，这些函数 $\geqslant 0$ 且满足 $\sup N_{1}(f) < +\infty$。设 g 是 H 的上包络；为使 g 可积且 $f \in H$

在 $L^{1}$ 中，g 的类 $\widetilde{g}$ 是诸函数 $f \in H$ 的类所成有向集的截口滤子之极限，这必须且只须：对每个 $\varepsilon > 0$，存在一个函数 $f_{1} \in H$、一个由下半连续可积函数组成且按 $\leqslant$ 有向的集 B、以及一个映射 $f \mapsto f^{*}$，它定义在集 $H_{1}$（由诸函数 $f \in H$ 中 $\leqslant f_{1}$ 者组成）上且取值于集 B，使得 $f \leqslant f^{*}$ 且 $\mathrm{N}_{1}(f^{*} - f) \leqslant \varepsilon$ 对每个函数 $f \in H_{1}$ 成立（利用 No. 4 的定理 3）。

## 解答

本文用 $|\mu|$ 度量 $L^1$ 误差，记 $M=\sup_{f\in H}\int f\,d|\mu|$。英文原题的尾部 $H_1$ 是 $\{f\in H:f\ge h\}$。另有一处条件需补足：若只要求 $f\mapsto f^*$ 取值于某个有向族 $B$，而不要求这个映射满到 $B$ 或其像本身有向，则所给条件并不充分。事实上，定理 3 总能为每个 $f\in H$ 单独选取一个下半连续可积上界，使误差小于 $\varepsilon$。取 $B$ 为所有非负下半连续可积函数，它在取最大值下有向。以 $[0,1]$ 上有限子集的指示函数族为 $H$，此条件成立且所有类皆零，而 $g=1$ 的类非零，故不满足结论。

下面证明将 $B$ 取为这些 $f^*$ 所成的有向像时的等价命题。若结论成立，由定理 3 取下半连续可积 $b\ge g$，使 $\int(b-g)\,d|\mu|<\varepsilon/2$。再取 $h\in H$ 使 $\int(g-h)\,d|\mu|<\varepsilon/2$。对每个 $f\ge h$，令 $f^*=b$，则 $f\le b$ 且 $\int(b-f)\,d|\mu|<\varepsilon$，而 $B=\{b\}$ 有向。

反过来，若修正条件成立，$H_1$ 共尾，故 $b=\sup B$ 是 $g$ 的下半连续上界。由下半连续函数的有向上积分定理，
\[
\int b\,d|\mu|=\sup_{f\in H_1}\int f^*\,d|\mu|\le M+\varepsilon.
\]
故 $b$ 可积。另取 $u\in H$ 使 $\int u\,d|\mu|>M-\varepsilon$，从而 $u\le g\le b$ 且 $\int(b-u)\,d|\mu|<2\varepsilon$。任意小的 $\varepsilon$ 下均可如此夹逼，所以可积性判据（§3 第 4 目命题 8）给出 $g$ 可积，且 $\int g\,d|\mu|=M$。对 $f\in H$，$N_1(g-f)=M-\int f\,d|\mu|$，沿有向尾部趋零，得所需极限。

---
