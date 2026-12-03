## 题面

设 $\mathbf{K}$ 是一个域， $\Omega$ 是 $\mathbf{K}$ 的一个扩张，且 $\mathbf{E}$ , $\mathbf{F}$ 是 $\mathbf{K}$ 上线性不相交的子扩张。设 $\mathbf{C}$ 为 K-代数 $\mathbf{K}[\mathbf{E} \cup \mathbf{F}]$ ，它同构于 $\mathbf{E} \otimes_{\mathbf{K}} \mathbf{F}$ 。

a) 设 $E'$ （相应地 $F'$ ) 是 E（相应地，F）的一个子扩张，并令 $C' = K[E' \cup F']$ 。若 $C'$ 中的元素 a 在 C 中可逆，则 $a^{-1} \in C'$ 。（归结为情形 $F' = F$ 。设

设 E'' 是 E' 在向量 E'-空间 E 中的一个补空间，从而 C 同构于 C' ⊕ (E'' ⊗\_K F)。在此分解下写出乘以 a 的矩阵。）

\* b) 证明：若 C 是域，则 E 或 F 在 K 上是代数的。（若 $x \in E$ 和 $y \in F$ 在 K 上都是超越的，取 $E' = K(x)$ , $F' = K(y)$ 且 $a = x + y$ 如在 a) 中那样。） \*

## 解答

**a)** 线性不相交给出所述张量识别，也给出 $C'\simeq E'\otimes_K F'$。选取 $E'$ 线性、$F'$ 线性的投影 $p\colon E\to E'$ 与 $q\colon F\to F'$，分别限制为该子域上的恒等。$p\otimes q$ 是 $C$ 到 $C'$ 的 $C'$ 线性投影，且把 $1$ 送到 $1$。若 $a\in C'$ 且 $ab=1$ 在 $C$ 中成立，应用此投影便得 $a(p\otimes q)(b)=1$。由逆元唯一，$b\in C'$。

**b)** 若两边都不是代数的，各取超越元 $x\in E$、$y\in F$。线性不相交说明所有 $x^i y^j$ 在 $K$ 上独立，故 $x,y$ 代数无关。于是 $K[K(x)\cup K(y)]$ 是 $K[x,y]$ 对所有形如 $p(x)q(y)$（两因子非零）的元素作局部化。$x+y$ 在这里不可逆。否则可在 $K[x,y]$ 中写成 $(x+y)r(x,y)=p(x)q(y)$，代入 $y=-x$ 得 $0=p(x)q(-x)$，矛盾。若 $C$ 是域，$x+y\ne0$ 在 $C$ 中可逆，a) 却迫使其逆已经在上述子环中。这一矛盾说明至少有一边为代数扩张。

---
