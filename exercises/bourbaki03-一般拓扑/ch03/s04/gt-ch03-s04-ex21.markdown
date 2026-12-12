## 题面

设 M 是赋以半群结构的一个紧空间，使得 (i) 映射 $(x,y)\to xy$ （$M\times M$ 到 M 中的）是连续的；(ii) 对每个 $a\in M$ ，关系 ax=ay 蕴含 x=y。

a) 试证：若 $\mathbf{F}$ 是 $\mathbf{M}$ 的一个闭子集，且 $x \in \mathbf{M}$ 满足 $xF \subset F$ ，则 $xF = F$ 。[设 $y$ 是序列 $(x^n)_{n \geqslant 1}$ 在 $\mathbf{M}$ 中的一个聚点；试证 $yF = \bigcap_{n \geqslant 1} x^n F$ ，并推出 $yxF = yF$ ]。

b) 由 a) 推断：若此外对每个 $a \in M$ ，关系 xa = ya 蕴含 x = y，则 M 是一个紧拓扑群。（先证明存在一个单位元 e；为证 $x \to x^{-1}$ 是连续的，用反证法，考虑 M 上一个收敛于 e 的超滤子）。

## 解答

**a)** 若 $F=\varnothing$，等式显然。否则 $xF\subset F$ 使 $x^nF$ 成为递减的紧闭集。取幂序列的聚点 $y$，即有指标最终大于任意固定整数的子网 $x^{n_i}\to y$。对固定 $z\in F$，$x^{n_i}z\to yz$，且对于每个 $m$ 最终 $x^{n_i}z\in x^mF$，故 $yF\subset\bigcap_m x^mF$。反过来，若 $w$ 在交中，可对每个 $i$ 选 $z_i\in F$ 使 $x^{n_i}z_i=w$。由紧性取子网使 $z_i\to z\in F$，得 $w=yz$，所以等号成立。

对同一个幂子网将 $F$ 换成紧闭的 $xF$，上述论证同样给出 $yxF=\bigcap_m x^{m+1}F=\bigcap_m x^mF=yF$。由 $y$ 的左乘单射，约去 $y$ 即得 $xF=F$。

**b)** 取 $F=M$，知每个左乘都满射。固定 $a\in M$，取 $e$ 使 $ae=a$。对任意 $y$，$a(ey)=(ae)y=ay$，由左消去得 $ey=y$。再由 $(ye)a=y(ea)=ya$ 和右消去得 $ye=y$，故 $e$ 是两侧单位元。每个 $x$ 有右逆 $z$，而 $x(zx)=(xz)x=ex=x$，左消去得 $zx=e$，所以也是左逆。最后，取逆的图 $\{(x,z):xz=e\}$ 在紧 Hausdorff 空间 $M^2$ 中闭，其第一投影到 $M$ 是连续双射，因紧到 Hausdorff 而为同胚。于是取逆连续，$M$ 为紧拓扑群。

---
