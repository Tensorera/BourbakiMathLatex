## 题面

设 A 是一个环。用 $\mathcal{I}(A)$ 表示由偶 $(n,p)$（其中 n 是整数，p 是 $M_{n}(A)$ 中的一个幂等元）组成的集。在 $\mathcal{I}(A)$ 上定义一个加法：令 $(m,p)+(n,q)=(m+n,\begin{pmatrix} p & 0 \\ 0 & q \end{pmatrix})$。

a) 设 $\mathcal{P}(A^{\circ})$ 是有限生成投射右 A-模的类所成的幺半群。设 $\varphi: \mathcal{I}(A) \to \mathcal{P}(A^{\circ})$ 是由 $\varphi(n,p) = \operatorname{cl}(\operatorname{Im}p)$ 定义的映射。证明 $\varphi$ 是一个满同态，且元素 $(m,p)$ 与 $(n,q)$（都属于 $\mathcal{I}(A)$）在 $\varphi$ 下有相同的像当且仅当存在 $a \in M_{m,n}(A)$ 与 $b \in M_{n,m}(A)$，使得 ab = p 且 ba = q。

b) 由此推出群 $K_{0}(A)$ 与 $K_{0}(A^{\circ})$ 同构。

## 解答

**(a)** 将矩阵作为列型自由右模之间的映射。幂等矩阵的像是自由模的直和因子，故为有限生成投射模；反过来每个有限生成投射模均是某个有限秩自由模的直和因子，取对应投影便得到这样的表示。块对角投影的像是各像的直和，所以 $\varphi$ 是满同态。

若 $ab=p,\ ba=q$，则 $pa=aq$、$qb=bp$，故 $a,b$ 分别限制为从 $\operatorname{im}q$ 到 $\operatorname{im}p$ 及反方向的映射，两个限制互为逆。反过来，若 $u:\operatorname{im}q\to\operatorname{im}p$ 是同构，则将 $u\circ q$ 和 $u^{-1}\circ p$ 分别复合到自由模中的包含映射，所得矩阵 $a,b$ 满足 $ab=p,\ ba=q$。

**(b)** 把矩阵转置后视为对边环上的矩阵，乘积次序反转。因此上述等价关系在转置下保持，且转置保持块直和，从而给出有限生成投射右、左模的同构类幺半群之间的同构。取群完备化即得 $K_0(A^\circ)\simeq K_0(A)$。

---
