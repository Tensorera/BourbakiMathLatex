## 题面

\* 若 E 是一个格，证明

$$
\sup _ {j} \left(\inf _ {i} x _ {i j}\right) \leqslant \inf _ {i} \left(\sup _ {j} x _ {i j}\right)
$$

对于每一个有限的“双重”族 $(x_{ij})$ . *

## 解答

对任意 $i,j$，有 $\inf_{i'}x_{i'j}\le x_{ij}\le\sup_{j'}x_{ij'}$。先固定 $i$，对 $j$ 取上确界，得到 $\sup_j\inf_{i'}x_{i'j}\le\sup_{j'}x_{ij'}$；再对 $i$ 取下确界，即得所求。有限非空指标集时各确界均由格公理存在；若指标集允许为空，则在相应空确界存在时同样成立。

---
