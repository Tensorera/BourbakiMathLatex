## 题面

在下面的习题中，当 E 是巴拿赫空间时，我们用 $\mathcal{C}alk(E)$ 表示卡尔金代数 $\mathcal{L}(E)/\mathcal{L}^{c}(E)$ 。用 $\pi$ 表示从 $\mathcal{L}(E)$ 到 $\mathcal{C}alk(E)$ 上的典范投影 。

若 E 是复希尔伯特空间，我们给 $\mathcal{C}alk(\mathrm{E})$ 赋以由 $\mathcal{L}(\mathrm{E})$ 的对合经取商而诱导的对合。

我们沿用上一习题的记号。

**a)** 用 $\mathrm{T}(\mathbf{S}_{1})$ 表示 $\mathcal{L}(\mathrm{F})$ 中由特普利茨算子 $T_{e_{1}}$ 与 $T_{e_{-1}}$ 生成的闭子代数。证明 $\mathrm{T}(\mathbf{S}_{1})$ 是 $\mathcal{L}(\mathrm{F})$ 的星子代数。

**b)** 设 $f \in \mathcal{C}(\mathbf{S}_1)$ 。证明 $T_f$ 属于 $T(\mathbf{S}_1)$ 。

**c)** $\mathrm{T}(\mathbf{S}_{1})$ 在 F 上的表示是不可约的；星代数 $\mathrm{T}(\mathbf{S}_{1})$ 包含 $\mathcal{L}^{\mathrm{c}}(\mathrm{F})$ 。

$d)$ $u \in \mathrm{T}(\mathbf{S}_1)$ 当且仅当存在 $f \in \mathcal{C}(\mathbf{S}_1)$ 与 $h \in \mathcal{L}^c(\mathrm{F})$ 使得 $u = \mathrm{T}_f + h$ 。（证明形如 $\mathrm{T}_f + h$ 的自同态所成之集在 $\mathcal{L}(\mathrm{F})$ 中构成一个闭星代数。）

**e)** 存在对合代数态射的一个正合列

$$
0 \longrightarrow \mathcal {L} ^ {\mathrm{c}} (\mathrm{F}) \longrightarrow \mathrm{T} (\mathbf {S} _ {1}) \stackrel {\varrho} {\longrightarrow} \mathcal {C} (\mathbf {S} _ {1}) \longrightarrow 0
$$

使得 $\varrho(\mathrm{T}_f) = f$ 对每个函数 $f \in \mathcal{C}(\mathbf{S}_1)$ 成立。

## 解答

记 $S=T_{e_1}$，则 $S^*=T_{e_{-1}}$，且 $S^*S=I$。

**(a)** 生成元在取伴随下交换，故其生成的闭子代数对伴随封闭，并含单位。这是 $\mathcal L(F)$ 的 $C^*$ 子代数。

**(b)** $T_{e_n}$ 是 $S$ 或 $S^*$ 的相应次幂。因此三角多项式的 Toeplitz 算子都在该代数中。对连续符号作一致逼近，利用 $\|T_f-T_g\|\le\|f-g\|_\infty$，得结论。

**(c)** $P_0=I-SS^*$ 是到常数的秩一投影。$S^mP_0(S^*)^n$ 是把 $e_n$ 送到 $e_m$ 的矩阵单位，所以该代数包含所有紧算子（有限矩阵块在紧算子中稠密）。若某闭不变子空间含非零向量，则这些矩阵单位把它的某个非零坐标送到任意基方向，故它等于 $F$；这证明不可约。

**(d, e)** 由前题，映射 $j(f)=\pi(T_f)$ 是单射的 $C^*$ 态射，因而等距且像闭。于是形如 $T_f+h$ 的集合正是闭星代数 $\pi^{-1}(j(C(S_1)))$。它含生成元，故含 $T(S_1)$；由 (b,c)，其中每个 $T_f+h$ 反过来都在 $T(S_1)$。所以两者相同。令 $\varrho=j^{-1}\circ\pi$ 在此代数上限制。它是满射的保伴随态射，核恰为紧算子，并把 $T_f$ 送到 $f$，故得到题示正合列。

---
