## 题面

¶ 设 X 为局部紧空间，Y 为任一拓扑空间。a) 证明下列四个命题等价：

$\alpha)$ (G, X, Y) 是 X 与 Y 之间的逆紧对应。

$\beta)$ 对每个豪斯多夫空间 $\mathbf{X}'$（把 $\mathbf{X}$ 作为子空间包含），$\mathbf{G}$ 在 $\mathbf{X}' \times \mathbf{Y}$ 中是闭的。

$\gamma)$ G 在 $\mathbf{X} \times \mathbf{Y}$ 中是闭的，且对每个 $y \in \mathbf{Y}$，存在邻域 $\mathbf{V}$（$y$ 在 $\mathbf{Y}$ 中的）与紧子集 $\mathbf{K}$（$\mathbf{X}$ 的），使得 $(\mathbf{X} - \mathbf{K}) \times \mathbf{V}$ 不与 $\mathbf{G}$ 相交。

δ) 存在紧空间 $X'$（把 X 作为子空间包含），使得 G 在 $X' \times Y$ 中是闭的。

[为证 $\alpha) \Longrightarrow \beta)$，利用习题 12 $a)$ 与 $c)$。为证 $\delta) \Longrightarrow \alpha)$，利用第 1 目命题 2 与第 2 目定理 1 的推论 5。]

b) 证明：若 $(\mathbf{G},\mathbf{X},\mathbf{Y})$ 是逆紧的，则：

$\zeta)$ 对每个紧子集 $\mathbf{L}$（$\mathbf{Y}$ 的），$\overline{\mathbf{G}}(\mathbf{L})$ 是紧集。

再证明：若 Y 是局部紧的，且 G 在 $X \times Y$ 中是闭的并满足 $\zeta$，则 (G, X, Y) 是逆紧的。[利用 $\alpha$ 与 $\gamma$ 的等价性。]当 Y 是豪斯多夫但非局部紧的空间时，后一断言不再成立（习题 4）。

## 解答

**(a)** 从 $\alpha$ 到 $\beta$，对任一 Hausdorff 扩张 $X'$, 视 $X\hookrightarrow X'$ 的反向图为从 $X'$ 到 $X$ 的对应。其图是连续映射 $(x',x)\mapsto(x',x)$（第二分量经包含）下 $X'$ 对角线的逆像，故闭。与 $G$ 复合就是同一图作为 $X'\times Y$ 的子集，习题 12(a) 给闭性。由局部紧性可取 $X$ 的一个单点紧化（若已紧可取自身），故 $\beta$ 蕴含 $\delta$。由 $\delta$，图为 $X'\times Y$ 的闭子空间，限制第二投影是闭嵌入与逆紧投影的复合，故得 $\alpha$。

从 $\alpha$ 也得 $G$ 在 $X\times Y$ 闭（习题 12(c)）。对 $y$，纤维 $G^{-1}(y)$ 拟紧，故在局部紧 $X$ 中有一个紧邻域 $K$（有限合并点的紧邻域；若纤维为空取空集）。习题 11(b) 给某 $y$ 的邻域 $V$，使 $G^{-1}(V)\subset K$，即 $\gamma$。若 $\gamma$ 成立，在单点紧化中 $G$ 已在旧开部分闭；在每个 $(\omega,y)$ 处，$(X'\setminus K)\times V$ 可取开邻域并避开 $G$，故在整个积内闭，得 $\delta$。

**(b)** 对紧 $L\subset Y$，$\operatorname{pr}_2^{-1}(L)$ 在图中拟紧（逆紧映射保拟紧逆像）。其第一投影是 $\overline G(L)$，在 Hausdorff 的 $X$ 中拟紧即紧。若 $Y$ 局部紧且 $\zeta$ 成立，给任一 $y$ 的紧邻域 $L$，取 $K=\overline G(L)$ 和一个含 $y$ 且在 $L$ 中的开集 $V$，得 $\gamma$，由 (a) 即逆紧。若 $Y$ 仅 Hausdorff，习题 4 的连续恒等映射给反例：定义域离散（局部紧），图闭且紧集逆像紧，映射却非逆紧，故图对应非逆紧。

---
