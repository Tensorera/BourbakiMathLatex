## 题面

除非另有说明，以下巴拿赫空间与希尔伯特空间均假定为复空间。

设 $u$ 为复希尔伯特空间 E 上的一个对称部分算子。映射 $\lambda \mapsto \dim \operatorname{Ker}(\lambda 1_{\mathrm{E}} - u^{*})$ （从 $\mathbf{C}$ 到 $\overline{\mathbf{N}}$ ）在 $u$ 的预解集上是局部常数的。

## 解答

由伴随定义，
$$
\ker(\lambda I-u^*)=(\operatorname{im}(\bar\lambda I-u))^\perp.
$$
设 $\lambda_0$ 在预解集。因 $u$ 对称，对 $x\in\operatorname{dom}u$ 有
$$
\|(\bar\lambda_0 I-u)x\|=\|(\lambda_0 I-u)x\|
\ge c\|x\|
$$
对某个 $c>0$ 成立，前一个等号由展开范数平方及 $\langle x,ux\rangle\in\mathbb R$ 得到。记 $T_0=\bar\lambda_0 I-u$，$V_0=\overline{\operatorname{im}T_0}$。由下界，$T_0^{-1}$ 从 $\operatorname{im}T_0$ 连续延拓到 $V_0$；再与 $E$ 到 $V_0$ 的正交投影复合，得到 $B\in\mathcal L(E)$ 且 $BT_0x=x$。

对 $\lambda$ 足够接近 $\lambda_0$，$W=I+(\bar\lambda-\bar\lambda_0)B$ 由 Neumann 级数可逆，而
$$
\bar\lambda I-u=WT_0,\qquad
\overline{\operatorname{im}(\bar\lambda I-u)}=W V_0.
$$
$W$ 给出相应商 Hilbert 空间间的有界同构，故其 Hilbert 维数相同（等价地，其逆的伴随把两个正交补互相同构）。由第一式，所求维数局部常数。论证实际上在任一具有上述下界的点也适用。

---
