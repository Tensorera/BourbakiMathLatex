## 题面

¶ 设 P 是一个右零的投射 A-复形，n 是一个整数 ≥ 0。证明以下条件是等价的：

α) 存在一个由有限生成投射 A-模构成的复形 $\mathbf{P}'$ ，使得 $\mathbf{P}_i' = 0$ （对 $i > n$ 或 $i < 0$ ），以及一个态射 $f: \mathbf{P}' \to \mathbf{P}$ ，使得 $\mathbf{H}_i(f)$ 对 $i < n$ 为双射且对 $i = n$ 为满射。

β) 对于A-模的每个滤过归纳系统 $(M_{\alpha})_{\alpha \in I}$ ，典范同态

$$
\varinjlim \mathrm{H} ^ {i} (\operatorname{Homgr} _ {\mathrm{A}} (\mathrm{P}, \mathrm{M} _ {\alpha})) \rightarrow \mathrm{H} ^ {i} (\operatorname{Homgr} _ {\mathrm{A}} (\mathrm{P}, \varinjlim \mathrm{M} _ {\alpha}))
$$

对 $i < n$ 是双射的，对 $i = n$ 是单射的。

γ) 对任意右 A-模族 $(\mathbf{N}_{\alpha})_{\alpha\in I}$ ，典范同态

$$
\mathrm{H} _ {i} ((\prod_ {\alpha} \mathrm{N} _ {\alpha}) \otimes_ {\mathrm{A}} \mathrm{P}) \rightarrow \prod_ {\alpha} \mathrm{H} _ {i} (\mathrm{N} _ {\alpha} \otimes \mathrm{P})
$$

对 $i < n$ 是双射的，对 $i = n$ 是满射的。

（为了证明 $\alpha$ ）蕴含 $\beta$ ）和 $\gamma$ ），将习题 4 应用于 $f$ 的锥。为证明 $\beta$ ）

或 γ) 蕴含 α)，对 n 进行归纳，应用习题 4、第 170 页习题 18 及第 174 页习题 10。)

## 解答

**$\alpha\Rightarrow\beta,\gamma$。** 对 $C=\operatorname{Cone}(f)$，同调长列给出 $H_i(C)=0$（$i\le n$）。对它用第 4 题和锥的正合列，得到
$$
H^i\operatorname{Hom}(P,M)\to H^i\operatorname{Hom}(P',M),\qquad
H_i(N\otimes P')\to H_i(N\otimes P)
$$
在 $i<n$ 为同构，在 $i=n$ 分别为单射与满射。对 $P'$ 的每一项，Hom 的滤过直极限和张量的积比较都是同构，因为各项有限生成投射；正合性给出同调比较同构。两张自然交换图遂给出 $P$ 的相应结论。

**基步 $n=0$。** 记 $U=H_0(P)$。第 4 题把两项条件分别化为 $\operatorname{Hom}_A(U,-)$ 的滤过直极限比较为单射，以及 $-\otimes_A U$ 的积比较为满射。前者取系统 $U/K$（$K$ 遍历有限生成子模），其极限为零；恒等映射的类必须已在某个 $U/K$ 中为零，因此 $U=K$。后者取由 $U$ 全部元素作下标的右模族 $A_A$，与第 3 题同理也推出 $U$ 有限生成。将其一组生成元提升到 $P_0$，映射一个次数零的有限自由模进去即得 $\alpha$。

**归纳步。** 若对 $P,n$ 有 $\beta$ 或 $\gamma$，先对 $n-1$ 用归纳，得到 $f:F\to P$，其中 $F$ 在 $[0,n-1]$ 之外为零，并在低于 $n-1$ 次同调上同构、在 $n-1$ 次上满射。置 $C=\operatorname{Cone}(f)$，故 $H_i(C)=0$（$i<n$）。为简明，以 $H^i(X;M)$ 表示 Hom 复形的同调，以 $H_i(N;X)$ 表示张量复形的同调。对 $\beta$ 使用正合段
$$
H^{n-1}(P;M)\to H^{n-1}(F;M)\to H^n(C;M)\to H^n(P;M)\to0.
$$
第一、二项的比较是同构，第四项比较是单射，因此第三项的比较是单射。对 $\gamma$ 使用
$$
0\to H_n(N;P)\to H_n(N;C)\to H_{n-1}(N;F)\to H_{n-1}(N;P).
$$
第一项比较是满射，后三项中的末两项比较是同构，因此第二项的比较是满射。这些推论分别由比较两段箭头的余核或核再用短正合列得到。

第 4 题用在 $C$ 上，将所得条件变成 $H_n(C)$ 的 Hom 或张量条件；前一段的有限生成论证给出 $H_n(C)$ 有限生成。选有限个代表生成其同调的循环 $(x_j,y_j)\in P_n\oplus F_{n-1}$，锥约定为 $d(x,y)=(d_Px+f y,-d_Fy)$。在 $F_n=0$ 处接上有限自由的基 $e_j$，定 $d_F(e_j)=-y_j$、$f(e_j)=x_j$，循环条件正保证这是扩张的链映射。新锥在 $n+1$ 次新增元素 $(0,e_j)$，其边界是 $(x_j,y_j)$；因此新锥在 $n$ 及更低各次无同调。由锥的长列，扩张后的映射具 $\alpha$ 的同调性质。

---
