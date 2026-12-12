## 题面

设 E 是一个完全格序空间。若 $\mathfrak{F}$ 中存在一个上有界（相应地，下有界、有界）的集合，则称 E 上的滤子 $\mathfrak{F}$ 是上有界的（相应地，下有界的、有界的）。对上有界（相应地，下有界）的滤子 $\mathfrak{F}$ ，$\mathfrak{F}$ 的上极限（相应地，下极限），记作 lim sup $\mathfrak{F}$ （相应地，lim inf $\mathfrak{F}$ ），定义为 E 的元素 $\inf_{\mathrm{X}}(\sup \mathrm{X})$ （相应地，$\sup_{\mathrm{X}}(\inf \mathrm{X})$ ），其中 X 取遍

$\mathfrak{F}$ 中上有界（相应地，下有界）的集合所成的集。若 $\mathfrak{F}$ 有界，则 $\liminf\mathfrak{F} \leqslant \limsup\mathfrak{F}$ ；称 $\mathfrak{F}$ 关于 E 的序结构有一个极限或收敛，如果 $\limsup\mathfrak{F} = \liminf\mathfrak{F}$ ；这时这两个元素的公共值记作 $\lim\mathfrak{F}$ ，并称 $\mathfrak{F}$ 收敛于 E 的这个元素。若有界滤子有一个极限，则每个更细的滤子有相同的极限（关于序结构）。

**a)** 为使有界滤子 $\mathfrak{F}$ 关于序结构有一个极限，必须且只须 $\inf_{\mathbf{X}} (\sup \mathbf{X} - \inf \mathbf{X}) = 0$ ，其中 $\mathbf{X}$ 取遍 $\mathfrak{F}$ 中有界的集合（可以利用下述事实：若在 E 中 $(x_{\alpha})$ 与 $(y_{\alpha})$ 是两个有下界的递减族，具有同一个右有向的指标集，则

$$
\inf (x _ {\alpha} + y _ {\alpha}) = \inf x _ {\alpha} + \inf y _ {\alpha};
$$

为证明此公式，只需注意 $\inf (x_{\alpha} + y_{\alpha})\leqslant x_{\beta} + y_{\gamma}$ 对每一对指标 $\beta ,\gamma)$ 成立。

**b)** 设 A 是被滤子 G 过滤的集合，f 是 A 到 E 中的一个映射；若 $f(\mathfrak{G})$ 是 E 中一个有极限（关于序结构）的有界滤子的基，则称 f 关于 G、按 E 的序结构有一个极限。试证：若 A 是一个有向序集，且 f 是 A 到 E 中的递增映射并在 A 上有上界，则 f 关于 A 的截面滤子有一个极限，等于 $\sup f(x)$ 。

**c)** 设 $(\mathbf{E}_{\iota})$ 是一族完全格序空间，E 是诸 $E_{\iota}$ 的乘积完全格序空间。为使 E 上的有界滤子 F 关于序结构收敛，必须且只须对每个 $\iota$ ，以 $\Pr_{\iota}(\mathfrak{F})$ 为基的滤子在 $E_{\iota}$ 中收敛；若 $a_{\iota}$ 是其极限，则 $a = (a_{\iota})$ 是 F 的极限。

## 解答

对有界滤子可以只用其中的序有界成员（它们形成基）。其 $\inf_X\sup X$、$\sup_X\inf X$ 都存在，且后一项不超过前一项，因为任意两个滤子成员相交。更细的滤子只会提高下极限、降低上极限，故若相等，极限保持。若只有单侧有界，题文字面定义未必给 $E$ 中元素，例如 $E=\mathbb R$ 上趋向 $-\infty$ 的尾滤子只有上有界，此时上极限为扩充实数 $-\infty$。以下均按题中双侧有界情形。

**(a)** 以反包含给有界滤子成员排序，两个族 $\sup X$ 与 $-\inf X$ 都递减且有下界。两个递减族和的下确界等于下确界之和：因任两指标有共同后继，和的下确界 $\le x_\beta+y_\gamma$ 对所有 $\beta,\gamma$，分别取下确界得一方向，另方向由下界直接。因此 $\inf_X(\sup X-\inf X)=\limsup\mathfrak F-\liminf\mathfrak F$。

**(b)** 尾集像 $f(\{a:a\ge b\})$ 下界为 $f(b)$，上确界是全局的上确界（该尾共尾）。故对应滤子有界，上极限为该上确界，下极限也为 $\sup_b f(b)$，即同一点。

**(c)** 有界集在乘积中的上、下确界逐坐标计算，投影滤子又以上述有界成员的投影为基。因此上下极限也逐坐标计算；它们相等当且仅当各个坐标都相等，极限即所述元组。

---
