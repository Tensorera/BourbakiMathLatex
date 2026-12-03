## 题面

¶ 设 M 是一个 A-模，它是一个子模族（有限或非有限） $(\mathbf{M}_{\lambda})_{\lambda \in L}$ 的直和，使得对所有 $\lambda \in L$ ， $\operatorname{End}(\mathbf{M}_{\lambda})$ 的不可逆元素构成该环的一个双边理想（这意味着 $\mathbf{M}_{\lambda}$ 是不可分解的）。

(a) 设 $f, g$ 是 $\mathbf{M}$ 的两个自同态，满足 $f + g = 1_{\mathbf{M}}$ 。证明：对于互异指标的每个有限序列 $(\lambda_k)_{1 \leqslant k \leqslant s}$ （在 $\mathbf{L}$ 中取的），存在一个子模族 $\mathbf{N}_k$ ( $1 \leqslant k \leqslant s$ )（ $\mathbf{M}$ 的），使得对每个 $k$ ，自同态 $f, g$ 之一限制在 $\mathbf{M}_{\lambda_{k}}$ 上时是该子模到 $\mathbf{N}_k$ 上的一个同构，并且 $\mathbf{M}$ 是诸 $\mathbf{N}_k$ ( $1 \leqslant k \leqslant s$ ) 与诸 $\mathbf{M}_{\lambda}$ （ $\lambda$ 不同于 $\lambda_k$ 者）的直和。（化简到 $s = 1$ 的情形；若 $\pi_{\lambda}$ 是 $\mathbf{M}$ 到 $\mathbf{M}_{\lambda}$ 上的典范投影——对应于 $\mathbf{M}_{\lambda}$ 与 $\bigoplus_{\mu \neq \lambda} \mathbf{M}_{\mu}$ 的直和分解——注意 $\pi_{\lambda} \circ f$ 或 $\pi_{\lambda} \circ g$ 之一限制在 $\mathbf{M}_{\lambda}$ 上时是 $\mathbf{M}_{\lambda}$ 的一个自同构。）

(b) 设 $f$ 是 $\mathbf{M}$ 的一个幂等自同态。证明存在至少一个指标 $\lambda \in \mathbf{L}$ ，使得 $f$ 在 $\mathbf{M}_{\lambda}$ 上的限制是 $\mathbf{M}_{\lambda}$ 到 $f(\mathbf{M}_{\lambda})$ 上的一个同构；此外 $f(\mathbf{M}_{\lambda})$ 是 $\mathbf{M}$ 的一个直因子。（若 $g = 1_{\mathbf{M}} - f$ ，注意存在一个有限的指标序列 $(\lambda_k)_{1 \leqslant k \leqslant s}$ ，使得 $\operatorname{Ker}(g)$ 与诸 $\mathbf{M}_{\lambda_k}$ 的直和的交 $\neq \{0\}$ ，并利用 (a)。）

(c) 从 (b) 推出，M 的每个不可分解直因子都同构于某个 $M_{\lambda}$ 。

(d) 设 $(\mathrm{N}_{\kappa})_{\kappa\in K}$ 是 M 的一族不可分解子模，M 是它们的直和；由 (c)，每个 $N_{\kappa}$ 同构于某个 $M_{\lambda}$ ，反之亦然。设 T 为 M 的不可分解子模的类（在同构关系下）的集合，使得某个 $M_{\lambda}$ （或某个 $N_{\kappa}$ ）属于这些类之一。对所有 $t\in T$ ，设 $\mathrm{R}(t)$ （相应地 $\mathrm{S}(t)$ ）为 $\lambda\in L$ （相应地 $\kappa\in K$ ）中使 $M_{\lambda}\in t$ （相应地 $N_{\kappa}\in t$ ）者组成的集合。证明：对所有 $t\in T$ , $\mathrm{Card}(\mathrm{R}(t))=\mathrm{Card}(\mathrm{S}(t))$ 。（在 (a) 的记号中，令 $\mathrm{J}(\kappa)$ 为由满足如下条件的 $\lambda\in L$ 组成的集合： $\pi_{\lambda}$ 在 $N_{\kappa}$ 上的限制是 $N_{\kappa}$ 到 $M_{\lambda}$ 上的一个同构；证明 $\mathrm{J}(\kappa)$ 是有限的，并且诸 $\mathrm{J}(\kappa)$ 覆盖 $\mathrm{R}(t)$ （当 $\kappa$ 遍历 $\mathrm{S}(t)$ 时）。由此推出， $\mathrm{Card}(\mathrm{S}(t))\leqslant\mathrm{Card}(\mathrm{R}(t))$ （当 $\mathrm{R}(t)$ 无限时）。当 $\mathrm{R}(t)$ 有限时，借助 (a) 证明 M 是诸 $M_{\lambda}$ （ $\lambda\notin R(t)$ ）与 $(\mathrm{N}_{\kappa})_{\kappa\in\mathrm{S}(t)}$ 的一个基数为 $\mathrm{R}(t)$ 的子族的直和。

(e) 由 (d) 以及习题 22 和习题 21(d) 推出，若 $(\mathbf{E}_{\lambda})_{\lambda \in L}$ 和 $(\mathbf{E}_{\kappa}^{\prime})_{\kappa \in K}$ 是 $\{0\}$ 在模 F 中的两个既约不可约分解，则 L 与 K 是等势的。

## 解答

**(a)** 对一个待更换因子 $M_\lambda$，令 $\pi$ 为相对于当前其他因子的投影。$\pi f|_{M_\lambda}+\pi g|_{M_\lambda}=1$，因此至少一个是自同构，否则它们的和仍是非单位。以 $h$ 记对应的 $f$ 或 $g$。$h(M_\lambda)$ 投影到 $M_\lambda$ 是同构，故它与原补因子直和为 $M$，且 $h|_{M_\lambda}$ 是同构。逐个更换指定因子即可。每一步中的补因子都包括先前插入的因子。

**(b)** 需要假设 $f\ne0$，因为零幂等映射在任何非零 $M_\lambda$ 上都不单射。取 $0\ne z\in\operatorname{im}f=\ker g$，其支撑包含在有限个 $M_{\lambda_k}$ 中。对这些因子使用 (a)。若全都选到 $g$，则 $g(z)$ 是互异直因子中的若干分量之和，其中至少一个非零，因为 $g$ 在各原因子上单射。这与 $g(z)=0$ 矛盾。所以某个因子选到 $f$，符合要求。

**(c)** 对不可分解直因子 $P$ 的投影 $f$ 应用 (b)，得到一个非零直因子 $f(M_\lambda)\subseteq P$。它是 $M$ 的直因子，在 $P$ 中也分裂，故由不可分解性等于 $P$。由此，每个 $N_\kappa$ 也具有非单位理想这一性质，可以对调两个分解。

**(d)** 令 $p_\lambda,q_\kappa$ 分别为取 $M_\lambda,N_\kappa$ 分量的投影，并将它们视为 $M$ 的自同态。对固定 $M_\lambda$，至少一个复合 $p_\lambda q_\kappa|_{M_\lambda}$ 可逆。事实上，若它们都在非单位理想中，取 $0\ne x\in M_\lambda$，那么只有有限多个 $q_\kappa(x)$ 非零。相应复合的有限和 $u$ 仍在非单位理想中，但 $u(x)=x$，所以可逆的 $1-u$ 消去了 $x$，矛盾。复合可逆使 $q_\kappa|_{M_\lambda}$ 成为一个分裂单射到 $N_\kappa$。后者不可分解，故该映射及 $p_\lambda|_{N_\kappa}$ 都是同构。于是题中的 $\mathrm J(\kappa)$ 在 $\kappa$ 遍历 $\mathrm S(t)$ 时覆盖 $\mathrm R(t)$。每个 $\mathrm J(\kappa)$ 有限，因为取固定的 $0\ne y\in N_\kappa$，凡是投影同构的坐标皆在 $y$ 关于第一组分解的有限支撑中。

对调两分解得到反向的有限集覆盖。因此若一侧无限，则两侧都无限，并有两个方向的基数不等式。若 $\mathrm R(t)$ 有限，则依次用 $N_\kappa$ 替换各 $M_\lambda$（$\lambda\in\mathrm R(t)$）。在每一步，用当前分解下到 $M_\lambda$ 的投影代替 $p_\lambda$，上述恒等映射论证仍适用，给出同构地投影到该坐标的 $N_\kappa$。先前已插入的 $N_\kappa$ 属于当前补因子，投影为零，故不会重复选择。这得到题中的交换分解和 $|\mathrm R(t)|\le|\mathrm S(t)|$。对调则得相等。

**(e)** 当两分解有限时，习题 21(d) 给出同一内射包络的两个有限不可分解直和分解，习题 22 保证满足 (d) 的非单位理想条件。用 (d) 比较重数及总项数便是所求。

若允许任意无限的既约不可约分解，仅凭题面条件结论不成立。例如 $F=\mathbb F_2^{\mathbb N}$，自然坐标核给出可数的既约不可约分解。另在 $F$ 上取 Hamel 基，相应坐标核也构成既约不可约分解，其指标集却不可数，因为可数基在有限域上只生成可数向量空间。两组中的每一项都由对应的单坐标向量见证其不可删除。

若对两无限分解增加习题 16(b) 中典范映射确实进入直和的条件，则仍可证明等势。每个分解使 $F$ 本性嵌入相应直和，且其像与每个单坐标交非零，交本身是任意两个非零子模交非零的模。由习题 15(c)，这些交的直和在 $F$ 中本性。对两组这样的本性直和 $\bigoplus_i U_i$、$\bigoplus_j V_j$，从每个 $V_j\cap\bigoplus_i U_i$ 选取非零 $x_j$。各 $Ax_j$ 在 $V_j$ 中本性，所以它们的直和在 $F$ 中本性，必须与每个 $U_i$ 非零相交。每个 $i$ 因而出现在至少一个 $x_j$ 的有限支撑中。交换两边得到反向覆盖。比较覆盖的基数，得无限情形的等势关系。

---
