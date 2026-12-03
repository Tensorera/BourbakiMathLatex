## 题面

**a)** 设 K 是紧空间，E = E(K) 是 R $^{K}$ 的由开集特征函数的线性组合所构成的子空间；把 E 等同于 C(K) 的双对偶的一个子空间。试证：对 σ(M(K),E) 的 Cauchy 序列对 σ(M(K),(M(K))') 收敛（利用第 V 章 §5 的命题 12 与习题 15）。由此推出：M(K) 的每个对拓扑 σ(M(K),E) 相对紧的子集 A，都对拓扑 σ(M(K),(M(K))') 相对紧。（利用习题 10 b)，化归到 K 可度量化的情形。应用第 V 章 §5 习题 13 证明 A 有界。注意在 A 上，淡拓扑 σ(M(K),C(K)) 与拓扑 σ(M(K), $\overline{E}$) 相同，其中 $\overline{E} \supset C(K)$ 是 E 在 M(K) 的强对偶中的闭包；由此并利用 C(K) 可分这一事实，推出 A 的点的每个序列都有对 σ(M(K),E) 的 Cauchy 子序列；最后援引 Eberlein 定理完成证明。）

**b)** 设 T 是局部紧空间，m 是 T 上取值于拟完备 Hausdorff 局部凸空间 F 的向量测度。假设对 T 的每个紧子集 K，$\int_{K} dm \in F$；试证：对 T 上每个有紧支集的有界 Borel 函数 f，有 $\int f dm \in F$，且在映射 $f \mapsto \int f dm$ 之下，支集含于 T 的紧子集 K 且范数 $\|f\| \leqslant 1$ 的 Borel 函数所成之集的像对 $\sigma(F, F')$ 相对紧（利用 a) 与习题 11，把它应用于 $u : f \mapsto \int f dm$，其中 f 取遍 T 的紧子集的特征函数的线性组合所成之集）。

**c)** 设 F 是拟完备的 Hausdorff 局部凸空间，m 是 T 上取值于 F 的向量测度，标量意义以 $\mu$ 为基；对每个 $z^{\prime} \in F^{\prime}$，记 $z^{\prime} \circ m = g_{z^{\prime}} \cdot \mu$。为使 b) 的条件成立，必要且充分的是：对 T 的每个紧子集 K、每个等度连续子集 $H^{\prime}$（$F^{\prime}$ 的）以及每个 $\varepsilon > 0$，存在 $\delta > 0$，使得关系式 $A \subset K$ 与 $\mu^{*}(A) \leqslant \delta$ 蕴含 $\int_{A}^{*}|g_{z^{\prime}}| d\mu \leqslant \varepsilon$，对每个 $z^{\prime} \in H^{\prime}$ 成立（用上面的习题 11 与第 V 章 §5 习题 15）；这时称 m 关于 $\mu$ 绝对连续（对 F 的原拓扑）。每个取值于半自反空间且标量意义以 $\mu$ 为基的向量测度都关于 $\mu$ 绝对连续（命题 3 的推论 2）。每个取值于 Banach 空间 $\mathbf{F}$ 的可优超向量测度 m 都关于 $|\mathbf{m}|$ 绝对连续（对 $\mathbf{F}$ 的原拓扑）。

## 解答

---
