## 题面

**第 18 题**

第 4 节的约定除非另有说明均有效。

令$\mathfrak{g}$为定义在$\mathbf{K}$上的 7 维向量空间，基为$(e_i)_{1\leqslant i\leqslant 7}$。在$\mathfrak{g}$上按下列公式定义交错括号：

$$
\left[ e _ {i}, e _ {j} \right] = \alpha_ {i j} e _ {i + j} \quad (1 \leqslant i <   j \leqslant 7, i + j \leqslant 7)\tag{1}
$$

且其他括号$[e_i, e_j]$在$i < j$时均为零。

**(a)** 要使 Jacobi 恒等式成立，充要条件是：

**(2)**

$$
- \alpha_ {2 3} \alpha_ {1 5} + \alpha_ {1 3} \alpha_ {2 4} = 0\tag{2}
$$

$$
\alpha_ {1 2} \alpha_ {3 4} - \alpha_ {2 4} \alpha_ {1 6} + \alpha_ {1 4} \alpha_ {2 5} = 0.\tag{3}
$$

**(b)** 以下设所有$\alpha_{ij}$均$\neq 0$。证明理想$\mathcal{C}^2\mathfrak{g}$、$\mathcal{C}^3\mathfrak{g}$、$\mathcal{C}^4\mathfrak{g}$、$\mathcal{C}^5\mathfrak{g}$、$\mathcal{C}^6\mathfrak{g}$分别具有以下基：$(e_3, e_4, e_5, e_6, e_7)$、$(e_4, e_5, e_6, e_7)$、$(e_5, e_6, e_7)$、$(e_6, e_7)$、$(e_7)$。证明$\mathfrak{h}$的中心化子$\mathcal{C}^5\mathfrak{g}$具有基$(e_2, e_3, e_4, e_5, e_6, e_7)$。

**(c)** 令$(e_i')_{1 \leqslant i \leqslant 7}$为$\mathfrak{g}$的另一组基，满足$\mathcal{C}^6\mathfrak{g}$具有基$(e_7')$，$\mathcal{C}^5\mathfrak{g}$具有基$(e_6', e_7')$，…$\mathfrak{h}$具有基$(e_2', e_3', e_4', e_5', e_6', e_7')$。证明

$$
\left[ e _ {i} ^ {\prime}, e _ {j} ^ {\prime} \right] = \alpha_ {i j} ^ {\prime} e _ {i + j} ^ {\prime} + \beta e _ {i + j + 1} ^ {\prime} + \gamma e _ {i + j + 2} ^ {\prime} + \dots + \lambda e _ {7} ^ {\prime},
$$

其中

$$
\alpha_ {1 4} ^ {\prime} \alpha_ {2 5} ^ {\prime} \alpha_ {1 6} ^ {\prime - 1} \alpha_ {2 4} ^ {\prime - 1} = \alpha_ {1 4} \alpha_ {2 5} \alpha_ {1 6} ^ {- 1} \alpha_ {2 4} ^ {- 1}.
$$

**(d)** 由此推出：若 K 是无限域，则存在无穷多个互不同构的 7 维 K 上幂零李代数；并且存在不能通过将基域从 R 扩张到 C 而由实幂零李代数得到的复幂零李代数。

## 解答

**(a)** Jacobi 表达式交错三线性，因而仅须对严格递增的三个指标检验。指标和大于 $7$ 时每项均零，其余只可能为 $(1,2,3)$ 与 $(1,2,4)$。用 $[[x,y],z]+[[y,z],x]+[[z,x],y]$ 计算，它们在 $e_6,e_7$ 上的系数分别正是（2）、（3）的左端。

**(b)** 记 $F_i=\langle e_i,\dots,e_7\rangle$，并置 $F_8=0$。括号规则给 $[F_i,F_j]\subseteq F_{i+j}$。任意 $k=3,\dots,7$，从 $[e_1,e_{k-1}]=\alpha_{1,k-1}e_k$ 且系数非零，得到 $\mathcal C^2\mathfrak g=F_3$ 及 $[\mathfrak g,F_i]=F_{i+1}$ 对 $i\ge3$ 成立。于是下中心列各项如题。对 $F_6=\langle e_6,e_7\rangle$ 取中心化子，只有 $e_1$ 的分量可能与 $e_6$ 产生非零括号，且 $[e_1,e_6]\ne0$，所以它就是 $F_2$。

**(c)** 这些内在子空间给出一条完整旗，故 $e_i'=d_i e_i\pmod{F_{i+1}}$，其中 $d_i\ne0$。由 $[F_i,F_j]\subseteq F_{i+j}$ 得
$$
[e_i',e_j']\equiv \frac{d_i d_j}{d_{i+j}}\alpha_{ij}e'_{i+j}\pmod{F_{i+j+1}}.
$$
因此 $\alpha'_{ij}$ 具有此变换律，指定的四个系数之比中的 $d_i$ 恰好抵消。

**(d)** 选各 $\alpha_{1j}=1$，取 $\alpha_{23}=\alpha_{24}=1,\ \alpha_{25}=t,\ \alpha_{34}=1-t$，其中 $t\notin\{0,1\}$。方程（2）、（3）成立，且（c）的同构不变量正是 $t$。无限域由此给出无穷多个同构类。在 $\mathbb C$ 上取非实 $t$，其共轭李代数的不变量是 $\bar t$，故两者不同构。实代数的复化同构于自己的共轭，所以本例并非来自实代数的复化。

---
