## 题面

设 D 是 Banach 空间 F 中的闭凸集，其内部非空，f 是取值于 F 的可测函数，使得 $\mathbf{f}(\mathbf{X}) \subset \mathbf{D}$。设 g 是可积函数 $\geqslant 0$、非可忽略，且使 fg 可积。假设点

$$
\mathbf {c} = \frac {\int \mathbf {f} g d \mu}{\int g d \mu}
$$

是 $\mathbf{D}$ 的一个边界点；证明：若 $\mathbf{V}$ 是 $\mathbf{D}$ 在点 $\mathbf{c}$ 处的所有闭支撑超平面的交，则 $\mathbf{f}(x) \in \mathbf{V} \cap \mathbf{D}$ 几乎处处成立（在由点 $x$（满足 $g(x) > 0$）组成的集中）（利用 §5 定理 4 化归为 $F$ 可分（即含可数稠密集）的情形；然后注意 $V$ 是 $D$ 在点 $c$ 处可数个支撑超平面族的交）。

证明：若 F 有限维，且 A 是点 c 关于 D 的面（TVS, II, §7, 习题 3），则假设蕴含 $\mathbf{f}(x) \in \mathbf{A}$ 几乎处处成立（在由满足 $g(x) > 0$ 的点 x 组成的集中）（对 F 的维数用归纳法论证）。

## 解答

以 $d\nu=g\,d\mu/\int g\,d\mu$ 定义概率测度。它与 $\mu$ 在 $\{g>0\}$ 上有相同的零集，因为 $\{g>0\}$ 是 $\{g\ge1/n\}$ 的可数并。函数 $\mathbf f$ 关于 $\nu$ 可积，重心为 $\mathbf c$。任取一个支撑超平面 $H=\{\ell=\ell(\mathbf c)\}$，将连续实线性泛函 $\ell$ 的符号选成使 $\ell-\ell(\mathbf c)\ge0$ 于 $D$。这一非负函数与 $\mathbf f$ 复合后积分为零，故 $\mathbf f(x)\in H$ 对 $\nu$ 几乎所有 $x$ 成立。

由可积函数的 Lusin 性质，有一列紧集，其并为 $\nu$ 全测度，$\mathbf f$ 在每个紧集上连续。这些紧集的像是可分的紧度量空间，因此在一个可分的闭子空间 $F_0$ 中包含 $\mathbf f$ 的几乎处处值。（也可取逼近 $\mathbf f$ 的一列简单函数的值所生成的闭子空间。）在第二可数的 $F_0$ 内，开集 $F_0\setminus V$ 是各 $F_0\setminus H$ 的并，可抽出一个可数子覆盖。对所选支撑超平面的可数族合并上段零集，即得 $\mathbf f\in V\cap D$ 几乎处处。

在有限维情形，置 $D_0=D$，并在 $\mathbf c$ 不属于 $D_i$ 的相对内部时，于 $\operatorname{aff}(D_i)$ 内取 $D_i$ 在 $\mathbf c$ 处的支撑超平面，令 $D_{i+1}$ 为它与 $D_i$ 的交。$D_{i+1}$ 是 $D_i$ 的闭面，维数严格下降；上面的非负积分论证逐步给出 $\mathbf f\in D_{i+1}$ 几乎处处。有限步后抵达 $\mathbf c$ 在其相对内部的一个面 $D_m$。任何含 $\mathbf c$ 的 $D$ 的面必含 $D_m$，因为对 $y\in D_m\setminus\{\mathbf c\}$，可把 $[y,\mathbf c]$ 在 $D_m$ 内稍过 $\mathbf c$ 延长，而面包含以 $\mathbf c$ 为内点之线段的两端。又因面的传递性，$D_m$ 自己是 $D$ 的面，故 $D_m=A$。

---
