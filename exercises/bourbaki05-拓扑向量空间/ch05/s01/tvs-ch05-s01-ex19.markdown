## 题面

设 E 是无穷维复赋范空间。假设存在一个双射映射 $\omega$（从 E 的闭向量子空间所成之集 $\mathfrak{M}$ 到其自身），它具有习题 18 中所列的性质。

**a)** 证明：存在一个半线性映射 $u$（从 E 到其对偶 $\mathbf{E}'$ 上，关于 $\xi \mapsto \overline{\xi}$（$\mathbf{C}$ 的自同构）），它在相差一个标量因子的意义下确定，且使得 $u(\mathbf{M}) = (\omega(\mathbf{M}))^\circ$（对每个 $\mathbf{M} \in \mathfrak{M}$）。（按习题 18 的方式进行；利用 IV, p. 65, 习题 16，证明 $u$ 是关于 $\xi \mapsto \overline{\xi}$ 的恒等自同构的半线性映射；最后证明第一种情形不会出现，因为 $\langle x, u(x) \rangle \neq 0$（对 $x \neq 0$）。）

**b)** 若置 $\langle y|x\rangle = \langle x,u(y)\rangle$，证明 $\langle x|y\rangle = \overline{\langle y|x\rangle}$，且 $\langle x|x\rangle$ 在所有 $x\neq 0$ 组成的集上符号相同（方法同习题 18）。

**c)** 最后证明：由范数 $\langle x|x\rangle^{1 / 2}$ 定义的拓扑细于 E 上的初始拓扑 $\mathcal{T}_0$，且当 E 关于 $\mathcal{T}_0$ 完备时这两个拓扑恒同；在后一情形，$\omega (\mathbf{M})$ 是 M 在希尔伯特空间 E 中的正交补。

## 解答

**a)** 如习题 18 的射影论证，先得到相对于某个域自同构 $\sigma$ 的半线性双射 $u:E\to E'$。令 $B(x,y)=u(y)(x)$，则它第一变量线性，第二变量 $\sigma$-线性。零化子关系给零条件的对称与 $B(x,x)\ne0$（$x\ne0$）。在 $B(y-\lambda x,x)=0$ 中取 $\lambda=B(y,x)/B(x,x)$，得
$$
B(x,y)=c_x\sigma(B(y,x)),\qquad c_x=B(x,x)/\sigma(B(x,x)).
$$
对两个独立的 $x,x'$，线性型 $u(x),u(x')$ 独立，故 $B(y,x),B(y,x')$ 可任意指定。由上式对 $x+x'$ 的比较得到 $c_x=c_{x'}=c_{x+x'}$；依次比较独立向量知 $c_x$ 是常数 $c$。

证明 $\sigma$ 连续。在无穷维 $E$ 中逐步选 $\|e_n\|_0=1$ 及 $f_n\in E'$ 使 $f_j(e_n)=\delta_{jn}$：新向量取在先前线性型核的交中，新线性型在已选有限维空间上规定后用 Hahn–Banach 延拓。若 $\sigma$ 不连续，它的模在任意零邻域无界（加法映射有局部有界即连续）。可取 $b_n$ 满足 $|b_n|\|f_n\|\le2^{-n}$ 且 $|c\,\sigma(b_n)|\ge n\|u(e_n)\|$。令 $f=\sum b_nf_n\in E'$，并取 $y$ 使 $u(y)=f$，则 $B(e_n,y)=b_n$，所以 $|B(y,e_n)|\ge n\|u(e_n)\|$，和 $|u(e_n)(y)|\le\|u(e_n)\|\|y\|_0$ 矛盾。连续的 $\mathbf C$ 自同构固定实数，且把 $i$ 送到 $\pm i$，故是恒等或共轭。若为恒等，$B$ 是对称复双线性；取两个非零 $B$-正交向量，可用复平方根在线性组合上消去二次型，违反非零对角。故只能是共轭。

**b)** $\sigma$ 为共轭时 $|c|=1$，将 $u$ 乘以适当模一常数，使 $B(x,y)=\overline{B(y,x)}$。于是对角实值且非零；异号会在两个向量的实线性组合中给出非零零点，矛盾。再调整整体符号得正内积。

**c)** 习题 18 的闭图证明在此对 $u^{-1}$ 作为实线性映射仍适用，限式中的对称性改为共轭即可。故由原连续对偶的 Hahn–Banach 范数表示与 Cauchy–Schwarz，得 $\|x\|_0\le C\|x\|_B$。在原范数完备时，$u$ 的弱连续性与一致有界原理也仍成立，故有反向界。由零化子对应得 $\omega(M)=M^\perp$。

---
