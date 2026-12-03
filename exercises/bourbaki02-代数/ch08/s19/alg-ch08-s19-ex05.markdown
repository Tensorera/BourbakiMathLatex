## 题面

¶ 设 K 的特征 ≠ 2。设 F 是一个不一定结合的交错凯莱 K-代数（III, 附录， No. 2）；我们把它的共轭记作 $s : x \mapsto \overline{x}$，把它的凯莱迹与凯莱范数分别记作 T 与 N。我们说 F 的一个子代数 E 是非退化的，如果对 E 的每个非零元素 x，存在一个 $x' \in E$ 使得 $\mathrm{T}(x\overline{x}') \neq 0$。

a) 证明等式 $x(\overline{z}y) + z(\overline{x}y) = \mathrm{T}(\overline{x}z)y = (yx)\overline{z} + (yz)\overline{x}$（对 F 中的 x, y, z；化归为 z = x 的情形）。

b) 设 E 是 F 的一个包含 1、异于 F、在 s 下稳定且在 K 上有限维的子代数；设 E 与 F 都是非退化的。证明存在 F 的一个非零元素 j，使得 $T(xj) = 0$（对每个 $x \in E$）且 $N(j) \neq 0$。我们有 $\overline{j} = -j$，$xj = -j\overline{x}$（对每个 $x \in E$），以及 $j^{2} = \gamma1_{F}$（其中 $\gamma = -N(j)$）。

c) 设 $x$ 与 $y$ 是 E 的元素。证明公式 $x(yj) = (yx)j = (yj)\overline{x}$ 与 $(xj)(yj) = \gamma \overline{y}x$（用 $a$ ) 与 III, 附录， 第 654 页，习题 2）。

$d$ ) 证明 $\mathrm{E} + \mathrm{E}j$ 是 F 的一个非退化子代数，它在 $s$ 下稳定，维数为 $2\dim (\mathrm{E})$，且可等同于 $(\mathrm{E},s)$ 的、由 $\gamma$ 定义的凯莱扩张。由 III, 附录， No. 2, 第 614 页，命题 3 推出 E 是结合的。

e) 由上述结果推出，非退化交错凯莱 K-代数是下列这些：

(i) 赋予恒等对合的 K-代数 $\mathrm{K}$

(ii) K 上型为 $(\alpha,0)$（其中 $\alpha\neq0$）的二次代数

(iii) K 上型为 $(\alpha,0,\gamma)$（其中 $\alpha\gamma\neq0$）的四元数代数

(iv) $\mathrm{K}$ 上型为 $(\alpha, 0, \gamma, \delta)$（其中 $\alpha \gamma \delta \neq 0$）的八元数代数。

（构造一个凯莱扩张的序列 $K \subset E_{1} \subset E_{2} \subset \cdots \subset F$，并注意一个八元数代数不是结合的。）

f) 证明一个其非零元素都可逆的交错凯莱 K-代数是上述类型之一。

$g$ ) 设 R 是一个极大序域。证明一个其非零元素都可逆的交错凯莱 R-代数同构于 R、C、H 或 O（VIII, 第 368 页，注 1）。

## 解答

a) $\bar x=T(x)-x$，故交错性给 $x(\bar x y)=(x\bar x)y=N(x)y$ 与 $(yx)\bar x=yN(x)$。将 $x$ 换成 $x+z$ 并减去两对角项，极化恒等式给题式。

b) 范数的极化形式为 $\langle x,z\rangle=T(x\bar z)=T(\bar xz)$，对称。因为 $E$ 有限维且非退化，$F=E\oplus E^\perp$，补空间非零且非退化。特征不为二意味着其中有 $N(j)\ne0$ 的向量（否则极化恒零）。$1\in E$ 给 $T(j)=0$，故 $\bar j=-j$，$j^2=-N(j)=\gamma$。由 $x\bar j+j\bar x=\langle x,j\rangle=0$ 得 **$xj=j\bar x$**；题面的负号在 $x=1$ 即矛盾。

c) 用 a) 且 $x\perp j$，有 $x(\bar j y)+j(\bar x y)=0$。因 $j b=\bar b j$（$b\in E$），整理为 $x(\bar yj)=(\bar y x)j$，将 $y$ 换为 $\bar y$ 即第一式。a) 的右手版本直接给 $(yj)\bar x=(yx)j$。再用交错代数的 Moufang 恒等式，
$$
(xj)(yj)=(j\bar x)(yj)=\bigl(j(\bar x y)\bigr)j
=(\overline{\bar x y}\,j)j=\gamma\bar y x.
$$

d) 由乘法表知和封闭，且 $\overline{xj}=-xj$。它是直和：$Ej$ 各元与 $E$ 正交，因为 $x(yj)\in Ej$ 且 $Ej$ 元素的迹为零；乘 $j$ 单射，由交错性可再乘 $j$ 得 $\gamma$ 倍。乘法表还给 $T((xj)\overline{yj})=-\gamma T(\bar yx)$，故 $Ej$ 上限制非退化。因而这是非退化的凯莱加倍。由 III 所引命题，加倍代数若交错且参数非零，其原代数 $E$ 必结合。

e) 从含幺的 $K$ 出发，每次若它还是真子代数，就按 d) 加倍。维数和参数依次给 $1,2,4,8$ 的所述标准类型，参数都非零。八元数代数不结合，按 d) 不能再被真包含在这样的非退化交错凯莱代数内。反之这些带非零参数的加倍均非退化且交错，可由乘法表和加倍性质检验。

f) 若所有非零元素可逆，$N(x)=x\bar x$ 对非零 $x$ 不会是零（交错代数的逆性质，且 $\bar x\ne0$）。$\langle x,x\rangle=2N(x)\ne0$，故非退化，适用 e)。

g) 极大序域为实闭域。每个加倍参数 $\gamma=j^2$ 必为负：若为正，写成 $c^2$，则 $(j-c)(j+c)=0$，而 $j$ 非标量。在实闭域，负参数可缩放成 $-1$。所以各加倍分别得到实闭基域自身、其复化、Hamilton 四元数及实型八元数。其范数为平方和，故这些代数确为除代数。

---
