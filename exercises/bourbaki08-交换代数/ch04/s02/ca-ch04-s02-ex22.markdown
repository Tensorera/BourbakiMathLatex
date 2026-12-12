## 题面

**第 22 题** ¶

设 E 是 A-模，F 是 E 的子模。

**(a)** 设 $\mathfrak{p}$ 是 $\mathbf{A}$ 的素理想，$a$ 是 $\mathbf{A}$ 的元素，使得 $a \notin \mathfrak{p}$ ，且 $\mathbf{Q} = \mathbf{F}$ : (a) 是 $\mathfrak{p}$ -准素的于 $\mathbf{E}$ 之中。证明 $\mathbf{F} = \mathbf{Q} \cap (\mathbf{F} + a\mathbf{E})$ 。

**(b)** 假设存在 $b \in \mathbf{A}$ 与 $x \in \mathbf{E}$ ，使得 $b^n x \notin \mathbf{F}$ 对所有 $n > 0$ 成立。证明：若存在整数 $n > 0$ 使 $\mathbf{F}: b^{n+1} = \mathbf{F}: b^n$ ，则 $\mathbf{F} = (\mathbf{F} + \mathbf{Ab}^n x) \cap (\mathbf{F}: (b^n))$ 。

**(c)** 假设 $\mathbf{F}$ 关于 $\mathbf{E}$ 是不可约的（《代数》，第 II 章，§ 2，习题 16），并考察以下三个性质：

(α) F 在 E 中是准素的。

(β) 对 A 的每个素理想 p，F 在 E 中关于 p 的饱和都形如 F: (a) ，其中某个 $a \notin p$ 。

$(\gamma)$ 对所有 $b \in \mathbf{A}$ ，序列 $(\mathbf{F}:(b^n))_{n \geqslant 1}$ 是平稳的。

证明条件 $(\beta)$ 、 $(\gamma)$ 中的每一个都蕴涵 $(\alpha)$ （用 (a)、(b) 及习题 18 (a)）。若 E 是有限生成的，则三个条件 $(\alpha)$ 、 $(\beta)$ 与 $(\gamma)$ 等价（参见习题 20 (b) 与 20 (c)）。

**(d)** 设 $\mathbf{K}$ 是域，$\mathbf{A}$ 是环 $\mathbf{K}[\mathbf{X},\mathbf{Y}]$ ，$\mathfrak{m}$ 是极大理想 $\mathbf{AX} + \mathbf{AY}$ （属于 $\mathbf{A}$ ）；证明理想 $\mathfrak{m}^2$ 是准素的，但不是不可约的。

**(e)** 设 A 是不必交换的环，E 是左 Noether A-模。证明 E 的每个子模 F 都是 E 中一个有限不可约子模族的交（考虑 E 的一个子模，它在那些不能写成不可约子模的有限交的子模之中是极大的）。

**(f)** 由 (e) 与 (c) 推出第 2 节定理 1 的一个新证明。

## 解答

**(a)** 在 $E/F$ 中工作，故可令 $F=0$，$Q=\ker a_E$。若 $x=ay\in Q$，则在 $E/Q$ 中 $a(y+Q)=0$。因 $a\notin\mathfrak p$，乘 $a$ 在该准素商上单射，故 $y\in Q$，从而 $x=0$。这给 $Q\cap aE=0$，拉回即得。证明实际只要求乘 $a$ 在 $E/Q$ 上单射。

**(b)** 相邻冒号子模相等后，反复对两边取同一个冒号 $(b)$，可得自 $n$ 起都相等。若 $y\in(F+Ab^nx)\cap(F:(b^n))$，则 $y\equiv c b^n x\pmod F$，且 $c b^{2n}x\in F$。所以 $cx\in F:(b^{2n})=F:(b^n)$，得 $c b^n x\in F$，于是 $y\in F$。反向包含显然。

**(c)** 置 $L=E/F\ne0$，它不可约意指两个非零子模交不为零。若有 $(\beta)$，对任一 $\mathfrak p\in\operatorname{Supp}(L)$，令 $Q=\ker(L\to L_\mathfrak p)$，则 $Q=0:(a)$ 对某个 $a\notin\mathfrak p$。在 $L/Q$ 上乘 $a$ 单射，因为它嵌入局部化，故 (a) 的证明给 $Q\cap aL=0$。而 $Q$ 真，故 $aL\ne0$，不可约性迫使 $Q=0$。因此 $L$ 嵌入其每个非零素局部化，$\mathfrak p$ 外元素乘法单射；按倍乘判据，每个弱伴随素都包含于该 $\mathfrak p$。以各弱伴随素自身作 $\mathfrak p$ 即知它们相等，得 $(\alpha)$。

若有 $(\gamma)$，对一个并非殆幂零的 $b$，取 $x$ 使 $b^nx\notin F$ 对所有 $n$ 成立。按 (b) 及不可约性，因 $F+Ab^nx\ne F$，必须 $F:(b^n)=F$，故 $b$ 在商中单射。这说明 $(\alpha)$。若 $E$ 有限生成且 $(\alpha)$ 成立，则准素根内每个 $b$ 的某个幂统一零化商，根外各幂均乘法单射，故 $(\gamma)$。关于任一素的饱和，若乘性补集不交根，则用 $a=1$；若交根，取其中一个元素的充分高幂作为 $a$，令其统一零化商，故 $(\beta)$。

**(d)** $\mathfrak m^2$ 的根是极大的 $\mathfrak m$，故准素；但它等于 $(X^2,Y)\cap(X,Y^2)$，由比较单项式即见，且两因子都严格包含它，所以不可约性不成立。

**(e)** 若存在不能写作有限不可约交的子模，由 Noether 性取其中极大者。它本身不不可约，故是两个严格较大子模的交。极大性使两个较大子模均有有限不可约分解，将两组取交便得到矛盾。

**(f)** 对交换 Noether 环上的有限生成模，所有升链 $F:(b^n)$ 都平稳。由 (c)，(e) 所得不可约分量都是准素分量，从而得到准素分解定理。

---
