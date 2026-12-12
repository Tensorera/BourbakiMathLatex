## 题面

¶ 用习题 13 的记号，给 $\mathfrak{F}(\mathbf{X})$ 和 $\mathfrak{R}(\mathbf{X})$ 赋以 $\mathfrak{C}_{\Theta}$（$\mathfrak{P}_{0}(\mathbf{X})$ 上的拓扑）所诱导的拓扑（§ 8，习题 12）。a) 证明：若 X 是拟紧的，则 $\mathfrak{F}(\mathbf{X})$ 也是。（对 X 的每个开集 U，设 $c(\mathrm{U})$[相应地 $m(\mathrm{U})$]为 X 中所有满足 $\mathrm{M} \subset \mathrm{U}$（相应地 $\mathrm{M} \cap \mathrm{U} \neq \emptyset$）的闭子集 M 所成之集；诸 $c(\mathrm{U})$ 与 $m(\mathrm{U})$ 构成 $\mathfrak{C}_{\Theta}$ 的一个子基。然后利用习题 1）。

b) 设 X 是可达的，并设 $X'$ 是 X 在映射 $x \to \{x\}$（X 到 $\mathfrak{F}(X)$ 中的映射）下的像。设 H 为 $\mathfrak{F}(X)$ 的一个包含 $X'$ 的子空间。证明：若 H 是拟紧的，则 X 也是。[若 $(\mathrm{U}_{\alpha})$ 是 X 的一个开覆盖，则注意：若用 $B_{\alpha}$ 表示所有 $M \in \mathfrak{F}(X)$ 中满足 $M \cap U_{\alpha} \neq \emptyset$ 者所成之集，则 $\{\mathfrak{B}_{\alpha}\}$ 是 $\mathfrak{F}(X)]$ 的一个开覆盖。

c) 证明：若 X 是局部紧的，则 $\mathfrak{K}(\mathbf{X})$ 在 $\mathfrak{F}(\mathbf{X})$ 中是开的（利用 § 7 命题 10）。

d) 设 X 是可达的。证明：$\mathcal{R}(X)$ 是豪斯多夫的（相应地，正则的、紧的、局部紧的）当且仅当 X 如此。[对前两个断言，利用 § 8 习题 12 与 § 9 习题 3；对后两个断言，利用 a)、b) 及习题 12]。

## 解答

本题沿习题 12 的记号，$\mathfrak K(X)$ 为非空拟紧子集族，$\mathfrak F(X)$ 为非空闭子集族。记两种 Vietoris 子基为 $\Box U,\Diamond U$。

**(a)** 假设子基开覆盖 $(\Box U_i),(\Diamond V_j)$ 无有限子覆盖，置 $C=X\setminus\bigcup_jV_j$。若 $C=\varnothing$，由 $X$ 拟紧可取有限 $V_j$ 覆盖 $X$，相应 $\Diamond V_j$ 就覆盖超空间。若 $C\subset U_i$ 对某个 $i$ 成立，则 $U_i$ 和 $V_j$ 覆盖 $X$，有限多个足够。任何闭子集要么遇所取某个 $V_j$，要么包含于 $U_i$，又得有限子覆盖。故 $C$ 非空且不包含于任何 $U_i$，并避开所有 $V_j$，与超空间被覆盖矛盾。由习题 1，它拟紧。

**(b)** 每个 $X$ 的开覆盖 $(U_\alpha)$ 给 $H$ 的开覆盖 $(\Diamond U_\alpha\cap H)$。有限子覆盖若存在，必须覆盖各单点，故相应的有限 $U_\alpha$ 覆盖 $X$。

**(c)** 在局部紧 Hausdorff 空间中，每个 $M\in\mathfrak K(X)$ 都是闭集，且有开邻域 $U$ 的闭包紧（有限合并点的相对紧邻域）。$\Box U\cap\mathfrak F(X)$ 中的闭集全含于这个紧闭包，故属于 $\mathfrak K(X)$，这证明开性。

**(d)** $T_1$ 时单点映射给 $X$ 在 $\mathfrak K(X)$ 的拓扑嵌入。若 $X$ Hausdorff，设紧子集 $A,B$ 不同，取 $x\in A\setminus B$（或交换）；由习题 3(a) 分离 $\{x\}$ 与 $B$，以 $\Diamond U,\Box V$ 分离 $A,B$。若 $X$ 正则，给基本邻域 $\Box U\cap\bigcap_i\Diamond V_i$ 含 $A$，用紧性和正则性选开 $U'$ 含 $A$ 且 $\overline{U'}\subset U$，并选 $x_i\in A\cap V_i$ 与开集 $V'_i$ 含 $x_i$ 且 $\overline{V'_i}\subset V_i$。较小基本邻域的闭包包含于要求“子集含于 $\overline{U'}$、同时遇各 $\overline{V'_i}$”的闭集（分别由 $\Diamond$、$\Box$ 检验），故包含于原邻域。这给正则性，反向由嵌入的遗传性。紧情形，若 $X$ 紧，则 $\mathfrak K(X)=\mathfrak F(X)$，由 (a) 及 Hausdorff 性结论即紧；反向由 (b) 及 Hausdorff 性的遗传性。

若 $X$ 局部紧，给 $A$ 选 $U$ 如 (c)。紧空间 $\mathfrak K(\overline U)$ 是 $\mathfrak K(X)$ 的同胚嵌入子空间（§3 习题 10 用于两拓扑），并含邻域 $\Box U$，故超空间局部紧。反过来若超空间局部紧，首先 $X$ Hausdorff，且单点像为闭子空间：含两点的紧集可用两不交开集的 $\Diamond$ 条件给不含单点的开邻域。闭子空间继承局部紧性，故 $X$ 局部紧。

---
