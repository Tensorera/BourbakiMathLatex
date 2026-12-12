## 题面

设 $I$ 是一个可数集，$(\mathbf{T}_i)_{i \in I}$ 是一族 Radon 空间。假设这些空间 $\mathbf{T}_i$ 中每一个的紧子集都是可度量化的。证明乘积空间 $\mathbf{T} = \prod_{i \in I} \mathbf{T}_i$ 是 Radon 空间。推广到逆极限的情形。

## 解答

设 $m$ 是乘积 $T$ 上的任意有限正 Borel 测度，$m_i$ 为第 $i$ 个坐标投影的像测度。给定 $\varepsilon>0$，因各 $T_i$ 为 Radon，可取紧集 $K_i\subset T_i$，使 $\sum_i m_i(T_i\setminus K_i)<\varepsilon$（对可数个指标分配可求和误差）。于是紧集 $K=\prod_i K_i$ 满足
$$
m(T\setminus K)\le\sum_i m(\operatorname{pr}_i^{-1}(T_i\setminus K_i))<\varepsilon .
$$
每个 $K_i$ 可度量，故可数乘积 $K$ 紧且可度量，因而是 Radon 空间。给定 Borel 集 $A\subset T$，在 $K$ 上限制 $m$，取紧集 $L\subset A\cap K$ 使 $m(A\cap K)-m(L)<\varepsilon$。所以 $m(A)-m(L)<2\varepsilon$。由任意性即得 $T$ 为 Radon 空间。若有空因子则乘积为空，结论直接成立。

对由这类空间组成的可数逆系统，逆极限是相应乘积中的闭子空间：每个相容条件是两个连续坐标值相等，因目标 Hausdorff 而给出闭集。闭子空间的任一有限 Borel 测度可向外延零，再用乘积的紧内逼近得到其内正则性，所以逆极限是 Radon 空间。其每个紧子集的各坐标投影均紧且可度量，故该紧子集嵌入这些投影的可数度量乘积而可度量。

---
