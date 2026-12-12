## 题面

设 X 是拓扑空间，Y 是一致空间，H 是 $\mathcal{C}(\mathbf{X};\mathbf{Y})$ 的一个等度连续子集，$\Phi$ 是 H 上的一个滤子。证明 $x\in X$ 中使 $\Phi(x)$ 是 Y 上的柯西滤子基的那些 x 全体所成之集在 X 中是闭的。

## 解答

令 \(A\) 为题述点集，取 \(x_0\in\overline A\)。给定伴随 \(V\)，取对称 \(W^3\subset V\)。由等度连续性，取 \(x_0\) 邻域 \(U\)，使 \((u(x),u(x_0))\in W\) 对 \(u\in H,x\in U\) 成立。选 \(a\in A\cap U\)。因为 \(\Phi(a)\) 柯西，可找 \(M\in\Phi\) 使 \(u(a),v(a)\) 对所有 \(u,v\in M\) 都为 \(W\)-近。由
\[
 u(x_0),\quad u(a),\quad v(a),\quad v(x_0)
\]
这三段，得 \(M(x_0)\times M(x_0)\subset V\)。故 \(\Phi(x_0)\) 柯西，\(A\) 闭。

---
