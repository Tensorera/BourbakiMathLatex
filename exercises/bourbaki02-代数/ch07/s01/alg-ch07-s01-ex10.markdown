## 题面

设 $d$ 为一个不被 $>1$ 的平方数整除的有理整数。在二次域 $\mathbf{K} = \mathbf{Q}(\sqrt{d})$ 中，我们将考察单位，即环 $\mathbf{A}$ ——$\mathbf{K}$ 的整数环——中的可逆元素（习题8，b））。

a) 如果 $d < 0$ （“虚二次域”），则证明 $K$ 的单位只有 1 和 -1，但 $d = -1$ 例外，此时 $i$ 和 -i 也是单位；以及 $d = -3$ 的情形，此时四个数 $1/2(\pm 1 \pm \sqrt{-3})$ 也是单位。

b) 从现在起假设 $d > 0$ （“实二次域”），并假设 $\mathbf{K}$ 嵌入到 $\mathbf{Q}$ 的一个极大序扩张中 (VI, 第～25页)，\* 例如在 $\mathbf{R}$ 中. \* 证明正单位构成 K 的单位群 U 的子群 $U'$ ，并且 U 是 $U'$ 与 $\{-1,1\}$ 的直积.

c) 证明 K 的单位是范数为 1 或 -1 的整数。

$d$ ) 证明群 $\mathbf{U}^{\prime}$ 是非平凡的（令 D 表示整数基的判别式（习题 8， $c$ )；证明 K 中的整数 $\alpha$ （满足 $\mathbf{N}(\alpha)\leqslant \mathbf{D}$ ）被划分为模 U 的有限多个同余类；在每个类中选取一个整数 $\beta_{i}$ ；如果 B 是一个有理数，使得 $0 < \mathrm{B} < \inf (|\beta_i|)$ ，证明（习题9）存在 K 的一个整数 $\beta$ ，满足 $0 < |\beta |\leqslant \mathrm{B}$ 且 $\mathbf{N}(\beta)\leqslant \mathbf{D}$ ；由此推出某个 $\beta \beta_{i}^{-1}$ 是一个单位 $\eta$ ，满足 $|\eta| < 1$ ).

e) 证明： $\mathbf{U}'$ 同构于 $\mathbf{Z}$ （证明存在一个单位 $\varepsilon$ ，使得 $|\varepsilon| < 1$ 且 $|\varepsilon|$ 在具有此性质的数中尽可能大，利用习题9以及事实 $|\overline{\xi}| = |\xi|^{-1}$ （对单位成立）。

f) 证明在 $\mathbf{Q}(\sqrt{2})$ 中，元素 $\sqrt{2} - 1$ 是 $\mathbf{U}'$ 的一个生成元，且其范数为 $-1$ .

$g$ ) 证明如果 $d$ 有一个素因子 $p$ （形如 $4n - 1$ ），则 $\mathbf{U}'$ 的每个生成元都具有范数 1。（注意， $-1$ 在域 $\mathbf{F}_p$ 中不能是平方数，利用 V，第 93 页，命题 1，c)。

## 解答

**(c)** 先证单位判据。共轭保持整数环 $A$，故若 $N(\alpha)=\pm1$，则 $\alpha^{-1}=\bar\alpha/N(\alpha)\in A$。反之，若 $\alpha$ 和 $\alpha^{-1}$ 都在 $A$ 中，则其整数范数相乘为 $1$，所以 $N(\alpha)=\pm1$。

**(a)** 令 $q=-d>0$。范数为 $a^2+qb^2$，对非零元为正，因此单位须满足 $a^2+qb^2=1$。若 $d\not\equiv1\pmod4$，第 8 题给出 $a,b\in\mathbb Z$。除 $(\pm1,0)$ 外，只有 $q=1$ 时还有 $(0,\pm1)$。若 $d\equiv1\pmod4$，则 $u=2a,v=2b$ 为同奇偶整数，且 $u^2+qv^2=4$。若 $v$ 为偶数且非零，则 $q\ge3$ 使左边超过 $4$。若 $v$ 为奇数，则须 $q=3$、$u,v=\pm1$，恰给出所列四个单位。

**(b)** 正单位对积和倒数封闭。每个单位都能唯一地写成一个正单位乘以 $1$ 或 $-1$，且乘法交换，故 $U=U'\times\{\pm1\}$。

**(d)** 这里提示中的有界条件须取 $0<|N(\alpha)|\le D$。若只要求 $N(\alpha)\le D$，例如在 $\mathbb Q(\sqrt2)$ 中，$m(\sqrt2-1)$ 的范数为 $-m^2$，会给出无穷多个相伴类。对绝对值有界条件，若 $N(\alpha)=M\ne0$，有 $MA\subset\alpha A$。$A$ 是秩为 $2$ 的整数格，$A/MA$ 有限，故包含 $MA$ 的理想只有有限多个。于是当 $M$ 取有限多个非零整数值时，主理想 $\alpha A$ 只有有限多个，等价地 $\alpha$ 的相伴类有限。

由第 VI 章 §2 第 26 题的阿基米德序域嵌入结论，实二次域的所选序可视为实嵌入。将 $\alpha\in A$ 映为 $(\alpha,\bar\alpha)\in\mathbb R^2$，第 8 题给出的任一整数基的基本格面积为 $\sqrt D$。取各非零相伴类的代表 $\beta_j$，并选有理数 $0<B<\min_j|\beta_j|$。由第 9 题，矩形界 $|\beta|\le B,\ |\bar\beta|\le\sqrt D/B$ 内有一个非零格点。因此 $0<|N(\beta)|\le\sqrt D\le D$。它与某个 $\beta_j$ 相伴，所以 $\eta=\beta/\beta_j$ 是单位，且 $0<|\eta|<1$。乘以合适的符号便在 $U'$ 中得到非平凡单位。

**(e)** 先由 (d) 取 $c\in U'$ 满足 $0<c<1$。若单位 $u\in[c,1]$，则 $|\bar u|=u^{-1}\le c^{-1}$，所以这些单位对应到有界矩形内的格点，只有有限个。故 $U'\cap(0,1)$ 中存在最大元素 $\varepsilon$。对任意 $u\in U'$，用实数中的幂的增长或趋零，取整数 $k$ 使 $\varepsilon^{k+1}<u\le\varepsilon^k$。则 $u\varepsilon^{-k}$ 是 $(\varepsilon,1]$ 内的正单位，只能是 $1$。因此 $U'=\langle\varepsilon\rangle\simeq\mathbb Z$。

**(f)** $\varepsilon=\sqrt2-1$ 满足 $0<\varepsilon<1$ 且 $N(\varepsilon)=-1$。若还有单位 $u=a+b\sqrt2$ 严格介于它和 $1$ 之间，则 $|\bar u|<1+\sqrt2$，从而 $|a|<(2+\sqrt2)/2<2$、$|b|<(2+\sqrt2)/(2\sqrt2)<2$。在 $a,b\in\{-1,0,1\}$ 中，满足范数为 $\pm1$ 的数只有 $\pm1$ 及 $\pm1\pm\sqrt2$，没有一个严格介于 $\varepsilon$ 与 $1$ 之间。故 $\varepsilon$ 正是 (e) 所取的生成元。

**(g)** 若某单位的范数为 $-1$，写成 $a+be$，取 $u=2a,v=2b\in\mathbb Z$，则 $u^2-dv^2=-4$。模素数 $p\mid d$ 得 $(u/2)^2=-1$。但 $p\equiv3\pmod4$ 时 $\mathbb F_p^\times$ 不含阶为 $4$ 的元素，矛盾。所以所有单位的范数均为 $1$，特别是正单位群的每个生成元。

---
