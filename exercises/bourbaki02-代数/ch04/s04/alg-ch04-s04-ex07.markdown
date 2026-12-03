## 题面

\* 若 A 是既约的，则 $\mathbf{A}[[(\mathbf{X}_i)_{i\in I}]]$ 也是既约的。\*

## 解答

设 $u\in A[[(X_i)_{i\in I}]]$ 非零，取其一个非零系数 $a_\nu$。因为 $A$ 既约，素理想的交为零，故可取一个素理想 $\mathfrak p$ 使 $a_\nu\notin\mathfrak p$。逐系数模 $\mathfrak p$ 后令 $X^\nu$ 中未出现的变量为零，得到环同态
$$
A[[(X_i)_{i\in I}]]\longrightarrow (A/\mathfrak p)[[(X_i)_{i\in\operatorname{supp}\nu}]].
$$
$X^\nu$ 的系数在像中非零。右侧系数环是整环，且变量只有有限多个，所以它也是整环：两个非零级数的最低次非零齐次部分之积是非零多项式，正是乘积的最低次齐次部分。故 $u$ 的非零像不可能幂零，$u$ 也不幂零。这就证明了所求的既约性。

---
