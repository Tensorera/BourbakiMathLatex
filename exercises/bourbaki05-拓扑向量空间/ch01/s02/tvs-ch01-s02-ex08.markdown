## 题面

设 $p$ 是一个素数，$\mathbf{Q}_p$ 是 $p$ 进数域 (GT, III, § 6, 习题 23)。设 $\mathrm{E}_0$ 是拓扑乘积空间 $\mathbf{Q}_p \times \mathbf{R}$；若用 $\mathbf{K}$ 表示带离散拓扑的域 $\mathbf{Q}$，则 $\mathrm{E}_0$ 是 $\mathbf{K}$ 上的拓扑向量空间。设 $\mathbf{M}$ 是由元素 $(r, r)$（其中 $r$ 取遍 $\mathbf{Q}$）组成的向量子空间；又设 $\theta$ 是一个无理数，$\mathbf{N}$ 是由元素 $(0, r\theta)$（其中 $r$ 取遍 $\mathbf{Q}$）组成的向量子空间。设 $\mathbf{E}$ 是子空间 $\mathbf{M} + \mathbf{N}$（在 $\mathrm{E}_0$ 中）；证明 $\mathbf{N}$ 是 $\mathbf{E}$ 中的一个闭超平面，但不存在 $\mathbf{N}$ 的拓扑补子空间（注意 $\mathbf{M}$ 在 $\mathrm{E}_0$ 中处处稠密）。

## 解答

$N$ 是 $\mathbf E$ 上第一个坐标映射的核，故是闭超平面。任一代数补由某个向量 $(1,1+c\theta)$ 生成，其中 $c\in\mathbf Q$ 且 $1+c\theta\ne0$。对任一 $p$ 进开球，可取其中有理数 $q_0$ 及整数 $m$，使 $q_0+p^m\mathbf Z_{(p)}$ 仍在该球中。$\mathbf Z_{(p)}$ 在实轴稠密（以趋于无穷且不被 $p$ 整除的分母逼近），故该集合在实轴也稠密。这说明有理对角线在 $\mathbf Q_p\times\mathbf R$ 中稠密，把实坐标乘以 $1+c\theta$ 后依然稠密。因此任一代数补在 $E$ 中稠密且为真子空间，而拓扑补须闭。

---
