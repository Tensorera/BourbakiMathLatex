## 题面

设 $(\mathrm{Q}_{i})_{i\in\mathrm{I}}$ 是一族箭图。用 S 表示族 $(\mathrm{Som}(\mathrm{Q}_{i}))$ 的和集，用 F 表示族 $(\mathrm{Fl}(\mathrm{Q}_{i}))$ 的和集，并用 o 与 t 表示由诸箭图 $Q_{i}$ 的起点映射与终点映射诱导的从 F 到 S 的映射。

**a)** 证明 $\mathrm{Q} = (\mathrm{S}, \mathrm{F}, o, t)$ 是一个箭图。称它为族 $(\mathrm{Q}_{i})$ 的和箭图。

**b)** 对 $i \in I$，存在唯一的箭图态射 $j_{i}$（由 $Q_{i}$ 到 Q），使得映射 $\operatorname{Som}(j_{i})$ 是从 $\operatorname{Som}(Q_{i})$ 到 S 中的典范映射，且映射 $\operatorname{Fl}(j_{i})$ 是从 $\operatorname{Fl}(Q_{i})$ 到 S 中的典范映射。

**c)** 设 K 是一个箭图，且对每个 $i \in I$，设 $\varphi_{i}$ 是从 $Q_{i}$ 到 K 的箭图态射。证明存在唯一的从 Q 到 K 的箭图态射 $\varphi$，使得 $\varphi \circ j_{i} = \varphi_{i}$ 对所有 $i \in I$ 成立。

## 解答

**a)** 将和集元素写成 $(i,s)$、$(i,e)$，并定义 $o(i,e)=(i,o_i(e))$、$t(i,e)=(i,t_i(e))$，即得到箭图。

**b)** 典范包含在顶点上取 $s\mapsto(i,s)$，在箭上取 $e\mapsto(i,e)$。后一个映射的值域应为箭集 $F$。两个分量与端点映射交换，且它们唯一指定一个态射。

**c)** 在每个分量分别用 $\varphi_i$ 定义顶点映射和箭映射，由和集的泛性质，拼成的两个映射唯一。与端点映射交换的等式可逐分量检验，所以得到唯一的箭图态射。

---
