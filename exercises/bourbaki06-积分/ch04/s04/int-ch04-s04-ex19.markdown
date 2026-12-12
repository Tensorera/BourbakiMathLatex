## 题面

在 $\mathcal{C}(\mathrm{X};\mathbf{C})$ 上赋以紧收敛拓扑，在 $\mathcal{C}'(\mathrm{X};\mathbf{C})$ 上赋以 $\mathcal{C}(\mathrm{X};\mathbf{C})$ 的紧子集上一致收敛拓扑。设 $\mathfrak{S}$ 是 $\mathcal{C}(\mathrm{X};\mathbf{C})$ 的紧子集所成之集；试证：双线性映射 $(g,\mu)\mapsto g\cdot \mu$（从 $\mathcal{C}(\mathrm{X};\mathbf{C})\times \mathcal{C}'(\mathrm{X};\mathbf{C})$ 到 $\mathcal{C}'(\mathrm{X};\mathbf{C})$ 中）是 $\mathfrak{S}$ -亚连续的。设 $\mathcal{T}$ 是 $\mathcal{C}'(\mathrm{X};\mathbf{C})$ 的有界子集所成之集；试证：若 X 是仿紧的，则前面的双线性映射也是 $\mathcal{T}$ -亚连续的；当不再假设 X 是仿紧时（习题 17），后一性质还成立吗？

## 解答

记 $p_D(\mu)=\sup_{f\in D}|\mu(f)|$，其中 $D$ 跑遍 $C_k(X)$ 的紧集。$C_k(X)$ 的点乘联合连续，因为在每个紧集上有上确界范数乘积估计。若 $H,D$ 都为紧函数集，则 $HD=\{gf:g\in H,f\in D\}$ 紧，且对 $g\in H$，
\[
p_D(g\mu)\le p_{HD}(\mu).
\]
这给出在紧函数族上一致的第二变量连续性。对固定测度 $\mu$，若其支集在紧集 $K$ 内，则
\[
p_D(g\mu)\le \|\mu\|\sup_K|g|\ \sup_{f\in D}\sup_K|f|,
\]
得到第一变量连续性。因此有 $\mathfrak S$-亚连续性。

若 $X$ 仿紧，对任一有界测度族，习题 18 b) 给共同紧支集 $K$ 与统一的 $\|\mu\|$ 界，故上式同时给第一变量在该测度族上的一致连续性，即 $\mathcal T$-亚连续性。缺少仿紧性时，用习题 17 的 $X$ 与有界族 $\{\varepsilon_x:x\in X\}$。取输出测试紧集 $D=\{1\}$，则 $p_D(g\varepsilon_x)=|g(x)|$。任何 $C_k(X)$ 的零邻域只限制某个紧集上的上确界，不能控制其外任意一点处的值（可以取在那里非零而在该紧集上为零的紧支集峰函数，再乘任意常数）。所以对这测度族的第一变量一致连续性失败。

---
