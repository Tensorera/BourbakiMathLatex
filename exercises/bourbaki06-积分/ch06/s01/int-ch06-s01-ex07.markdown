## 题面

**a)** 设 $\mathbf{F} = \overline{\mathcal{K}(\mathbf{N})}$ 是趋于 0 的实数序列组成的 Banach 空间，$\mathbf{F}' = \mathbf{L}^1 (\mathbf{N})$ 是其对偶（TVS，IV，§1，习题 1）。设 $\mathbf{f} = (f_n)$ 是 $\mathrm{I} = [0,1]$ 到 $\mathbf{F}$ 中的映射，满足 $f_{n}(t) = n\varphi_{\mathrm{I}_{n}}(t)$，其中 $\mathrm{I}_n = [0,1 / n]$。试证 $\mathbf{f}$ 关于 Lebesgue 测度 $\mu$（在 $\mathrm{I}$ 上）是标量可积的，但 $\int \mathbf{f}d\mu$ 是 $\mathbf{F}''$ 中不属于 $\mathbf{F}$ 的元素。

**b)** 设 $\mathbf{g}$ 是 $J = [-1, +1]$ 到 $F$ 中的映射，由条件 $\mathbf{g}(t) = \mathbf{f}(t)$（对 $t \geqslant 0$）与 $\mathbf{g}(t) = -\mathbf{f}(-t)$（对 $t \leqslant 0$）定义。则 $\mathbf{g}$ 关于 $J$ 上的 Lebesgue 测度是标量可积的，且 $\int \mathbf{g} d\mu \in F$，但存在函数 $h \in \mathcal{L}^{\infty}$ 使 $\int h\mathbf{g} d\mu \notin F$。

**c)** 由 $a$ 推出拓扑向量空间 $F$ 不与任何赋范空间的对偶同构这一事实的一个新证明（TVS，IV，§2，习题 22 c））。

## 解答

**a)** 原定义在 $t=0$ 给出 $(n)_n$，故在这个零测点取 $f(0)=0$。对 $t>0$，$f(t)$ 只有有限个非零坐标。任意 $a\in\ell^1$ 满足 $\int\sum_n|a_n f_n(t)|dt=\sum_n|a_n|$，故标量积分为 $\sum_n a_n$。它在 $\ell^\infty=c_0''$ 中由常数序列 $1$ 表示，该序列不在 $c_0$。

**b)** 奇延拓的标量积分为零；取 $h=\mathbf 1_{(0,1]}$，乘积的积分正是 (a) 的常数序列。

**c)** 假设 $c_0$ 同构于某赋范空间的对偶。完备化该空间后记为 $E$，并将 $E$ 通过对偶配对连续嵌入 $\ell^1$。对任意 $a\in\ell^\infty$，函数 $(a_n f_n)$ 仍标量可积。对偶 Banach 空间上的 Gelfand–Dunford 定理给出其弱星积分 $Pa\in c_0=E'$，且 $\langle Pa,z\rangle=\sum_n a_nz_n$ 对 $z\in E$ 成立。因此 $P:\ell^\infty\to c_0$ 有界线性，且在 $c_0$ 上为恒等。

这样的 $P$ 不存在。对各 $n$，有限可加标量测度 $\gamma_n(A)=(P\mathbf1_A)_n-\mathbf1_A(n)$ 具有有界变差且在有限集上为零。取不可数族两两交集有限的无穷子集，例如各无限二进制分支的有限初段编码集。对每个固定 $n$，该族中只有可数个 $A$ 满足 $\gamma_n(A)\ne0$：任意有限多个可删去它们的有限交集再用变差界控制绝对值和。取一个同时避开所有这些例外的 $A$，则 $P\mathbf1_A=\mathbf1_A$，与 $\mathbf1_A\notin c_0$ 矛盾。

---
