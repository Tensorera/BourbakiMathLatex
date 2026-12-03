## 题面

设 I 和 J 是两个有限集合， $I_{0} = I \cup \{\alpha\}$ , $J_{0} = J \cup \{\beta\}$ ，其中 $\alpha$ 与 $\beta$ 分别是不属于 I 与 J 的元素，并设 $I_{0}$ 与 $J_{0}$ 不相交。设 E 是交换域 K 上有限秩的向量空间，z 是 $\mathbf{T}_{J}^{\mathrm{I}}(\mathbf{E})$ 的一个元素。对所有 $i \in I$ ，设 $W_{i}'$ 是 $E^{*}$ 的由元素 $x^{*} \in E^{*}$ （满足 $c_{\beta}^{i}(z \otimes x^{*}) = 0$ ）组成的子空间（$c_{\beta}^{i}$ 是指标 $i \in I$ 与指标 $\beta \in J_{0}$ 在 $\mathbf{T}_{J_{0}}^{\mathrm{I}}(\mathbf{E})$ 中的缩并），并设 $V_{i}$ 是 E 中与 $W_{i}'$ 正交的子空间。对所有 $j \in J$ ，设 $W_{j}$ 是 E 的由元素 $x \in E$ （满足 $c_{j}^{\alpha}(z \otimes x) = 0$ ）组成的子空间（$c_{j}^{\alpha}$ 是指标 $\alpha \in I_{0}$ 与指标 $j \in J$ 在 $T_{J}^{I_{0}}(E)$ 中的缩并），并设 $V_{j}'$ 是 $E^{*}$ 中与 $W_{j}$ 正交的子空间。证明 z 属于张量积 $\left(\bigotimes_{i \in I} V_{i}\right) \otimes \left(\bigotimes_{j \in J} V_{j}'\right)$ ，它典范地等同于 $T_{J}^{I}(E)$ 的一个子空间。此外，若 $(\mathbf{U}_{i})_{i \in I}$ 是 E 的一族子空间， $(\mathbf{U}_{j}')_{j \in J}$ 是 $E^{*}$ 的一族子空间，使得 z 属于张量积 $\left(\bigotimes_{i \in I} U_{i}\right) \otimes \left(\bigotimes_{j \in J} U_{j}'\right)$ ，它典范地等同于 $T_{J}^{I}(E)$ 的一个子空间，则 $V_{i} \subset U_{i}$ 且 $V_{j}' \subset U_{j}'$ 对所有 $i \in I$ 和 $j \in J$ 成立（参见 II，§7，第 8 号，命题 17）。

## 解答

对任一指定因子 $U$，把其余因子的张量积记作 $B$。$z\in U\otimes B$ 给出线性映射 $U^*\to B$，即在该因子求值。选 $B$ 的一组基，把 $z$ 写为 $\sum_b u_b\otimes b$。此映射的核恰为各 $u_b$ 张成空间的正交补，故该核的正交补就是 $\langle u_b\rangle$。于 $U=E^*$ 时，使用有限维的识别 $U^*=E$。因此题中指定的各 $V_i,V'_j$ 正是每个因子所需的最小子空间。

分别在各因子中选一组从此最小子空间的基延伸出的基。因为 $z$ 对每个给定因子都落在该最小子空间与其余因子的张量积中，在张量基展开时，凡有任一坐标越过相应子空间的基，系数必为零。所以 $z$ 同时落在题述的小张量积。若它落在用 $U_i,U'_j$ 定义的张量积中，则固定一个因子并在其他因子展开，所有 $u_b$ 都留在指定的子空间，说明各 $V_i,V'_j$ 包含于相应的 $U_i,U'_j$。

---
