## 题面

**第 4 题** ¶

设基域 $k$ 的特征为零。

除非另有明确说明，李代数均假定为有限维的。

以下所考虑的所有 g-模都假设为有限维的。

假设 g 是单的，记 $\gamma$ 为 $R_{+}$ 中满足 $H_{\gamma}$ 是 $R^{\vee}$ 的最高根的元素；写作 $H_{\gamma} = \sum_{\alpha \in B} n_{\alpha} H_{\alpha}$。有 $\langle \rho, H_{\gamma} \rangle = \sum n_{\alpha} = h - 1$，其中 h 是 R 的 Coxeter 数（第VI章§1第11节命题31）。

**a)** 令 $\alpha \in \mathrm{B}$。证明对所有 $\beta \in \mathrm{R}_{+}$，

$$
\langle \varpi_ {\alpha} + \rho , H _ {\beta} \rangle \leq h + n _ {\alpha} - 1,
$$

并且当 $\beta = \gamma$ 时取等号。推出 $\dim \mathrm{E}(\varpi_{\alpha})$ 的每个素因子都 $\leq h + n_{\alpha} - 1$。

**b)** 假设 $\varpi_{\alpha}$ 不是极小权，即~$n_{\alpha} \geq 2$。令 $m \in [2, n_{\alpha}]$ 且 $p = h + m - 1$。验证（参见~第VI章图版），存在 $\beta \in \mathrm{R}_{+}$，使得 $\langle \varpi_{\alpha}, H_{\beta} \rangle = n_{\alpha}$，且 $\langle \rho, H_{\beta} \rangle = h - 1 - (n_{\alpha} - m)$，从而 $\langle \varpi_{\alpha} + \rho, H_{\beta} \rangle = p$。推出，若 $p$ 是素数，则 $p$ 整除 $\dim \mathrm{E}(\varpi_{\alpha})$。（注意，对于 $p$，$\langle \rho, H_{\beta} \rangle$ 不整除任何 $\beta \in \mathrm{R}_{+}$，参见~习题3。）

$c$ ) 当 $\mathfrak{g}$ 为 $\mathrm{G}_2$ 型（分别为 $\mathrm{F}_4,\mathrm{E}_8$ 型）时，有 $h = 6$（分别为 12、30），且 $\dim \mathrm{E}(\varpi_{\alpha})$ 被 7 整除（分别被 13、31 整除）；当 $\mathfrak{g}$ 为 $\mathrm{E}_6$ 型（分别为 $\mathrm{E}_7$ 型），且 $\varpi_{\alpha}$ 不是极小权时，$\dim \mathrm{E}(\varpi_{\alpha})$ 被 13 整除（分别被 19 整除）。

## 解答

**a)** 对偶系的任何正根都逐坐标不超过最高根。因此 $\varpi_\alpha(H_\beta)\le n_\alpha$ 且 $\rho(H_\beta)\le h-1$，在 $\gamma$ 同时取等。维数的整数值由这些分子除以整数分母得到，其素因子必来自某个分子，故有界。

**b)** 需在对偶根系中找第 $\alpha$ 个坐标为 $n_\alpha$ 且高度为 $h-1-(n_\alpha-m)$ 的根。经典型最高根各坐标至多二，取最高根便足够。例外型可按下列有限枚举复核。以单位向量为初始根，用对偶 Cartan 矩阵的第 $i$ 行 $C_i$ 反复加入 $v-(C_i v)e_i$，直到集合稳定；取全坐标非负者并按坐标和分组。用第 VI 章的结点编号，$G_2,F_4,E_6,E_7,E_8$ 的最高对偶根依次为
$$
(2,3),\quad(2,4,3,2),\quad(1,2,2,3,2,1),
\quad(2,2,3,4,3,2,1),\quad(2,3,4,6,5,4,3,2).
$$
对每个保有最高坐标 $n_i$ 的筛选集合，所得高度包含从 $h+1-n_i$ 到 $h-1$ 的每个整数；这可用如下同一循环检查，其中 $C$ 为对偶 Cartan 矩阵：

    roots = {tuple(int(i == j) for i in range(len(C))) for j in range(len(C))}
    queue = list(roots)
    for v in queue:
        for i, row in enumerate(C):
            w = list(v)
            w[i] -= sum(a * b for a, b in zip(row, v))
            w = tuple(w)
            if w not in roots:
                roots.add(w)
                queue.append(w)
    positive = [v for v in roots if min(v) >= 0]
    top = max(positive, key=sum)
    h = sum(top) + 1
    for i, n in enumerate(top):
        assert set(range(h + 1 - n, h)) <= {sum(v) for v in positive if v[i] == n}

枚举之所以穷尽，是因为每条根 Weyl 共轭到某条单根。取所需高度即得分子 $p=h+m-1$。若 $p$ 为素数，它不整除任何不超过 $h-1$ 的分母，故整除维数。

**c)** 这些型的非微小坐标均至少为二。在 b) 取 $m=2$，所得 $h+1$ 恰分别为 $7,13,31,13,19$。

---
