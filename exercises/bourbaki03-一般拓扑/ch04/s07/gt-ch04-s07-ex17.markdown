## 题面

若 $u_{mn} = \mathbf{i} / (m^2 - n^2)$ （对 $m \neq n$ ）且 $u_{mm} = 0$ ，试证

$$
\sum_ {m = 1} ^ {\infty} \left(\sum_ {n = 1} ^ {\infty} u _ {m n}\right) = - \sum_ {n = 1} ^ {\infty} \left(\sum_ {m = 1} ^ {\infty} u _ {m n}\right) \neq 0.
$$

（用习题 8。）

## 解答

每个固定行按第 8 题绝对收敛，和等于 $-3/(4m^2)$。因 $u_{mn}=-u_{nm}$，每个固定列也绝对收敛，和为 $3/(4n^2)$。故两个迭代和分别为 $-\tfrac34\sum_{m\ge1}m^{-2}$ 和 $+\tfrac34\sum_{n\ge1}n^{-2}$，互为相反数且非零。

---
