## 题面

¶ 设 E 是维数 ≥2 的右向量空间，且 H₀ 是 E 的一个超平面。

(a) 证明每个自同构 $u$ （属于 $\mathbf{F}(\mathbf{E})$ ，习题 12）是 $\mathbf{SL}(\mathbf{E})$ 的一个自同构与可能还有超平面 $\mathbf{H}_0$ 的一个伸缩的乘积（对 $1_{\mathbf{E}} - u$ 的核的余维数用归纳法，并利用习题 12(a) 和 12(f)）。

(b) 证明 $\mathbf{SL}(\mathbf{E})$ 包含 $\mathrm{F(E)}$ 的换位子群，且除 $\mathbf{E}$ 是含 2 个元素的域上的二维空间这一情形外与该群相同。（为证明 $\mathbf{SL}(\mathbf{E})$ 包含 $\mathrm{F(E)}$ 的换位子群，利用 (a) 和习题 $12(f)$ 。为看出除所指出的情形外 $\mathbf{SL}(\mathbf{E})$ 包含在 $\mathrm{F(E)}$ 的换位子群中，证明对每个从 $\mathrm{F(E)}$ 到交换群的同态，平延的像是单位元，利用习题 $11(b)$ 和 $12(c)$ 。）

(c) 证明 $\mathbf{SL}(\mathbf{E})$ 等于其换位子群，除非 $\dim \mathbf{E} = 2$ 且 $\mathbf{K}$ 有 2 或 3 个元素。（若 $\dim \mathbf{E} \geqslant 3$ ，注意每个平延 $u$ 都可以写成 $vwv^{-1}w^{-1}$ ，其中 $v$ 是一个平延而 $w \in \mathbf{SL}(\mathbf{E})$ ，利用习题 12(d)。若 $\dim \mathbf{E} = 2$ ，首先注意每个自同构 $u$ —— 它关于 $\mathbf{E}$ 的一组基的矩阵具有形式 $\begin{pmatrix} \lambda & 0 \\ 0 & \lambda^{-1} \end{pmatrix}$ —— 是平延的乘积，论证如 (a)；然后考虑换位子 $uvu^{-1}v^{-1}$ ，其中 $v$ 是平延，它关于同一组基的矩阵为 $\begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}$ 。）

## 解答

**(a)** 令 $W=\ker(I-u)$，对其有限余维数归纳。余维为零时 $u=I$，余维为一时 $u$ 为平延或伸缩。若余维至少为二，选 $x\notin W$。$u(x)$ 也不在 $W$。若两者在 $E/W$ 中的像无关，可取消去 $W$ 且满足 $\phi(u(x))=1$、$\phi(x-u(x))=0$ 的形式，用平延 $I+(x-u(x))\phi$ 把 $u(x)$ 送到 $x$。若两者模 $W$ 的像相同，同样的构造成立，因为 $x-u(x)\in W$。其余情形选一个模 $W$ 与二者无关的向量，分两步作同样的构造。所用平延都固定 $W$，故与 $u$ 复合后还固定 $x$，使固定子空间余维降低。归纳得到至多剩下一个伸缩，再用习题 12(f) 把它的超平面换成 $H_0$，把共轭元并入平延群即可。

**(b)** 由 (a)，$F/\operatorname{SL}(E)$ 的每个元素可由同一超平面、同一补线上的对角伸缩代表。这些代表的换位子仍是该形式，乘数为 $K^\ast$ 的换位子，故由习题 12(f) 属于 $\operatorname{SL}(E)$。所以 $[F,F]\subseteq\operatorname{SL}(E)$。

令 $f$ 为 $F$ 到交换群的任意同态。由习题 12(c)，所有非恒等平延在其下有同一像 $z$。除 $\dim E=2$ 且 $K=\mathbb F_2$ 外，一个超平面中总可取 $a,b,a+b$ 均非零。用习题 11(b) 对应的三个平延，得到 $z^2=z$，故 $z=1$。因此所有平延属于 $[F,F]$。例外情形中没有伸缩，(a) 给出 $\operatorname{SL}(E)=F=\operatorname{GL}_2(\mathbb F_2)$。它在三个非零向量上的忠实作用给出 $S_3$，换位子群为 $A_3$，确不相等。

**(c)** 若 $\dim E\ge3$，在 $\operatorname{SL}(E)$ 的交换化中用习题 12(d) 代替 12(c)，重复 $z^2=z$ 的论证，得到完满性。

若 $\dim E=2$，习题 15(b) 给出 $\operatorname{diag}(\lambda,\lambda^{-1})\in\operatorname{SL}(E)$。它与 $I+sE_{12}$ 的换位子是 $I+(\lambda s\lambda-s)E_{12}$。若所有 $\lambda\in K^\ast$、$s\in K$ 都使该系数为零，取 $s=1$ 得 $K^\ast$ 的指数至多二，所以 $K$ 交换，且多项式 $X^2-1$ 的根至多两个，故 $|K|\le3$。因此当 $|K|>3$ 时，换位子群包含一个非恒等平延。此换位子群在 $F$ 中正规，由 12(c) 包含所有平延，所以等于 $\operatorname{SL}(E)$。当 $|K|=2$ 时该群为 $S_3$，当 $|K|=3$ 时由习题 14(g) 它有非完满商 $A_4$。这两个例外不能删去。

---
