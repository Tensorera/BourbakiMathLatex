## 题面

\* 设 $\Sigma$ 令结构的种，其具有一个主基集 A，以及作为辅助基集的集合 R，其一般结构由两个字母 (V, φ) 组成，并具有典型的刻画。

$$
\mathbf {V} \in \mathfrak {P} (\mathfrak {P} (\mathbf {A})) \quad \text { 且 } \quad \varphi \in \mathfrak {P} (\mathbf {R} \times \mathbf {A}),
$$

且其公理为（i）公理R\{V\} 关于拓扑结构的种类（§1，第4号，例3），（ii）关系“存在 $a>0$ 使得φ是区间（关于拓扑V）的连续单射映射的图 [0，a] 转换为A''。

如果 A， $A'$ 是两个集合，分别配备了结构 (V， $\varphi$ )，(V'， $\varphi'$ ) 的物种， $\Sigma$ ， $\sigma$ 到 A 的 $A'$ -态射被定义为映射 $f$ 的 $\mathbf{A}$ 进入。 $\mathbf{A}'$ 这些是连续的（关于拓扑 $\mathbf{V}, \mathbf{V}'$ ），并且其图形 $\mathbf{F}$ 是这样的 $\mathbf{F} \circ \varphi \subset \varphi'$ 。证明这一关于 $\sigma$ -态射的概念可以通过练习2中的程序来定义，并且存在一个乘积结构在两个集合的乘积上 $\mathbf{A}_1, \mathbf{A}_2$ 赋予任意物种结构的 $\Sigma$ 但给出一个例子，其中在第一投影下的直接像 $\mathbf{pr}_1$ ，乘积结构的 $\mathbf{A}_1 \times \mathbf{A}_2$ 不是给定的原始结构 $\mathbf{A}_1$ （取 $\mathbf{A}_1$ 为同胚于 $\mathbf{R}$ ). *

## 解答

拓扑部分对目标的开集用逆像，指定弧的图对源用 $\mathrm{id}_{\mathbb R}\times f$ 的直接像。为使用习题 2 的单一类型，取带符号类型
$S=\mathsf X\,(\mathsf P\mathsf X\,\mathbb R\,A)\,(\mathsf P^-\mathsf P^- A)$，
把结构编码为该类型的实现中的子集 $U=\{(J,W):J\subset\varphi,\ W\subset V\}$。这一编码可由两个投影的并集恢复原图及拓扑。两个坐标都协变；第二坐标把子族 $W\subset\mathfrak P(A)$ 送到 $\{Q\subset A':f^{-1}(Q)\in W\}$。取 $J=\varphi$、$W=V$，条件 $F_S(f)(U)\subset U'$ 给出弧图的直接像包含于目标弧图，且每个目标开集的逆像都是源开集。反过来，这两个条件对所有较小的 $J,W$ 也成立。

若两弧的定义域为 $[0,a_i]$，置 $c=\min(a_1,a_2)>0$。在通常的积拓扑上指定 $t\mapsto(\varphi_1(t),\varphi_2(t))$，$0\le t\le c$。它连续且单射，投影均保持弧。由任一对象出发的两个态射，其弧的定义域必须包含于这两个区间的交；诱导的到积的连续映射故保持指定弧。点对唯一给出积的泛性质。

取 $A_i=\mathbb R$、两弧分别为 $t\mapsto t$ 在 $[0,2]$、$[0,1]$ 上的限制。第一投影的最终拓扑是原拓扑，因为投影是开满射。其弧的最短可取定义域是 $[0,1]$：对任一目标，复合第一投影为态射恰当原映射连续且保持这段短弧。因此直接像结构在 $A_1$ 上指定短弧 $[0,1]$，与给定的 $[0,2]$ 不同。

---
