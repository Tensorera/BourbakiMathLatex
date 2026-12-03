## 题面

设 $n$ 为一个整数 $\geqslant 1$ 。证明 $\mathrm{dh}(\mathbf{M}_n(\mathbf{A})) = \mathrm{dh}(\mathbf{A})$ （参见 VIII，§ 4）。

## 解答

置 $R=\mathbf M_n(A)$、$e=E_{11}$，则 $eRe\simeq A$。函子 $N\mapsto eN$ 与 $M\mapsto Re\otimes_A M$ 互为逆等价。具体而言，$Re\otimes_A eN\to N$ 的乘法映射以 $x\mapsto\sum_i E_{i1}\otimes E_{1i}x$ 为逆，而限制到 $e$ 后 $Re\otimes_A M$ 成为 $A\otimes_A M$。正合等价在两个方向都保持投射性，故相应模的投射维数相同。对全体模取上确界即得结论。

---
