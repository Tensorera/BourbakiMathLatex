## 题面

**a)** 设 E 是一个 Hausdorff 局部凸空间，L 是 E 的一个有限余维数的子空间，T 是 L 中的一个桶。证明：存在 E 中的一个桶 T'，使得 T' ∩ L = T（证明可以取 T' 为 T 在 E 中的闭包 T̅ 与一个有限维紧凸集之和）。

**b)** 设 E 是一个桶型空间，L 是 E 的一个子空间，它有一个具有可数基的补。证明 L 是桶型的（利用 $a$ ) 与习题 13, b)）。

\* **c)** 设 E 是一个 Hausdorff 局部凸空间；它的完备化 $\hat{\mathbf{E}}$ 可等同于一个桶型空间 F 的闭子空间，F 是一族 Fréchet 空间的乘积（II, 第 5 页, 命题 3 与 IV, 第 14 页, 推论）。设 $(e_{\alpha})_{\alpha \in \mathbf{A}}$ 是子空间 E 在 F 中的一个补的基，并设 $\mathrm{H}_{\alpha}$ 是 F 中由 E 与诸 $e_{\beta}$ （指标 $\beta \neq \alpha$ ）生成的超平面；由 $b$ )，$\mathrm{H}_{\alpha}$ 是桶型空间。对每个 $x \in \mathrm{E}$ ，令 $u(x)$ 为桶型空间 $\mathrm{G} = \prod_{\alpha \in \mathbf{A}} \mathrm{H}_{\alpha}$ （

$F^{A}$ 的子空间）中所有坐标都等于 x 的点；u 是从 E 到子空间 $\Delta \cap G$ 上的同构，其中 $\Delta$ 是 $F^{A}$ 中的对角线。证明 $u(E) = \Delta \cap G$ 在 G 中闭，从而每个 Hausdorff 局部凸空间都同构于一个 Hausdorff 桶型空间的闭子空间。*

## 解答

**a)** 令 $T_0=\overline T^{\,E}$，则 $T_0\cap L=T$。它的线性张成 $D$ 包含 $L$，因而有限余维。选 $D$ 的有限维代数补空间 $P$，在 $P$ 中取一个凸均衡紧单位球 $K$。$T'=T_0+K$ 由闭集加紧集而闭，显然凸且均衡。$T_0$ 吸收其张成 $D$，而 $K$ 吸收 $P$，所以 $T'$ 吸收 $E$。若 $x\in T'\cap L$，写 $x=t+k$，则 $k=x-t\in D\cap P=\{0\}$，故 $x\in T_0\cap L=T$。另一包含直接。

**b)** 用补空间的一组可数基 $(e_n)$ 令 $L_n=L+\operatorname{span}(e_1,\ldots,e_n)$。给定 $L$ 中桶 $T_0$，递归用 a) 选 $L_n$ 中桶 $T_n$，使 $T_n\cap L_{n-1}=T_{n-1}$。令 $U=\bigcup_nT_n$，则 $U\cap L_n=T_n$。由练习 13 b)，$U$ 是 $E$ 的零邻域。因此 $T_0=U\cap L$ 是 $L$ 的零邻域，证明 $L$ 桶型。有限补空间同理，用有限次延拓即可。

**c)** 依题述把 $E$ 嵌入 Fréchet 空间的积 $F$ 中，并把它理解为带诱导拓扑的子空间。$F$ 桶型，各 $H_\alpha$ 因 b) 也桶型，故 $G=\prod_\alpha H_\alpha$ 桶型。对角线 $\Delta$ 在 $F^A$ 中闭，因为 $F$ Hausdorff，它由各坐标相等的闭条件定义。一个点 $x\in F$ 的对角像属于 $G$ 恰好当 $x\in\bigcap_\alpha H_\alpha=E$，最后的等号由补空间基的每个系数都必须为零得到。所以 $u(E)=\Delta\cap G$ 在 $G$ 中闭。$u$ 连续，且选任一坐标投影给出到 $E$ 的逆映射，故是所求拓扑同构。若补空间为零，$E=F$ 已桶型，可直接取 $G=F$，或先把 $F$ 换成 $F\times\mathbf R$ 使指标非空。

---
