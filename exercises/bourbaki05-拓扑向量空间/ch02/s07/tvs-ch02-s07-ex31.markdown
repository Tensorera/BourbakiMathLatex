## 题面

\* 设 X 是 R 的紧区间 $[0, 1]$ ，$\Phi$ 是由 X 上定义的连续实值函数与函数 $t \mapsto |t - a|^{-\alpha}$ （其中 $a \in X$ 且 $0 < \alpha < 1$ ；我们置 $0^{-\alpha} = +\infty$ （对 $\alpha > 0$ ））所构成的集合。在 X 上测度所成的空间 $\mathcal{M}(X)$ 中，设 $M_{\Phi}^{+}$ 是满足如下条件的测度 $\mu \geqslant 0$ 所成之集：$\Phi$ 的所有函数都是 $\mu$ -可积的。

**a)** 给 $\mathcal{M}_{\Phi}^{+}$ 装备由 $\mathbf{R}^{\Phi}$ 的乘积结构诱导的一致结构。证明：对这个一致结构，$\mathcal{M}_{\Phi}^{+}$ 是一个真的、凸的、完备的锥。（注意：对每个函数 $f \in \Phi$ ，存在 $g \in \Phi$ ，使得对所有 $\varepsilon > 0$ ，存在 $u \in \mathcal{C}(\mathbf{X}; \mathbf{R})$ 满足 $0 \leqslant f - u \leqslant \varepsilon g$ 。b) 证明：锥 $\mathcal{M}_{\Phi}^{+}$ 没有极生成元。（注意：如果 $\mu \in \mathcal{M}_{\Phi}^{+}$ ，那么所有测度 $\lambda$ （满足 $0 \leqslant \lambda \leqslant \mu$ ）都属于 $\mathcal{M}_{\Phi}^{+}$ 。）

**b)** 证明：由 $\mu \in \mathcal{M}_{\Phi}^{+}$ （满足 $\mu(1) = 1$ ）所成之集 S 是锥 $\mathcal{M}_{\Phi}^{+}$ 的一个底，并且是 $\mathbf{R}^{\Phi}$ 中的一个单纯形（II, 第 71 页, 习题 41）。 *

## 解答

**a)** 以积分嵌入 $\mathbf R^\Phi$，连续函数的坐标已分离 Radon 测度。可积的非负测度构成尖凸锥。设 $(\mu_i)$ 为逐坐标 Cauchy 网，记每个坐标的实数极限为 $L_f$。在 $C(X,\mathbf R)$ 上，$f\mapsto L_f$ 是正线性型，且 $|L_f|\le L_1\|f\|_\infty$，故由 Riesz 表示定理对应有限正测度 $\mu$。

对每个奇异函数 $f(t)=|t-a|^{-\alpha}$，其截断 $f\wedge R$ 连续，且 $\int(f\wedge R)\,d\mu\le L_f$，因为对 $\mu_i$ 有同一不等式并可取网极限。单调收敛给出 $\int f\,d\mu\le L_f<\infty$。选 $\alpha<\beta<1$ 并记 $g(t)=|t-a|^{-\beta}$。对任意 $\varepsilon>0$，选足够大的 $R$，使 $0\le f-(f\wedge R)\le\varepsilon g$ 在 $t\ne a$ 时成立。由于 $g$ 可积，$\mu_i,\mu$ 均在 $a$ 处没有原子。积分、取网极限并使用 $L_g<\infty$，便得到 $0\le L_f-\int(f\wedge R)\,d\mu\le\varepsilon L_g$。令截断趋于 $f$，得到 $L_f=\int f\,d\mu$。所以 $\mu$ 属于题中的锥并且网在诱导一致结构下收敛。

**无极生成元。** 对每个 $a$，奇异函数的可积性强迫 $\mu(\{a\})=0$。若 $\mu\ne0$，可取一个 Borel 集 $B$ 使 $0<\mu(B)<\mu(X)$。例如区间上的累积分布函数连续，由介值定理可选这样的子区间。限制在 $B$ 和在其补集上的两部分都被 $\mu$ 控制，因而仍属于锥，并且互不成比例。故 $\mu$ 不在任何极生成元上。

**题面最后一问。** 非零正测度的总质量严格正，唯一归一化到总质量 $1$，所以 $S$ 是该锥的底。它在自己的线性张成所定义的序下是单纯形。具体地，这个线性张成由使所有 $f\in\Phi$ 对其全变差可积的有限实有符号测度组成。由 Jordan 分解确实得到正负两部分均在原锥。通常的测度格运算仍留在该空间，因为对两测度作上确界或下确界，其全变差由两者全变差之和控制。因此这个序向量空间是格，依 II.71 页习题 41 的定义，$S$ 是单纯形。在 $\mathbf R^\Phi$ 中识别为其积分坐标像即可。

---
