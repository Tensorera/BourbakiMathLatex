## 题面

**第 1 题** ¶

(a) 设 L 为域，T 为不定元；在形式幂级数域 L((T)) 中，考察级数

$$
s = c _ {0} + c _ {1} \mathrm{T} ^ {1!} + c _ {2} \mathrm{T} ^ {2!} + \dots + c _ {n} \mathrm{T} ^ {n!} + \dots
$$

其中 $c_{i} \in L$ 均 $\neq 0$。证明 s 在 $\mathrm{L}(\mathrm{T})$ 上超越；$\mathrm{L}((\mathrm{T}))$ 是其扩域。（反证，假设存在关系 $a_{0}(\mathrm{T}) + a_{1}(\mathrm{T})s + \cdots + a_{q}(\mathrm{T})s^{q} = 0$，其中 $a_{i}(\mathrm{T})$ 是 $\mathrm{L}(\mathrm{T})$ 中的多项式且 $a_{q} \neq 0$；构造下述元素所满足的方程

$$
s ^ {\prime} = s - c _ {0} - c _ {1} \mathrm{T} ^ {1!} - \dots - c _ {n - 1} \mathrm{T} ^ {(n - 1)!}
$$

并证明当 $n$ 足够大时，其常数项是次数 $< n!$ 的多项式，从而矛盾。）

**(b)** 设 $k$ 为域，$\mathbf{X}, \mathbf{Y}, \mathbf{Z}$、$\mathrm{T}$ 为四个不定元，$\mathbf{K} = k(\mathbf{X}, \mathbf{Y}, \mathbf{Z})$，$\mathbf{E}$ 为 $k(\mathbf{X})$ 的代数闭包；在 $\mathbf{E}$ 中，对所有 $n$，令 $x_{n}$ 表示满足 $x_{n}^{n} = \mathbf{X}$ 的元素。在形式幂级数域 $\mathrm{E}((\mathrm{T}))$ 中，考察元素

$$
s = x _ {1} \mathrm{T} + x _ {2} \mathrm{T} ^ {2!} + \dots + x _ {n} \mathrm{T} ^ {n!} + \dots
$$

由 (a)，元素 $s$ 和 $\mathbf{T}$ 在 $\mathbf{E}$ 上代数独立。考察同态 $f\colon \mathbf{K} \to \mathbf{E}((\mathbf{T}))$，满足 $f(\mathbf{X}) = \mathbf{X}, f(\mathbf{Y}) = \mathbf{T}, f(\mathbf{Z}) = s$。若 $v$ 是 $\mathbf{E}((\mathbf{T}))$ 上由形式幂级数的阶定义的离散赋值（第 3 节例 3），则 $v \circ f$ 是 $\mathbf{K}$ 上的离散赋值；证明 $v \circ f$ 的剩余域是子域 $k(x_1, x_2, \ldots, x_n, \ldots)$，它属于 $\mathbf{E}$，因而在 $k$ 上是无限的。

## 解答

---
