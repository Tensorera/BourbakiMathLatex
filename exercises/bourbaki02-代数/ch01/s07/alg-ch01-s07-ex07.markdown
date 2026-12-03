## 题面

设 $\mathbf{M}_x$ 为在单元素集 $\{x\}$ 上构造的自由广群。(a) 对所有 $y \in \mathbf{M}_x$ ，证明存在唯一的自同态 $f_y$ （$\mathbf{M}_x$ 的），使得 $f_y(x) = y$ ；它是从 $\mathbf{M}_x$ 到子广群 $\mathbf{M}_y$ （由 $y$ 生成）上的同构（参见习题 6）。

(b) 若 $y, z \in \mathbf{M}_x$ ，记 $y \circ z = f_y(z)$ 。证明合成律 $(y, z) \mapsto y \circ z$ 使 $\mathbf{M}_x$ 成为一个以 $x$ 为单位元的幺半群，它同构于幺半群 $\operatorname{End}(\mathbf{M}_x)$ ——$\mathbf{M}_x$ 的自同态所组成的幺半群。

(c) 设 $\mathbf{N}$ 为 $\mathbf{M}_x$ 的异于 $\mathbf{M}_x$ 的单生成子广群组成的集合。一个元素 $y$ （属于 $\mathbf{M}_x$ ）称为本原的，如果 $\mathbf{M}_y$ 是 $\mathbf{N}$ 的一个极大元。证明 $xx, x(x(xx))$ 是本原的，而 $x, (xx)(xx)$ 不是。

(d) 设 $\mathbf{P}$ 为 $\mathbf{M}_x$ 的本原元组成的集合。证明，若 $y, z \in \mathbf{P}, y \neq z$ ，则 $\mathbf{M}_y \cap \mathbf{M}_z = \varnothing$ （利用习题 6）。

(e) 设 $\operatorname{Mo}(\mathbf{P})$ 为在 $\mathbf{P}$ 上构造的自由幺半群。若给 $\mathbf{M}_x$ 赋予 (b) 中定义的幺半群结构，则单射 $\mathbf{P} \to \mathbf{M}_x$ 可延拓为一个同态 $p: \operatorname{Mo}(\mathbf{P}) \to \mathbf{M}_x$ 。证明 $p$ 是一个同构。

（若 $z \in \mathbf{M}_x$ ，通过对 $l(z)$ 作归纳证明 $z \in \operatorname{Im}(p)$ 。另一方面，若 $y_1, \ldots, y_n, z_1, \ldots, z_m \in \mathbb{P}$ 满足 $p(y_1 \ldots y_n) = p(z_1 \ldots z_m)$ ，则 $\mathbf{M}_{y_1} \cap \mathbf{M}_{z_1} \neq \varnothing$ ，从而 $y_1 = z_1$ 且 $f_{y_1}(p(y_2 \ldots y_n)) = f_{y_1}(p(z_2 \ldots z_m))$ ；由此得 $p(y_2 \ldots y_n) = p(z_2 \ldots z_m)$ ，从而推出 $y_1 \ldots y_n = z_1 \ldots z_m$ （对 $\sup(n, m)$ 作归纳）。）

## 解答

**(a)** 自由泛性质给出唯一的 $f_y$。习题 6(b) 表明 $M_y$ 是在 $y$ 上构造的自由广群，所以 $x\mapsto y$ 所诱导的映射 $M_x\to M_y$ 是同构，且它就是 $f_y$ 的值域限制。

**(b)** $y\mapsto f_y$ 是双射，且 $(f_y\circ f_z)(x)=f_y(z)$，故 $f_y\circ f_z=f_{y\circ z}$。由函数复合的结合律和 $f_x=\operatorname{id}$ 得到所述幺半群同构。替换每片叶得到长度公式 $|y\circ z|=|y||z|$。

**(c)** 若 $M_y$ 严格包含于某个真单生成子广群 $M_v$，则 $y=v\circ w$，其中 $|v|,|w|\ge2$。因此 $xx$ 的长度 $2$ 排除这种包含。对于 $x(x(xx))$，长度是 $4$，唯一需要考虑 $|v|=|w|=2$。但此时两者都只能是 $xx$，而 $(xx)\circ(xx)=(xx)(xx)$，与 $x(x(xx))$ 不同。故这两个指定元素本原。$x$ 生成全广群，而 $(xx)(xx)$ 的广群严格包含于 $M_{xx}$，所以它们都不本原。

**(d)** 非空交集由习题 6(b) 将迫使一个子广群包含另一个。本原性使它们相等。若 $M_y=M_z$，相互生成给出 $|y|\le |z|$ 与 $|z|\le |y|$，从而 $y=z$，因为单生成广群中长度等于生成元长度的元素只有生成元本身。

**(e)** 对 $|z|$ 归纳。$x$ 是空字的像，而本原元是对应的一字母字的像。若 $z\ne x$ 且不本原，则存在严格包含 $M_z$ 的真单生成子广群 $M_y$，故 $z=y\circ w$，其中 $|y|,|w|\ge2$ 且两者均小于 $|z|$。由归纳，这两者都在像中，故 $z$ 在像中。

若两字具有相同的像，长度公式说明一字为空时另一字也为空。若二者非空，公共像同时属于首字母 $y$ 与 $z$ 生成的广群，所以由 (d) 首字母相同。由 (a) 消去 $f_y$，得到余字具有相同的像。继续归纳可知两字相同，证明了单射性。

---
