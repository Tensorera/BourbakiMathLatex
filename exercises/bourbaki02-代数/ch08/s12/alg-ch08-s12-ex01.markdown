## 题面

设 A 与 B 是 K-代数，M 是一个 A-模；把 $M \otimes B$ 视为代数 $C = A \otimes B$ 上的模。把 M 等同为 $M \otimes B$ 的一个 A-子模。

a) 证明包含关系 $M \cap \mathfrak{R}_{\mathrm{C}}(\mathrm{M} \otimes \mathrm{B}) \subset \mathfrak{R}_{\mathrm{A}}(\mathrm{M})$（考虑一个从 M 到某个单 A-模的 A-线性同态）。

b) 证明在下列每种情形中等号成立：

(i) A 在 $\mathbf{K}$ 上是有限维的。

(ii) A-模 M 是有限生成的，且 A 是一个由在 K 上有限维的子代数组成的右向定向族的并。

(iii) $M = A_{s}$，且 A 的根是幂零的。

（在情形 (i) 中，可证明每个从 $\mathrm{M} \otimes \mathrm{B}$ 到单 C-模 S 的同态都在 $\Re_{\mathrm{A}}(\mathrm{M})$ 上为零，办法是注意到 $\Re_{\mathrm{C}}(\mathrm{S})$ 为零。）

## 解答

记 $\operatorname{rad}_R N$ 为所有从 $R$-模 $N$ 到单 $R$-模的同态的核之交。

**(a)** 若 $m\notin\operatorname{rad}_A M$，取满射 $f:M\to T$ 到单 $A$-模，使 $t=f(m)\ne0$。$T\otimes_K B$ 是由 $t\otimes1$ 生成的非零循环 $C$-模，所以有极大子模，且任何真子模都不含此生成元。取一个单商，再与 $f\otimes1_B$ 复合，就得到一个在 $m\otimes1$ 上非零的同态。因此 $M\cap\operatorname{rad}_C(M\otimes_K B)\subset\operatorname{rad}_A M$。

**(b)(i)** 令 $J=\operatorname{rad} A$。有限维代数的 $J$ 幂零且 $A/J$ 半单，所以任意 $A$-模 $M$ 有 $\operatorname{rad}_A M=JM$。$J\otimes_K B$ 是 $C$ 的幂零双边理想，故消去每个单 $C$-模。于是 $(JM)\otimes_K B=(J\otimes_K B)(M\otimes_K B)$ 包含于 $\operatorname{rad}_C(M\otimes_K B)$，与 (a) 合并得等号。

**(b)(ii) 的正面特例。** 设 $f:M\otimes_K B\to S$ 到单 $C$-模，且 $m\in\operatorname{rad}_A M$。$f(m\otimes1)\in\operatorname{rad}_A S$，因为任意 $A$-线性映射保持模的根基。$B$ 的作用也保持 $\operatorname{rad}_A S$，故它是 $C$-子模，从而只能为 $0$ 或 $S$。所需的关键是排除后者时出现 $f(m\otimes1)\ne0$。

若额外假设 $B$ 也为有限维子代数的定向并，可如下排除。写 $s=f(m\otimes1)\ne0$，则 $S=Cs$。取 $M$ 的有限生成元 $m_i$，用 $C$ 的元素将各 $f(m_i\otimes1)$ 写成 $s$ 的像；这些元素中出现的有限个 $B$ 系数落在一个有限维子代数 $B_0$ 中。于是 $T=(A\otimes_K B_0)s$ 包含 $f(M\otimes1)$，且 $T$ 为有限生成的 $A$-模。因而 $s\in\operatorname{rad}_A T$。该根基是 $A\otimes_K B_0$-子模，含生成元 $s$ 就等于 $T$，与有限生成非零模有极大子模矛盾。原题只假设 $A$ 为定向并，以上有限生成性论证还不能处理任意 $B$。

若 $B$ 是交换代数，题中对 $A$ 的假设足以得到等号。先证对任意扩域 $L/K$，$m\otimes1$ 仍在 $(A\otimes_K L)$-模 $M\otimes_K L$ 的根基中。可化到 $M$ 为循环模：若 $M$ 由 $n$ 个元素生成，取矩阵环 $A'=M_n(A)$ 上的列模 $M^n$，它由生成元组成的一列生成。矩阵环的模等价把单模和根基相应地传送，且 $A'$ 仍为有限维子代数的定向并。于是设 $M=A/I$，其中 $I$ 是左理想，且 $m=a+I$。根基判别是对每个 $r\in A$，$1-ra$ 的类生成 $A/I$：一个不生成的类落在极大子模中，反之若某个单商中 $m$ 非零，便可选 $r$ 使 $rm$ 等于生成元的像。

固定含 $a$ 的有限维子代数 $A_0$，以其一组基为 $r$ 的坐标，暂让这些坐标为参数。对每个含 $A_0$ 的有限维阶段 $A_i$，令 $I_i=I\cap A_i$。$1-ra$ 不在此阶段生成 $A_i/I_i$ 的条件是闭的行列式条件。具体地，给 $A_i^\vee$ 赋予左作用 $(c\ell)(x)=\ell(xc)$，令 $W_i$ 为其中被 $I_i$ 消去的子空间。非生成等价于左乘 $1-ra$ 在 $W_i$ 上有非零核。事实上，若 $I_i+A_i(1-ra)$ 是 $A_i$ 的真左理想，可取一个消去该理想的非零线性形式，反过来也成立。取列满秩的最大阶子式即得闭条件，扩域后描述不变。

随 $i$ 增大，生成条件只能保持，故这些坏参数集合在代数闭包上递减。有限维仿射空间的 Noether 性使这一定向族稳定。任一代数闭包上的参数都在某个有限扩域 $L_0$ 中，按上一段已证的有限 $B_0=L_0$ 情形，$m\otimes1$ 仍在根基中。因此对应的 $1-ra$ 生成全模，而证明生成只使用有限多个 $A$ 元素，在某个 $A_i$ 中即成立。稳定的坏集合因此为空。对应最大阶子式生成单位理想的性质也沿域扩张下降，所以对任意扩域 $L$、任意 $r\in A_0\otimes_K L$，坏条件在该阶段也不成立。$A_0$ 可任选，推出 $m\otimes1$ 在任意扩域后的根基中。

最后，若 $B$ 交换，则在任一单 $C$-模 $S$ 上，$B$ 的作用嵌入 $\operatorname{End}_C(S)$ 中的一个交换整域（先除以作用的核）。其非零元素在这个除环中可逆，故作用延拓到其分式域 $L$，并仍与 $A$ 交换。$S$ 对 $A\otimes_K L$ 也是单的，因为其任何子模必为 $C$-子模。$M\to S$ 延拓为 $M\otimes_K L\to S$，扩域根基性质说明它消去 $m\otimes1$。这证明交换 $B$ 情形。

**(b)(ii) 对任意 $B$ 的断言不成立。** 以下取 $K=\mathbf Q$，且 $A$ 甚至是有限维全矩阵代数的递增并，$M$ 为循环模。

令 $W=\mathbf Q\langle x,y\rangle/(xy-yx-1)$ 为第一 Weyl 代数，以总次数过滤，记 $F_dW$ 为次数至多 $d$ 的子空间。关系式可将词改写成 $y^i x^j$ 的线性组合。这些标准单项式线性无关：以 $y$ 为乘以 $z$、$x$ 为关于 $z$ 的微分作用在 $\mathbf Q[z]$ 上，则 $y^i x^j$ 把 $z^N$ 送到 $(N)_j z^{N+i-j}$。在任何有限关系中按 $i-j$ 分组，同一组的各个降阶乘多项式 $(N)_j$ 次数不同；让 $N$ 取任意大的整数即可见所有系数为零。因此 $\operatorname{gr}W=\mathbf Q[X,Y]$，$W$ 是整环，且 $\dim F_dW=(d+1)(d+2)/2$。

取 $W$ 的 Ore 分式除环 $D$。这里 Ore 条件也可直接验证：对非零 $u,v\in F_dW$，子空间 $uF_kW,vF_kW$ 都在 $F_{k+d}W$ 中，且由于 $W$ 为整环，二者的维数都为 $\dim F_kW$。当 $k$ 足够大，$2\dim F_kW>\dim F_{k+d}W$，所以它们有非零交，得到非零公共右倍数。对 $F_kWu,F_kWv$ 同样得到公共左倍数。令 $B=D^{\mathrm{op}}$。

对 $n\ge0$ 令 $d_n=3^{n+1}$、$A_n=M_{d_n}(\mathbf Q)$、$S_n=D^{d_n}$（列向量）。依照
$$
A_n\longrightarrow A_{n+1},\quad R\longmapsto\operatorname{diag}(R,R,R),
\qquad
S_n\longrightarrow S_{n+1},\quad v\longmapsto(v,xv,yv)
$$
取递增极限 $A,S$，其中 $xv,yv$ 指逐坐标的左乘。矩阵左作用与这些嵌入相容，因为矩阵的各系数为有理数；逐坐标的右 $D$ 作用也相容。因而 $S$ 是左 $(A\otimes_{\mathbf Q}B)$-模。每个 $S_n$ 是单 $(A_n\otimes_{\mathbf Q}B)$-模：从任一个非零坐标出发，矩阵单位及右乘其逆可得到任一个标准基向量，再用矩阵单位、右乘和加法得到所有向量。故 $S$ 是单 $(A\otimes_{\mathbf Q}B)$-模：包含一个非零向量的子模在每个包含该向量的有限阶段已包含整个阶段。

取 $t=(1,x,y)^{\mathsf T}\in S_0$，令 $M=At$，$m=E_{11}t=(1,0,0)^{\mathsf T}$；各阶段的嵌入为单射，故 $m\ne0$。要证明 $m\in\operatorname{rad}_A M$，只需证明对每个 $r\in A$，$t-rm$ 仍生成 $M$：否则它落在某个极大子模中；反过来，如果 $m$ 在某个单商中非零，可用某个 $r$ 把它送至 $t$ 的像，于是 $t-rm$ 落在该极大子模中。

固定 $r\in A_n$。在 $S_n$ 中，$t$ 的坐标张成 $F_{n+1}W$，$m$ 的坐标张成 $F_nW$，因为每次过渡都是把各旧坐标分别左乘 $1,x,y$。令 $U$ 为 $t-rm$ 在此阶段的坐标张成的子空间。由于 $rm$ 的坐标在 $F_nW$ 中，$U$ 到 $F_{n+1}W/F_nW$ 的投影满射。记 $F_kW\cdot U$ 为相应乘积的线性张成。由 $\operatorname{gr}W=\mathbf Q[X,Y]$，对 $d\ge n+1$ 有
$$
F_dW=F_{d-1}W+F_{d-n-1}W\cdot U,
$$
因为每个 $d$ 次单项式可分解为一个 $d-n-1$ 次单项式与一个 $n+1$ 次单项式之积。由此 $W/WU$ 由 $F_nW$ 的像张成，是有限维左 $W$-模。$x,y$ 在它上面的作用之交换子是恒等映射；交换子的迹为零，故在特征零下此模只能为零。于是 $WU=W$，且由 $F_nW$ 有限维，可取 $k_0$ 使 $F_nW\subset F_{k_0}W\cdot U$。对每个 $k\ge k_0$，上述递推给出
$$
F_kW\cdot U=F_{n+k+1}W.
$$
确实，在 $F_nW$ 已含于左方的基础上，逐级使用递推至 $d=n+k+1$，其中 $d-n-1\le k$，即得一向包含，另一向由次数界给出。

因此在 $S_{n+k}$ 中，$t-rm$ 的坐标张成 $F_kW\cdot U$，与 $t$ 的坐标张成的 $F_{n+k+1}W$ 相同。为 $t$ 的每个坐标选出以 $t-rm$ 的各坐标表示它的有理数系数，逐行组成矩阵，即得某个 $R\in A_{n+k}$ 满足 $R(t-rm)=t$。所以 $t-rm$ 生成 $M$，且 $r$ 任意，故 $m\in\operatorname{rad}_A M$。

另一方面，自然映射
$$
M\otimes_{\mathbf Q}B\longrightarrow S,\qquad v\otimes b\longmapsto b\cdot v
$$
是 $(A\otimes_{\mathbf Q}B)$-线性的，且将 $m\otimes1$ 送到非零的 $m$。由于 $S$ 为单模，$m\otimes1\notin\operatorname{rad}_{A\otimes_{\mathbf Q}B}(M\otimes_{\mathbf Q}B)$。这就是 (ii) 的反例。

**(b)(iii)** 此时 $\operatorname{rad}_A(A)=J$，而 $M\otimes_K B=C$ 是左正则模。题设使 $J\otimes_K B$ 幂零，故 $J\otimes1\subset\operatorname{rad} C$，用 (a) 即得等号。

---
