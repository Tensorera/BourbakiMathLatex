## 题面

设 G 是一个有限群。我们用 N 表示元素 $\sum_{g\in G}e_g$ （属于 $\mathbf{Z}^{(G)}$ ）。对每个 $\mathbf{Z}^{(G)}$ -模 M，乘法

由 N 通过取商定义出一个同态 $\mathrm{N}_{0}:\mathrm{H}_{0}(\mathrm{G},\mathrm{M})\to\mathrm{H}^{0}(\mathrm{G},\mathrm{M})$ 。我们设 $\hat{\mathrm{H}}^{0}(\mathrm{G},\mathrm{M})=\mathrm{Coker}(\mathrm{N}_{0}),\hat{\mathrm{H}}^{-1}(\mathrm{G},\mathrm{M})=\mathrm{Ker}(\mathrm{N}_{0}),\hat{\mathrm{H}}^{q}(\mathrm{G},\mathrm{M})=\mathrm{H}^{q}(\mathrm{G},\mathrm{M})\text{ 当 } q\geqslant1,\text{ 且}$

$$
\hat {\mathrm{H}} ^ {- q} (\mathrm{G}, \mathrm{M}) = \mathrm{H} _ {q - 1} (\mathrm{G}, \mathrm{M}) \quad \text { for } \quad q \geqslant 2.
$$

a) 设 $\mathcal{E}:0\to\mathbf{M}^{\prime}\to\mathbf{M}\to\mathbf{M}^{\prime\prime}\to0$ 为一个 $\mathbf{Z}^{(G)}$ -模的正合序列；定义一个正合序列

$$
\dots \rightarrow \hat {\mathrm{H}} ^ {q - 1} (\mathrm{G}, \mathrm{M} ^ {\prime \prime}) \xrightarrow {\partial^ {q - 1} (\mathrm{G} , \mathcal {E})} \hat {\mathrm{H}} ^ {q} (\mathrm{G}, \mathrm{M} ^ {\prime}) \rightarrow \hat {\mathrm{H}} ^ {q} (\mathrm{G}, \mathrm{M}) \rightarrow \hat {\mathrm{H}} ^ {q} (\mathrm{G}, \mathrm{M} ^ {\prime \prime}) \xrightarrow {\partial^ {q} (\mathrm{G} , \mathcal {E})} \hat {\mathrm{H}} ^ {q + 1} (\mathrm{G}, \mathrm{M} ^ {\prime}) \rightarrow \dots
$$

b) 若M相对于Z是投射的，证明有 $\hat{\mathrm{H}}^{q}(\mathrm{G},\mathrm{M}) = 0$ 对所有 $q\in \mathbf{Z}$ 成立（参见练习12）。c）设H是G的一个子群， $i:\mathrm{H}\to \mathrm{G}$ 为典范嵌入。对于每一个 $\mathbf{Z}^{(\mathrm{G})}$ -模 M 以及每个有理整数 $q$ ，定义同态 $\hat{i}_{\mathrm{M}}^{\mathrm{q}}:\hat{\mathrm{H}}^{\mathrm{q}}(\mathrm{G},\mathrm{M})\rightarrow \hat{\mathrm{H}}^{\mathrm{q}}(\mathrm{H},\mathrm{M})$ 和 $\hat{t}_{\mathrm{M}}^{\mathrm{q}}:\hat{\mathrm{H}}^{\mathrm{q}}(\mathrm{H},\mathrm{M})\rightarrow \hat{\mathrm{H}}^{\mathrm{q}}(\mathrm{G},\mathrm{M})$ （若关于 M 无歧义，就简记为 $\hat{i}^q$ 和 $\hat{t}^q$ ）如下：对于 $q\geqslant 1$ ，我们设 $\hat{i}^q = i^q$ 和 $\hat{t}^q = t^q$ （练习10和14）；对于 $q\leqslant -2$ ，我们设 $\hat{i}^q = \theta_{-q - 1}$ 和 $\hat{t}^q = i_{-q - 1}$ ；最后，定义 $\hat{i}^0$ 和 $\hat{t}^0$ （相应地， $\hat{i}^{-1}$ 和 $\hat{t}^{-1}$ ）为通过取商（相应地，取子集）从 $i^0$ 和 $t^0$ （相应地， $t_0$ 和 $i_0$ ）得到的同态。证明有 $\hat{i}^q\circ \hat{t}^q = n$ 倍恒等映射（对所有 $q\in \mathbf{Z}$ ），其中 $n$ 是H在G中的指数。由此推出，群 $\hat{\mathbf{H}}^{q}(\mathbf{G},\mathbf{M})$ 被 G 的阶零化（参见第189页练习6）。

$d)$ 使用 $b$ 中的记号，证明有 $\hat{i}_{M'}^{q+1} \circ \partial^q(G, \mathcal{E}) = \partial^q(H, \mathcal{E}) \circ \hat{i}_{M''}^q$ 和

$$
\hat {t} _ {\mathbf {M} ^ {\prime}} ^ {q + 1} \circ \partial^ {q} (\mathrm{H}, \mathcal {E}) = \partial^ {q} (\mathrm{G}, \mathcal {E}) \circ \hat {t} _ {\mathbf {M} ^ {\prime \prime}} ^ {q}
$$

对所有 $q \in \mathbf{Z}$ .

e) 设 $p$ 是一个素数，H 为 G 的一个 $p$ -Sylow子群（I，第74页）。证明同态 $\hat{i}^q: \hat{\mathrm{H}}^q(\mathrm{G}, \mathrm{M}) \to \hat{\mathrm{H}}^q(\mathrm{H}, \mathrm{M})$ 的核是 $l$ -准素分支（$\mathbf{Z}$ -模 $\hat{\mathrm{H}}^q(\mathrm{G}, \mathrm{M})$ 的， $l \neq p$ ）之和。特别地，如果对每个素数 $p$ 选择 G 的一个 $p$ -Sylow子群 $\mathrm{H}_p$ ，则映射 $\hat{\mathrm{H}}^q(\mathrm{G}, \mathrm{M}) \to \prod \hat{\mathrm{H}}^q(\mathrm{H}_p, \mathrm{M})$ （由诸同态 $\hat{i}^q$ 导出）是单射。

## 解答

写 $A=\mathbb Z[G]$，$N_G=\sum_{g\in G}g$，用 $M_G$ 记余不变元。

**(a)** 取平凡模的有限秩逐项自由左、右分解 $L,R$，两者零项均取 $A$，例如有限群的标准分解。将 $L$ 与右分解的左对偶粘接为双侧无界左自由复形 $T$，即 $T_i=L_i$（$i\ge0$）、$T_{-i-1}=\operatorname{Hom}_{A^{\rm op}}(R_i,A)$（$i\ge0$），桥接映射是 $A\xrightarrow{\varepsilon}\mathbb Z\xrightarrow{1\mapsto N_G}A$。取单位元系数将 $\operatorname{Hom}_{A^{\rm op}}(R_i,A)$ 识别为 $\operatorname{Hom}_{\mathbb Z}(R_i,\mathbb Z)$；右分解在 $\mathbb Z$ 上分裂正合，故桥两侧及桥处都正合。

对 $T$ 应用 $\operatorname{Hom}_A(-,M)$，其非负侧为通常上同调，负侧由有限自由对偶性是 $R_i\otimes_A M$，桥微分是 $M\xrightarrow{N_G}M$。其桥两侧同调分别是 $\ker(M_G\xrightarrow{N_G}M^G)$ 和 $\operatorname{coker}(M_G\xrightarrow{N_G}M^G)$，所以整个复形的同调正是所定义的 Tate 群。$\operatorname{Hom}_A(T_i,-)$ 逐项正合，由短正合列的通常同调连接映射得到所求长列。

**(b)** 由第 12 题可只考虑诱导模 $A\otimes_{\mathbb Z}U$，相对投射模为其直因子。普通正次数同调和上同调消失。而该诱导模的余不变元由所有坐标之和识别为 $U$，不变元由同值各坐标识别为 $U$；$N_G$ 诱导的映射在此识别下是恒等，桥两侧也为零。

**(c)** 设 $B=\mathbb Z[H]$。限制到 $B$ 后，$L,R$ 仍是投射分解。负侧的对偶可由投影 $\pi_H:A\to B$（保留 $H$ 的系数）识别为 $\operatorname{Hom}_{B^{\rm op}}(R_i,B)$：对 $R_i=A$，这是右 $B$-基的系数配对，故对每个有限自由 $R_i$ 也成立。投影把 $N_G$ 送到 $N_H$，所以限制后的桥正是限制分解增广与对偶增广的复合。于是同一 $T$ 限制后计算 $H$ 的 Tate 群。

在 $\operatorname{Hom}(T,M)$ 上使用第 14 题 (a) 的限制 $j$、求和 $t$，它们与微分交换。对正侧诱导的是 $i^q,t^q$。对负侧把 Hom 通过上述配对写成 $R_i\otimes_B M$，$j$ 就是转移 $r\otimes m\mapsto\sum_{a\in G/H}ra\otimes a^{-1}m$，$t$ 就是张量商映射。可在自由右基元上检查：对 $R_i=A$，$x\otimes m$ 对应 $b\mapsto\pi_H(bx)m$；两个公式分别使用恒等式 $\sum_a\pi_H(ba)a^{-1}=b$ 和 $\sum_a a\pi_H(a^{-1}b)=b$。这也给出桥两侧各映射，即不变元上的限制、求和及余不变元上的转移、商映射，故可下降到题定的核和余核。

逐项有 $tj=[G:H]\,1$。因此正确顺序是 $\hat t^q\hat i^q=[G:H]\,1$，与法文原文一致。中文写的反序一般不成立：取 $G=S_3,H=C_3,M=\mathbb F_3$ 平凡作用，$H^1(G,M)=0$，而 $H^1(H,M)=\mathbb F_3$，故反序为零，乘指数 $2$ 则不为零。取 $H=1$，其 Tate 群全零，得 $|G|$ 杀掉所有 Tate 群。

**(d)** $j,t$ 是上述复形中关于系数模的自然映射。对 $\mathcal E$ 得到两张短正合复形列的交换图。同调连接同态与这两个映射交换（提升一个同调类、取微分再回到子复形的构造），即两条公式，包括越过桥的次数。

**(e)** $H$ 的 Tate 群由 $|H|$ 杀掉，所以限制杀掉 $G$ 的各非 $p$ 主要分量。在 $p$-主要分量上，指数 $[G:H]$ 与 $p$ 互素；由复合等于乘指数可知限制单射。因此其核恰为所述直和。对所有 $p$ 合取这些限制，核为零。

---
