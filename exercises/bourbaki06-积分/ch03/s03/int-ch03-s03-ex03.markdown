## 题面

**a)** 设 E 是拟完备的 Hausdorff 局部凸空间。试证：当 $\mathcal{M}(\mathrm{X};\mathbf{C})$ 赋以拟强拓扑（§1，习题 8）（相应地，严格紧收敛拓扑）时，映射 $(\mathbf{f},\mu)\mapsto\int\mathbf{f}d\mu$ 是 $(\mathfrak{S},\mathfrak{T})$ -亚连续的，其中 $\mathfrak{T}$ 是 $\mathcal{M}(\mathrm{X};\mathbf{C})$ 的淡有界子集所成之集，$\mathfrak{S}$ 是 $\mathcal{K}(\mathrm{X};\mathrm{E})$ 中含于 $\mathcal{K}(\mathrm{X},\mathrm{K};\mathrm{E})$ （K 为适当的紧集）的有界（相应地，紧）子集所成之集。

**b)** 对每个紧子集 $\mathbf{K}$ ⊂ $\mathbf{X}$ ，映射 $(\mathbf{f},\mu)\mapsto \int \mathbf{f}d\mu$ 在 $\mathcal{H}(\mathrm{X},\mathrm{K};\mathrm{E})\times \mathcal{M}(\mathrm{X};\mathbf{C})$ 上连续（当 $\mathcal{M}(\mathrm{X};\mathbf{C})$ 赋以拟强拓扑时），且在 $\mathcal{H}(\mathrm{X},\mathrm{K};\mathrm{E})\times \mathcal{M}_{+}(\mathrm{X})$ 上连续（当 $\mathcal{M}_{+}(\mathrm{X})$ 赋以淡拓扑时）。

## 解答

**(a)** 对 $E$ 的连续半范数 $p$，由 Hahn–Banach，
$p(\int f\,d\mu)=\sup_{|\ell|\le p}|\mu(\ell\circ f)|$。
给定共同紧支集 $K$，取 $0\le\chi\in C_c(X)$、$\chi=1$ 于 $K$，可估为 $|\mu|(\chi)\sup_K p(f)$。淡有界测度族对 $|\mu|(\chi)$ 有共界（§1 习题 8、11 的阶段一致有界性），故沿 $\mathfrak T$ 的亚连续成立。对一个在阶段 $K$ 中有界的 $S$，上述所有 $\ell\circ f$ 共同有界且仍支撑于 $K$，所以拟强拓扑给沿 $S$ 的亚连续。若 $S$ 紧，则该标量化族在 $K$ 上等度连续且逐点有界：$S$ 的有限 $\sup_Kp$-网与每个网元的连续性给共同模。由 Ascoli，该族包于一个严格紧标量测试集，故严格紧收敛也给沿 $S$ 的控制。单点测试已包括在内，或用正文命题 8、9，得到分别连续。

**(b)** 对差写成 $\int(f-f_0)\,d\mu+\int f_0\,d(\mu-\mu_0)$。拟强情形第一项由 $|\mu|(\chi)\sup_Kp(f-f_0)$ 控制，且第一因子局部有界，第二项分别连续。正测度淡拓扑情形，$\mu(\chi)=|\mu|(\chi)$ 局部有界（§1 习题 10），第二项由固定 $f_0$ 的严格紧测试控制，严格紧拓扑在正锥上等同于淡拓扑。故两情形均联合连续。

---
