## 题面

**第 15 题**

设基域 $k$ 的特征为零。

除非另有明确说明，李代数均假定为有限维的。

所考察的所有 g-模（习题14和15中的模除外）均假定为有限维的。

令 $\lambda \in \mathfrak{h}^*$，令 $v$（分别地，$v'$）为 $\mathrm{Z}(\lambda)$（分别地，$\mathrm{E}(\lambda)$）中权为 $\lambda$ 的本原元。令 $\mathrm{I}$（分别地，$\mathrm{I}'$）为 $v$（分别地，$v'$）在 $\mathrm{U}(\mathfrak{g})$ 中的湮没子。

$$
a) \mathrm{I} = \mathrm{U} (\mathfrak {g}) \mathfrak {n} _ {+} + \sum_ {h \in \mathfrak {h}} \mathrm{U} (\mathfrak {g}) (h - \lambda (h)).
$$

**b)** I' 是不等于 U(g) 且包含 I 的 U(g) 的最大左理想。

**c)** 若 $\lambda \in \mathrm{P}_{++}$，则

$$
\mathrm{I} ^ {\prime} = \mathrm{I} + \sum_ {\alpha \in \mathrm{B}} \mathrm{U} (\mathfrak {g}) X _ {- \alpha} ^ {\lambda (H _ {\alpha}) + 1} = \mathrm{I} + \sum_ {\alpha \in \mathrm{B}} \mathrm{U} (\mathfrak {n} _ {-}) X _ {- \alpha} ^ {\lambda (H _ {\alpha}) + 1}.
$$

（使用前一习题。）

## 解答

**a)** 把 PBW 单项式按负根、嘉当、正根排序，模掉题中左理想后只剩负根单项式。它们作用在 $v$ 上为 $Z(\lambda)$ 的 PBW 基，所以没有额外的零化元。

**b)** 含 $I$ 的左理想恰对应 $Z(\lambda)$ 的子模。唯一极大真子模是所有真子模之和，因为真子模的最高权空间均为零。它的原像就是 $I'$。

**c)** 由习题 14 写出该真子模的两个生成式，取 $U\to Z(\lambda)$ 的原像即为所求公式。

---
