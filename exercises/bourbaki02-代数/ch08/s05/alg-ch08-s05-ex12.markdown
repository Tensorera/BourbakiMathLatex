## 题面

¶ 设 A 是一个环，P 是一个有限生成 A-模。证明下列性质等价：

(i) A-模 P 是投射的且是生成模。

(ii) A-模 $\mathrm{P}^{(\mathbf{N})}$ 与 $\mathrm{A}_s^{(\mathbf{N})}$ 同构。

（为证蕴含关系 $(\mathrm{i})\Rightarrow(\mathrm{ii})$，用归纳法构造整数的严格递增序列 $(n_{k})$ 与 $(m_{k})$ 以及 A-模的满同态 $f_{k}:A_{s}^{n_{k}}\to P^{m_{k}}$ 与 $g_{k}:P^{m_{k+1}}\to A_{s}^{n_{k}}$，使得 $g_{k-1}\circ f_{k}$ 与 $f_{k}\circ g_{k}$ 是典范投影。）

## 解答

**(i) $\Rightarrow$ (ii).** 有限生成投射性使 $P$ 成为某个 $A^r$ 的直因子，生成性使 $A$ 成为某个 $P^s$ 的直因子。令 $X=A^{(\mathbf N)}$、$Y=P^{(\mathbf N)}$，取可数份可得 $Y$ 是 $X$ 的直因子、$X$ 也是 $Y$ 的直因子。若 $X=Y\oplus Q$，则
$$
X\oplus Y\simeq X^{(\mathbf N)}\oplus Y
\simeq Y^{(\mathbf N)}\oplus Y\oplus Q^{(\mathbf N)}
\simeq X^{(\mathbf N)}\simeq X .
$$
交换 $X,Y$ 用另一分裂同理得 $X\oplus Y\simeq Y$。所以 $X\simeq Y$。零模情形或者零环情形由定义直接得到。

**(ii) $\Rightarrow$ (i).** $P$ 是自由模 $A^{(\mathbf N)}$ 的一个直因子，故投射。而 $A$ 是 $P^{(\mathbf N)}$ 的一个直因子，故 $P$ 生成。亦可将 $P^{(\mathbf N)}\twoheadrightarrow A$ 限制在某个有限直和上，因为 $1$ 的任一原像仅有有限支撑。

---
