## 题面

除非另有说明，以下的希尔伯特空间均假定为复空间。

设 E 为复希尔伯特空间，u 为 E 上的一个对称部分算子。假设存在实数 c > 0 ，使 $\langle x \mid u(x) \rangle \geqslant c \|x\|^{2}$ 对所有 $x \in \text{dom}(u)$ 成立。

证明下列条件等价：

**(i)** 部分算子 $u$ 本质自伴；

**(ii)** u 的像在 E 中稠密；

**(iii)** $u^{*}$ 的核退缩为 0。

## 解答

记 $T=\overline u$。稠定对称算子可闭，且原下界沿图闭包保持，故 $\langle x,Tx\rangle\ge c\|x\|^2$。Cauchy–Schwarz 不等式给出 $\|Tx\|\ge c\|x\|$，因 $T$ 闭，这使其像闭：若 $Tx_n$ 收敛，则 $x_n$ 为 Cauchy 列，闭图给出其极限属于定义域并映至所给极限。又因 $u$ 的图在 $T$ 的图中稠密，$\operatorname{ran}T=\overline{\operatorname{ran}u}$。

(ii) 与 (iii) 由 $\operatorname{ran}(u)^\perp=\ker(u^*)$ 等价。若 (i) 成立，则 $\ker T^*=\ker T=0$，故 $u$ 的像稠密。反之，若 (ii) 成立，$T$ 满射。给定 $y\in\operatorname{dom}T^*$，取 $x\in\operatorname{dom}T$ 使 $Tx=T^*y$。对称性给出 $T^*(y-x)=0$，而 $\ker T^*=\operatorname{ran}(T)^\perp=0$，故 $y=x$，证明 $T=T^*$。

---
