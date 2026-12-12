## 题面

\* 找出以下论证中的错误：设 $\mathbf{N}$ 表示自然数集，并令 $\mathbf{A}$ 表示所有整数 $n > 2$ 的集合，其中存在三个严格正整数 $x, y, z$ 使得 $x^n + y^n = z^n$ 。则集合 $\mathbf{A}$ 非空（换言之，“费马大定理”是假的）。因为设 $\mathbf{B} = \{\mathbf{A}\}$ 并且 $\mathbf{C} = \{\mathbf{N}\}$ ; $\mathbf{B}$ 并且 $\mathbf{C}$ 是由单个元素组成的集合，因此存在双射 $f$ 的 $\mathbf{B}$ 到上 $\mathbf{C}$ 我们有 $f(\mathbf{A}) = \mathbf{N}$ ；若 $\mathbf{A}$ 若为空，则应有 $\mathbf{N} = f(\phi) = \phi$ ，这是荒谬的。*

## 解答

错误在于把 $f$ 在一个元素上的值同一个子集的像混在一起。即使 $A=\varnothing$，定义域仍是非空的单点集 $\{\varnothing\}$，而 $f(\varnothing)=\mathbb N$ 恰是这一个元素的值。恒为 $\varnothing$ 的是子集 $\varnothing\subset\{\varnothing\}$ 的像 $f\langle\varnothing\rangle$，其中没有任何元素可取值。原论证把 $f(\varnothing)$ 换成了 $f\langle\varnothing\rangle$。

---
