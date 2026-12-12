## 题面

设 $(x_{i})$ 是豪斯多夫拓扑环 A 中的可和族，$s$ 为其和。则对每个 $a \in A$ ，族 $(ax_{i})$[相应地 $(x_{i}a)]$可和，且其和为 as（相应地，sa）。若 $(x_{\lambda})$ 与 $(y_{\mu})$ 是 A 中两个可和族，且族 $(x_{\lambda}y_{\mu})$ 可和，则 $\sum_{\lambda,\mu} x_{\lambda} y_{\mu} = \left( \sum_{\lambda} x_{\lambda} \right) \left( \sum_{\mu} y_{\mu} \right)$ 。此外，若 A 完备且诸 $x_{\lambda}$ 之一是可逆元，则族 $(x_{\lambda}y_{\mu})$ 的可和性蕴含 $(y_{\mu})$ 的可和性。

## 解答

固定元素的左乘与右乘都是连续加法同态，对有限部分和取极限即得第一问。

有限矩形 \(F\times H\) 在乘积指标集的所有有限子集中共尾。它对应的部分和等于
\[
 \sum_{(\lambda,\mu)\in F\times H}x_\lambda y_\mu
 =\left(\sum_{\lambda\in F}x_\lambda\right)
  \left(\sum_{\mu\in H}y_\mu\right).
\]
由乘法连续性，右侧的极限是题给的乘积。若乘积族已知可求和，共尾性给出该族的和。

最后取可逆的 \(x_{\lambda_0}\)。可求和族的任一子族满足有限部分和的柯西判据，故在完备环中可求和。应用于子族 \((x_{\lambda_0}y_\mu)_\mu\)，再将其左乘 \(x_{\lambda_0}^{-1}\)，便得到 \((y_\mu)\) 可求和。

---
