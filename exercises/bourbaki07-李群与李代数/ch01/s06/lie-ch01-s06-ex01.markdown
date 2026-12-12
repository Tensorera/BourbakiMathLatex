## 题面

**第 1 题** ¶

第 6 节的约定除非另有说明均有效。

设 g 为半单李代数，ρ 为 g 在 M 上的一个有限维表示。

**(a)** 若 $\rho$ 单且非零，则 $\mathrm{H}^p (\mathfrak{g},\mathbf{M}) = \{0\}$ 对一切 $p$ 成立。（使用第 3 节命题 1 和练习 12 (j)。）

**(b)** 对一切 $\rho$，有 $\mathbf{H}^1(\mathfrak{g}, \mathbf{M}) = \{0\}$。（若 $\rho$ 单且非零，应用 (a)。若 $\rho$ 为零，利用 $\mathfrak{g} = \mathcal{D}\mathfrak{g}$ 这一事实。一般情形，对 $\rho$ 的维数作归纳：若 N 是 M 的异于 $\{0\}$ 与 M 的子 g-模，利用正合列：

$$
\mathrm{H} ^ {1} (\mathfrak {g}, \mathrm{N}) \rightarrow \mathrm{H} ^ {1} (\mathfrak {g}, \mathrm{M}) \rightarrow \mathrm{H} ^ {1} (\mathfrak {g}, \mathrm{M} / \mathrm{N})
$$

（此正合列已在第 3 节练习 12 (f) 中建立。）由此重新得出第 2 号的注 2。

**(c)** 由 (b) 推出定理 2 的一个证明。（使用第 3 节练习 12 (g)。）再由 (b) 推出 g 的每个导子都是内导子。（使用第 3 节练习 12 (h)。）

**(d)** 对一切 $\rho$，有 $\mathrm{H}^2(\mathfrak{g}, \mathrm{M}) = \{0\}$。（仿照 (b) 的论证，只需考虑 $\rho = 0$ 的情形。设 $c \in \mathrm{H}^2(\mathfrak{g}, \mathrm{M})$。按第 3 节练习 12 (i)，考虑中心扩张 $\mathfrak{h}$，即 $\mathfrak{g}$ 被 $\mathrm{M}$ 的、由 $c$ 定义的扩张。$\mathfrak{h}$ 的伴随表示定义了 $\mathfrak{g}$ 在 $\mathfrak{h}$ 上的一个表示。由定理 2，$\mathrm{M}$ 在 $\mathfrak{h}$ 中有一个在 $\mathfrak{g}$ 下稳定的补，因而该扩张是平凡的。于是由第 3 节练习 12 (i) 得 $c = 0$。）

**(e)** 由 (b) 与 (d) 推出定理 5 的一个证明。（与正文中一样，可归结为根基交换的情形。）

## 解答

**(a)** 令 $\beta(x,y)=\operatorname{Tr}_M(\rho(x)\rho(y))$。本节命题 1 给出 $\beta$ 在半单理想 $\mathfrak a$（$\ker\rho$ 的直和余因子）上非退化：$\rho|_{\mathfrak a}$ 忠实，且特征零下半单代数的忠实表示的迹形式非退化。$\rho\ne0$ 保证 $\dim\mathfrak a>0$。取此理想应用 §3 第 12 题（j），得每阶上同调消失。

**(b)** 单非平凡模已由（a）处理。平凡作用下，一次上循环就是消去 $[\mathfrak g,\mathfrak g]=\mathfrak g$ 的线性映射，故为零。任取有真非零子模的 $M$，由 §3 第 12 题（f）的上同调长正合列和对子模及商模的维数归纳，得到 $H^1(\mathfrak g,M)=0$。一次上循环的一般公式 $f([x,y])=x_M f(y)-y_M f(x)$ 因而总可写成 $f(x)=x_Mm$，即第 2 号的注记。

**(c)** 给定子模 $N\subset M$，按 §3 第 12 题（g），取值于 $\operatorname{Hom}_K(M/N,N)$ 的一次上同调中截面障碍为零，所以每个子模都有稳定补子，得完全可约性。另一方面，对伴随模，§3 第 12 题（h）将 $H^1(\mathfrak g,\mathfrak g)$ 识别为导子模内导子之商，所以所有导子都是内导子。

**(d)** 与（b）同样用短正合列归纳，结合（a），只需处理平凡作用。任一类对应于中心扩张 $0\to M\to\mathfrak h\to\mathfrak g\to0$。由于 $M$ 中心，$\mathfrak h$ 的伴随表示下降为 $\mathfrak g$ 在 $\mathfrak h$ 上的表示。按（c）选 $M$ 的稳定线性补子 $S$。对 $u,v\in S$，由稳定性 $[u,v]\in S$，所以 $S$ 是补子代数。中心扩张因而分裂，其上同调类为零。

**(e)** 令 $\mathfrak r$ 为根基。先设它交换，则扩张 $\mathfrak g\to\mathfrak g/\mathfrak r$ 由（d）及 §3 第 12 题（i）分裂。两个截面之差是一次上循环，按（b）可写成 $x\mapsto[a,x]$（$a\in\mathfrak r$）。因为 $(\operatorname{ad}a)^2=0$，$\exp(\operatorname{ad}a)$ 即比较两截面的共轭。进一步可取 $a\in[\mathfrak g,\mathfrak r]$：借完全可约性将 $\mathfrak r$ 分为不变元和 $[\mathfrak g,\mathfrak r]$，前一分量不影响此上余边界。

一般对 $\dim\mathfrak r$ 归纳。令 $N=\mathcal D\mathfrak g\cap\mathfrak r$，它为幂零理想，且包含 $[\mathfrak g,\mathfrak r]$。若 $N=0$，则 $\mathfrak r$ 中心，已含在交换情形。否则取 $0\ne A\subseteq Z(N)$ 为 $\mathfrak g$-理想，例如 $Z(N)$ 本身。它是交换理想且在 $\mathfrak r$ 内。商 $\mathfrak g/A$ 的根基是 $\mathfrak r/A$，由归纳有 Levi 子代数；其原像是交换理想 $A$ 扩张半单代数，故由已证情形分裂，得到原代数的 Levi 子代数。若有两个 Levi 子代数，它们的商像由商中的 $\exp(\operatorname{ad}\bar a)$ 共轭，其中 $\bar a$ 在商的幂零根基。后者等于 $N/A$，故可提升至 $a\in N$。做此共轭后，两个 Levi 子代数在共同原像中相差由一个 $b\in A$ 给出的共轭。因 $[A,N]=0$，两指数的复合是 $\exp(\operatorname{ad}(a+b))$，仍由幂零根基中的元素给出，证明了 Levi–Malcev 定理。

---
