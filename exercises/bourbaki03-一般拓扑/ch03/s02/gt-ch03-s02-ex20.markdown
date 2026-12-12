## 题面

设 H、H' 是半拓扑群 G 的两个子群，使得 $H' \subset H$ 。试证：若 $f, f'$ 分别是 G 到 G/H 与 $G/H'$ 上的典范映射，则存在唯一的映射 $\varphi$ （$G/H'$ 到 G/H 上的），使得 $f = \varphi \circ f'$ ；$\varphi$ 是连续的且是开的。此外若 $H'$ 在 H 中是开的，则 $G/H'$ 的每一点 x 有一个邻域 V ，使得 $\varphi$ 在 V 上的限制是 V 到 G/H 中 $\varphi(x)$ 的一个邻域上的同胚。

## 解答

两套陪集关系一细一粗，故存在唯一的满射 $\varphi(gH')=gH$。由 $f'$ 是商映射而 $f=\varphi f'$ 连续，$\varphi$ 连续。对 $O\subset G/H'$ 开，有 $\varphi(O)=f((f')^{-1}(O))$。两陪集投影开（开集的饱和是平移的并），故 $\varphi$ 也开。

但局部同胚的后半句不能推广到任意半拓扑群。给无限群 $G=(\mathbb Z/2)\times\mathbb Z$ 赋予余有限拓扑。取 $H=(\mathbb Z/2)\times\{0\}$、$H'=\{e\}$。$H$ 的诱导拓扑离散，故 $H'$ 在 $H$ 中开；然而每个非空开集 $W$ 与其经任意固定 $h\in H\setminus H'$ 的右平移 $Wh$ 必相交。因此每个邻域都含两个同一 $H$-陪集的不同点，商映射无法局部单射。

若 $G$ 为拓扑群，则题述后半句成立。取单位元开邻域 $O$ 使 $O\cap H\subset H'$，再取开 $U$ 使 $U^{-1}U\subset O$。若 $x,y\in U$ 有 $xH=yH$，则 $x^{-1}y\in H\cap U^{-1}U\subset H'$。故 $\varphi$ 在开邻域 $f'(U)$ 上单射，并因连续且开而为同胚。再以左平移得到每一点的结论。

---
