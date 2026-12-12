## 题面

采用 No. 6 的记号，试证：为使 X 上存在测度 $\mu \neq 0$ 满足

$$
\mu \left(f _ {J} \circ \operatorname{pr} _ {J}\right) = \lim _ {K \supset J} \mu_ {K} \left(f _ {J} \circ \operatorname{pr} _ {J, K}\right) = \mu_ {J} \left(f _ {J}\right) \cdot \prod_ {\lambda \in L - J} \mu_ {\lambda} (1)\tag{1}
$$

对每个有限子集 $\mathbf{J}$ ⊂ $\mathbf{L}$ 及每个函数 $f_{\mathbf{J}} \in \mathcal{C}(\mathrm{X}_{\mathbf{J}}; \mathbf{C})$ ，必须且只须下述三个条件成立：

$1^{\circ} \mu_{\lambda} \neq 0$ 对所有 $\lambda \in L$ 成立。

$2^{\circ}$ 存在有限子集 $\mathbf{J}_0$ ⊂ $\mathbf{L}$ ，使族 $(\mu_{\lambda}(1))_{\lambda \in \mathbf{L} - \mathbf{J}_0}$ 在 $\mathbf{C}^*$ 中可乘（从而有乘积 $\neq 0$ ）。

$3^{\circ}$ 族 $(\| \mu_{\lambda}\|)_{\lambda \in L}$ 在 $\mathbf{R}_{+}^{*}$ 中可乘（从而有乘积 $\neq 0$ ）。

在什么条件下，(1) 的右端对 L 的每个有限子集 J 及每个函数 $f_{\mathrm{J}} \in \mathcal{C}(\mathrm{X}_{\mathrm{J}}; \mathbf{C})$ 都等于 0 ？

## 解答

记 $m_\lambda=\mu_\lambda(1)$、$b_\lambda=\|\mu_\lambda\|$。有限柱函数的积分在 $K\supset J$ 处是 $\mu_J(f_J)\prod_{\lambda\in K\setminus J}m_\lambda$。

若非零的 $\mu$ 存在，柱函数一致稠密，故某个柱积分非零。若有 $\mu_\lambda=0$，每个这样的有限积分最终为零，矛盾，故 $1^\circ$。选一个非零柱的指标集 $J_0$，有限标量乘积在 $L\setminus J_0$ 上须收敛到非零值 $m$，于是满足 $2^\circ$（尤其这个余集无零因子）。对每个有限 $F\supset J_0$，$\mu$ 的 $F$ 边缘是
$\mu_F\cdot m/\prod_{\lambda\in F\setminus J_0}m_\lambda$，
其范数不超过 $\|\mu\|$。有限乘积的范数是各范数之积，故
$\prod_{\lambda\in F\setminus J_0}(b_\lambda/|m_\lambda|)$
有统一上界。各比值 $\ge1$，所以这正实乘积收敛到有限非零值；再乘 $|m|$ 与 $J_0$ 的有限正因子，即得 $3^\circ$。

反过来有这三个条件时，尾部标量乘积对每个有限移除都有极限（少数零因子只使相关尾部为零）。在有限集 $J\supset J_0$ 的柱函数上，用题式定义线性形式；换更大有限集时由有限乘积及尾部因子分解保持一致。它受范数常数 $\prod_L b_\lambda$ 控制，因为尾部标量乘积的模不超过对应的范数乘积。因此唯一连续延拓到 $C(X)$，且它非零，因为 $J_0$ 的乘积测度非零，余尾 $m$ 也非零。任一其余有限柱可在 $J\cup J_0$ 上重新表达，故仍满足原公式。

关于全零的情形，以题式中有限阶段积分的极限解读：若某个因子测度为零，则所有这些积分最终为零。若所有因子测度非零，每个 $\mu_J$ 都非零，故全部极限为零当且仅当去掉每个有限 $J$ 后的标量乘积都趋零。这又等价于：或者有无限多个零质量 $m_\lambda$；或者零质量只有有限多个，而删掉这些零质量后非零数族的有限乘积网趋零。若后一个网根本无极限且没有零因子测度，就会有柱积分不收敛。最后写成“测度积分乘一个无穷标量”的形式时，该标量乘积本身须有定义；有限阶段极限形式也适用于零测度因子遮蔽了未定义标量乘积的情形。

---
