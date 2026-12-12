## 题面

**第 6 题**

设基域 $k$ 的特征为零。

除非另有明确说明，李代数均假定为有限维的。

假设 $k = \mathbf{R}$ 或 $\mathbf{C}$。令 $G$ 为李群 $\mathrm{Aut}_0(\mathfrak{g})$。证明元素 $a \in G$ 是正则元（按第VII章§4第2节的意义）当且仅当它满足习题5 a) 的条件。

## 解答

$\operatorname{Lie}(\operatorname{Aut}_0(\mathfrak g))=\operatorname{ad}\mathfrak g$，因为半单李代数的导子都是内导子。在 $\operatorname{ad}:\mathfrak g\overset\sim\to\operatorname{ad}\mathfrak g$ 下，群的 $\operatorname{Ad}(a)$ 对应于 $a$ 本身。故群论“正则”要求 $a-1$ 的广义零空间维数最小。对该内型群最小值正是 $\operatorname{rk}\mathfrak g$：下界可扩到代数闭域，用半单部分置入极大环面；上界可取 $\exp(tx)$，其中 $x$ 为 $\mathfrak g$ 的正则元、$t$ 为充分小的非零标量，避免非零 $\operatorname{ad}x$ 特征值的指数变为 $1$。于是群的条件就是习题 5(a)(iii)，与所列等价条件相同。

---
