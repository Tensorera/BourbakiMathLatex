## 题面

设 $k$ 为一个域， $B = k[T]$ ，设 A 为子环 $k[T^2, T^3] \subset k[T]$ 。证明 A-模 $B$ 是无挠的，但不是平坦 A-模。

## 解答

$B$ 嵌入这个整环的分式域，故无挠。取 $I=(T^2,T^3)\subset A$，考虑 $T^3\otimes1-T^2\otimes T\in I\otimes_A B$。它在乘法映射 $I\otimes_A B\to B$ 下为零。它本身非零，因为模 $I$ 后在
$$
(I/I^2)\otimes_k (B/IB)
$$
中的像非零：两边分别以 $T^2,T^3$ 和 $1,T$ 的类为基。故张量不保持 $I\hookrightarrow A$ 的单射，$B$ 不平坦。

---
