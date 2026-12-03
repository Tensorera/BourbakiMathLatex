## 题面

¶ 设 A、B 与 C 是环，$f: \mathrm{A} \to \mathrm{C}$ 与 $g: \mathrm{B} \to \mathrm{C}$ 是环同态；假设 $f$ 是满射。考虑 $\mathrm{A} \times \mathrm{B}$ 中由偶 $(a, b)$（满足 $f(a) = g(b)$）组成的子环 D。设 M 是一个 A-模，N 是一个 B-模，$u$ 是从 $\mathrm{C} \otimes_{\mathrm{A}} \mathrm{M}$ 到 $\mathrm{C} \otimes_{\mathrm{B}} \mathrm{N}$ 的一个 C-同构。用 P 表示 $\mathrm{M} \times \mathrm{N}$ 中由偶 $(m, n)$（满足 $u(1 \otimes m) = 1 \otimes n$）组成的 D-子模。

a) 假设模 M 与 N 分别具有有限基 $(e_{i})_{i\in\mathrm{I}}$ 与 $(f_{j})_{j\in\mathrm{J}}$，并且 u 在基 $(1\otimes e_{i})$ 与 $(1\otimes f_{j})$ 下的矩阵是一个以 A 为元素的逆矩阵 $(a_{ji})$ 的像。证明 D-模 P 是自由的；更精确地说，元素 $(e_{i},\sum_{j}a_{ji}f_{j})_{i\in\mathrm{I}}$ 构成 P 的一个基。

b) 设 p 与 q 是整数，$X \in \mathbf{M}_{p,q}(\mathrm{C})$ 与 $Y \in \mathbf{M}_{q,p}(\mathrm{C})$ 是满足 $XY = I_{p}$ 与 $YX = I_{q}$ 的矩阵。证明方阵 $\begin{pmatrix} X & 0 \\ 0 & Y \end{pmatrix}$ 是某个以 A 为元素的逆矩阵的像，利用恒等式

$$
\left( \begin{array}{c c} X & 0 \\ 0 & Y \end{array} \right) = \left( \begin{array}{c c} I _ {p} & X \\ 0 & I _ {q} \end{array} \right) \left( \begin{array}{c c} I _ {p} & 0 \\ - Y & I _ {q} \end{array} \right) \left( \begin{array}{c c} I _ {p} & X \\ 0 & I _ {q} \end{array} \right) \left( \begin{array}{c c} 0 & - I _ {p} \\ I _ {q} & 0 \end{array} \right).
$$

c) 假设模 M 与 N 是自由且有限生成的。由 a) 与 b) 推出 D-模 P 是投射且有限生成的。

d) 假设 M 与 N 是投射且有限生成的。构造一个 A-模 $M'$ 与一个 B-模 $N'$，使得 $M \oplus M'$ 与 $N \oplus N'$ 是自由且有限生成的，并且 C-模 $C \otimes_{A} M'$ 与 $C \otimes_{B} N'$ 同构。由此推出 D-模 P 是投射且有限生成的。

e) 证明由两个投射导出的典范同态 $A \otimes_{D} P \to M$ 与 $B \otimes_{D} P \to N$ 是双射（如上那样化归为 a) 的条件成立的情形）。

f) 反之，设 $P'$ 是一个有限生成投射 D-模；令 $M' = A \otimes_{D} P'$ 与 $N' = B \otimes_{D} P'$，并用 $u' : C \otimes_{A} M' \to C \otimes_{B} N'$ 表示典范同构。证明从 $P'$ 到 $M' \times N'$ 的典范同态诱导一个从 $P'$ 到与 $(M', N', u')$ 相伴的 D-模上的 D-线性同构。

$g)$ 用 $\varphi_0:\mathrm{K}_0(\mathrm{D})\to \mathrm{K}_0(\mathrm{A})\times \mathrm{K}_0(\mathrm{B})$ 与 $\psi_0:\mathrm{K}_0(\mathrm{A})\times \mathrm{K}_0(\mathrm{B})\to \mathrm{K}_0(\mathrm{C})$ 表示满足

$$
\varphi_ {0} ([ \mathrm{P} ]) = ([ \mathrm{A} \otimes_ {\mathrm{D}} \mathrm{P} ], [ \mathrm{B} \otimes_ {\mathrm{D}} \mathrm{P} ]) \quad \text { and } \quad \psi_ {0} ([ \mathrm{M} ], [ \mathrm{N} ]) = [ \mathrm{C} \otimes_ {\mathrm{A}} \mathrm{M} ] - [ \mathrm{C} \otimes_ {\mathrm{B}} \mathrm{N} ].
$$

证明序列

$$
\mathrm{K} _ {0} (\mathrm{D}) \xrightarrow {\varphi_ {0}} \mathrm{K} _ {0} (\mathrm{A}) \times \mathrm{K} _ {0} (\mathrm{B}) \xrightarrow {\psi_ {0}} \mathrm{K} _ {0} (\mathrm{C})
$$

是正合的。证明若此外还存在一个环同态 $s: C \to A$ 使得 $f \circ s = Id_{C}$，则 $\varphi_{0}$ 是单射且 $\psi_{0}$ 是满射。

## 解答

记 $M_C=C\otimes_A M$、$N_C=C\otimes_B N$，类似地记其他基变换。拼接模的构造与有限直和相容，而且任何与过渡同构相容的一对模同态都会诱导拼接模之间的同态。

**(a)** 原题的基公式试图用 $A$ 中的系数作用于 $B$ 模 $N$，一般没有定义。正确的基可在 $A$ 一侧变换。令 $\widetilde u:M\to A^{(J)}$ 是给定的可逆提升，记目标基为 $(v_j)$。取 $e'_j=\widetilde u^{-1}(v_j)$，则 $u(1\otimes e'_j)=1\otimes f_j$。在两侧分别使用 $(e'_j)$ 与 $(f_j)$，配对条件逐坐标恰为 $f(a_j)=g(b_j)$，故
$$
D^{(J)}\longrightarrow P,\qquad ((a_j,b_j))_j\longmapsto
\left(\sum_j a_j e'_j,\sum_j b_j f_j\right)
$$
是同构。因而 $(e'_j,f_j)$ 构成一组基。对左自由模，可直接把矩阵的可逆提升理解为相应的自由模同构，避免坐标矩阵采用行或列的区别。

**(b)** 利用 $XY=I_p$ 和 $YX=I_q$，将题给恒等式的前三因子相乘得到 $\left(\begin{smallmatrix}0&X\\-Y&0\end{smallmatrix}\right)$，再乘末项即得左边。前三因子都是可逆的块剪切矩阵，任意提升 $X,Y$ 的系数后仍保持可逆（逆矩阵将非对角块取反）。末项是带符号的基置换矩阵，天然可提升为可逆矩阵。所以右边的各因子及其积均可提升。

**(c)** 当 $M=A^q$、$N=B^p$ 自由时，另取一组 $A^p,B^q$，过渡同构取 $u^{-1}$。两组直和的过渡矩阵为 $\operatorname{diag}(X,Y)$，其中 $X,Y$ 互逆。由 (b) 可逆提升，由 (a) 其拼接模自由且有限生成。原 $P$ 是这个自由模的直和因子，故有限生成投射。

**(d)** 取有限投射补模 $Q_A,Q_B$，使 $M\oplus Q_A\simeq A^r$、$N\oplus Q_B\simeq B^s$。令
$$
M'=Q_A\oplus A^s,\qquad N'=Q_B\oplus B^r.
$$
则所需两侧直和均有限自由，而且
$$
(M')_C\simeq (Q_A)_C\oplus N_C\oplus(Q_B)_C
\simeq (Q_B)_C\oplus M_C\oplus(Q_A)_C\simeq (N')_C.
$$
选择这个补模过渡同构。于是原 $P$ 是自由侧拼接所得有限投射模的直和因子，故有限生成投射。

**(e)** 在 (a) 的情形，两个典范映射把拼接基送到两侧的基，故同构。对 (c) 或 (d) 的直接和，两个映射分别是对应映射的块直和。一个块直和映射若是同构，则各块都同构，所以可通过 (c)、(d) 的补模将断言化归到 (a)。

**(f)** 对 $P'=D^n$，两侧基变换后的过渡同构为恒等，条件正是构成 $D^n$ 的逐坐标配对条件。所以典范映射是同构。一般的 $P'$ 是有限自由模的直和因子。基变换、拼接以及典范映射都与直和相容，因此限制到相应因子也得到同构。结合 (e)，这也说明任意相容的两侧同构可拼接为 $D$ 上的同构。

**(g)** 由过渡同构，$\psi_0\varphi_0=0$。反之，取 $(x,y)\in\ker\psi_0$。给虚差中被减的有限投射模加补模后，可写成 $x=[M]-[A^n]$、$y=[N]-[B^n]$，并可在两侧同时扩大自由项使负项的秩同为 $n$。于是 $[M_C]=[N_C]$。由群完备化的等价关系，添加同一个有限投射 $C$ 模后两者同构。给这个补加模再加一个补模，可改为 $M_C\oplus C^k\simeq N_C\oplus C^k$。将 $M\oplus A^k$ 与 $N\oplus B^k$ 按这个同构拼接为 $P$，由 (e) 知 $\varphi_0([P]-[D^{n+k}])=(x,y)$，故正合。

若 $f$ 有截面 $s$，则 $\psi_0(s^*(z),0)=z$，所以满射。若 $\varphi_0([P]-[Q])=0$，在两侧分别添加充分大的有限自由模可使 $P_A,Q_A$ 同构且 $P_B,Q_B$ 同构。统一取一个足够大的秩，就可以在 $D$ 上给 $P,Q$ 都加同一个自由模来做到这一点。然后给两者都加上后一个模的投射补模，便将原虚差写成 $[P']-[D^n]$，其中 $P'_A\simeq A^n$ 且 $P'_B\simeq B^n$。由 (f)，$P'$ 由两侧自由模和某个可逆过渡矩阵拼接。由于 $s$ 是环截面，这个过渡矩阵可经 $s$ 提升为可逆矩阵，故由 (a)，$P'\simeq D^n$。因此 $\varphi_0$ 单射。

---
