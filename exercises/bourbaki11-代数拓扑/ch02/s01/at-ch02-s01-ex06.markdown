## 题面

**a)** 设 $(M_s)_{s\in\operatorname{Som}(Q)}$ 是一族 $k$-模，$(u_f)_{f\in\operatorname{Fl}(Q)}$ 是一个族，其中对每个 $f\in\operatorname{Fl}(Q)$，$u_f$ 是从 $M_{o(f)}$ 到 $M_{t(f)}$ 的线性映射。设 M 是族 $(M_s)$ 的直和；对 $s\in S$，用 $j_s$ 表示 $M_s$ 到 M 中的典范单射，用 $p_s$ 表示 M 到 $M_s$ 上的典范投影。证明在 M 上存在唯一的 $A_Q$-模结构，使得有 $(x_s)_M = j_s \circ p_s$ 且 $(x_f)_M = j_{t(f)} \circ u_f \circ p_{o(f)}$（对所有 $s \in \operatorname{Som}(Q)$ 及每个 $f \in \operatorname{Fl}(Q)$）。

反之，每个 $A_{Q}$-模都具有此形式。

**b)** 若 $\Lambda$ 是一个 $k$-模且 $s \in \operatorname{Som}(\mathbf{Q})$，用 $\Lambda(s)$ 表示如下的 $\mathrm{A}_{\mathrm{Q}}$-模：它与族 $(\mathrm{M}_i)_{i \in \operatorname{Som}(\mathbf{Q})}$（一个 $k$-模族，由 $\mathrm{M}_i = \Lambda$（若 $i = s$）、否则 $\mathrm{M}_i = 0$ 给出）以及线性映射族 $(u_f)_{f \in \operatorname{Fl}(\mathbf{Q})}$（其中 $u_f = 0$ 对一切 $f \in \operatorname{Fl}(\mathbf{Q})$）相伴。

设 $\Lambda$ 与 $\Lambda'$ 是非零 $k$-模。设 $s$ 与 $s'$ 是 Q 的顶点。证明 $\Lambda(s)$ 同构于 $\Lambda'(s')$ 当且仅当 $\Lambda$ 与 $\Lambda'$ 作为 $k$-模同构且 $s = s'$。

**c)** 若 $\Lambda$ 是一个单 $k$-模，则 $\Lambda(s)$ 都是单 $\mathrm{A}_{\mathrm{Q}}$-模（对每个顶点 $s$）。

**d)** 进一步假设 Q 中每个圈的长为零。证明每个单 $A_Q$-模都具有形式 $\Lambda(s)$，其中 $\Lambda$ 是一个单 $k$-模而 s 是 Q 的一个顶点。

## 解答

沿用习题 4 说明的标准道路代数；无限顶点时右模按局部单位约定，即每个向量由某个有限顶点和固定。若使用题面逐字的代数，(a) 所构造的模仍满足它的较弱关系，但逆向已在单顶点无箭例中失败（可让顶点元在非零模上作用为零）。

**a)** 在 $M=\bigoplus_sM_s$，零长道路在相应分量作投影；一条从 $s$ 到 $t$ 的道路按次序复合其中各箭的 $u_f$，在 $M_s$ 上给到 $M_t$ 的映射，在其他分量上取零。可合成道路的逐次作用等于拼接作用，在不合成时作用为零，故得右模。它由各生成元唯一确定。反之正交顶点及局部单位给 $M=\bigoplus_s Mx_s$，右乘 $x_f$ 从源分量到目标分量，恢复题设资料。

**b)** 同构必须保持各顶点分量。对两个非零模，这迫使顶点相同，再等价于唯一非零分量的 $k$-模同构。

**c)** $\Lambda(s)$ 的子模正是 $\Lambda$ 的 $k$-子模，故单性等价。

**d)** 设 $M$ 单，取非零 $m\in M_s$。若 $mx_f\ne0$ 对某条从 $s$ 到 $t$ 的箭成立，则 $mx_f$ 也生成 $M$，所以可用从 $t$ 到 $s$ 的道路将它送回非零的 $s$-分量。这会与 $f$ 拼成正长闭路，矛盾。因此所有箭作用皆零，顶点分量都是子模，单性使仅一个分量非零且为单 $k$-模。论证也适用于无穷顶点。

---
