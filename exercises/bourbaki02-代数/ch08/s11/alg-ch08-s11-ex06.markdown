## 题面

设 A 是一个环，G 是一个交换群，T: A → G 是一个迹型映射（VIII, 第 115 页，习题 3）。对每个有限生成投射右 A-模 P，用

$$
\mathrm{T} _ {\mathrm{P}}: \operatorname{End} _ {\mathrm{A}} (\mathrm{P} \oplus \mathrm{A} _ {d}) \longrightarrow \mathrm{G}
$$

表示扩张 T 的唯一迹型映射（同前所引），并用 $\pi_{P}$ 表示 $\operatorname{End}_{\mathrm{A}}(\mathrm{P} \oplus \mathrm{A}_{d})$ 中以 P 为像、以 $A_{d}$ 为核的投影子。构造一个群同态 $\widetilde{\mathrm{T}} : \mathrm{K}_{0}(\mathrm{A}) \to \mathrm{G}$，使得对每个有限生成投射右 A-模 P，有 $\widetilde{\mathrm{T}}([\mathrm{P}]) = \mathrm{T}_{\mathrm{P}}(\pi_{\mathrm{P}})$。

## 解答

对 $X\in M_n(A)$，定义 $\tau_n(X)=\sum_i T(X_{ii})$。若 $a,b$ 分别是尺寸 $m\times n,n\times m$ 的矩阵，则逐项求和并用 $T(xy)=T(yx)$ 可得
$$
\tau_m(ab)=\sum_{i,j}T(a_{ij}b_{ji})
=\sum_{i,j}T(b_{ji}a_{ij})=\tau_n(ba).
$$
由第 5 题，若幂等矩阵 $p,q$ 的像是同构投射模，则可写 $p=ab,q=ba$，所以 $\tau_m(p)=\tau_n(q)$。于是给 $P$ 取一个有限自由模上的幂等矩阵表示 $p$，令 $\tau(P)=\tau_n(p)$，所得值与表示无关。块对角矩阵说明它对直和可加，故诱导从右投射模 Grothendieck 群到 $G$ 的同态，并经第 5 题的左右识别视为 $\widetilde T:K_0(A)\to G$。

为核对指定取值，把 $P\oplus A_d$ 看作 $A_d^{n+1}$ 中由 $\operatorname{diag}(p,1)$ 剪出的直和因子。$\tau_{n+1}$ 限制到它的自同态角环是一个迹型映射，在末项的 $\operatorname{End}_A(A_d)$ 上等于 $T$。由题述唯一性，这个限制就是 $T_P$。而 $\pi_P$ 对应于 $\operatorname{diag}(p,0)$，故 $T_P(\pi_P)=\tau_n(p)=\widetilde T([P])$。

---
