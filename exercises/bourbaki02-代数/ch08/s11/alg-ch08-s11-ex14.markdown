## 题面

设 K 是一个特征异于 2 的交换域。令

$$
\mathrm{A} = \mathrm{K} [ \mathrm{X}, \mathrm{Y}, \mathrm{Z} ] / (\mathrm{X} ^ {2} + \mathrm{Y} ^ {2} + \mathrm{Z} ^ {2} - 1).
$$

设 M 是 A-模 $\mathrm{A}^{3}/\mathrm{A}(\overline{\mathrm{X}},\overline{\mathrm{Y}},\overline{\mathrm{Z}})$，其中 $\overline{X}$、$\overline{Y}$ 与 $\overline{Z}$ 分别表示 X、Y 与 Z 在 A 中的像。证明 $M\oplus A$ 是自由 A-模，但 M 不是自由模。

## 解答

写 $v=(\bar X,\bar Y,\bar Z)^{\mathsf T}$，且 $v^{\mathsf T}v=1$。线性泛函 $w\mapsto v^{\mathsf T}w$ 是嵌入 $A\to A^3,\ a\mapsto av$ 的一个收缩。因此
$$
A^3=Av\oplus\ker(v^{\mathsf T}),
\qquad M\simeq\ker(v^{\mathsf T}),
$$
所以 $M\oplus A$ 自由。

原题断言 $M$ 对任意特征非 $2$ 的 $K$ 都不自由有反例。若 $K$ 含有 $i$ 使 $i^2=-1$，令 $w=(1,i,0)^{\mathsf T}$、$h=v^{\mathsf T}w$，再令 $u=w-hv$。则 $u\in\ker(v^{\mathsf T})$，$w^{\mathsf T}u=-h^2$，且 $u_1=1-h\bar X$。于是
$$
(1+h\bar X)u_1-\bar X^2 w^{\mathsf T}u=1 .
$$
这给出一个 $A$ 线性泛函将 $u$ 送到 $1$，从而把 $M$ 分解成 $Au\oplus L$，其中 $Au\simeq A$，$L$ 为秩一投射模。由 $M\oplus A\simeq A^3$ 取最高外幂得 $\bigwedge^2 M\simeq A$，而 $\bigwedge^2(Au\oplus L)\simeq L$，故 $L\simeq A$，即 $M$ 自由。这特别适用于 $K=\mathbb C$。

若 $K=\mathbb R$，则非自由性确实成立。若 $M$ 自由，取一组基的第一项，并把它视为 $\ker(v^{\mathsf T})$ 的元素。它在实球面 $S^2$ 的每点求值，得到连续切向量，且处处非零：对该基元素取值 $1$ 的线性泛函也可在每点求值。将此切向量场归一化成 $U(x)$，则 $(x,t)\mapsto\cos t\,x+\sin t\,U(x)$（$0\le t\le\pi$）是 $S^2$ 上恒等映射到对径映射的同伦，因为 $x$ 与 $U(x)$ 正交且皆为单位向量。但这两个映射的度分别为 $1$ 和 $-1$，矛盾。因此在实数域上 $M$ 不自由。任意可嵌入 $\mathbb R$ 的 $K$ 也同样不自由，因为自由性会保持到实数域的基变换。

---
