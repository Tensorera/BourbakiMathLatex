## 题面

设 $r_k$ 是整系数多项式，使得

$$
p _ {k} = r _ {k} (s _ {1}, \dots , s _ {k}).
$$

a) 证明 $r_k(\mathbf{Y}_1, \ldots, \mathbf{Y}_k)$ 包含项 $\mathbf{Y}_1^k$ 与 $(-1)^{k-1} k\mathbf{Y}_k$ 。

b) 证明：

$$
r _ {k} \left(\mathrm{Y} _ {1}, \dots , \mathrm{Y} _ {k}\right) = \sum_ {p = 0} ^ {k - 1} (- 1) ^ {p} \quad \left| \begin{array}{c c c c c} \mathrm{Y} _ {p + 1} & \mathrm{Y} _ {p + 2} & \mathrm{Y} _ {p + 3} & \dots \mathrm{Y} _ {k - 1} & \mathrm{Y} _ {k} \\ 1 & \mathrm{Y} _ {1} & \mathrm{Y} _ {2} & \dots \mathrm{Y} _ {k - p - 2} & \mathrm{Y} _ {k - p - 1} \\ 0 & 1 & \mathrm{Y} _ {1} & \dots \mathrm{Y} _ {k - p - 3} & \mathrm{Y} _ {k - p - 2} \\ 0 & 0 & 0 & \dots \mathrm{Y} _ {1} & \mathrm{Y} _ {2} \\ 0 & 0 & 0 & \dots 1 & \mathrm{Y} _ {1} \end{array} \right|
$$

## 解答

设 $E(T)=1+\sum_{j\ge1}(-1)^jY_jT^j$，并以 $h_m$ 记 $1/E(T)$ 的 $T^m$ 系数，令 $h_0=1$。把 $Y_j=s_j$ 代入，$E(T)=\prod_i(1-X_iT)$，所以 $r_k$ 是 $-TE'(T)/E(T)$ 的 $T^k$ 系数，即

$$
r_k=\sum_{i=1}^k i(-1)^{i-1}Y_i h_{k-i}.
$$

**a)** 将 $Y_j$（$j\ge2$）都置零，则 $h_m=Y_1^m$，故 $Y_1^k$ 的系数为 $1$。而 $h_{k-i}$ 只涉及 $Y_1,\ldots,Y_{k-i}$，所以 $Y_k$ 只来自 $i=k$，其系数为 $(-1)^{k-1}k$。当 $k=1$，两说法指同一项。

**b)** 以 $D_m$ 记首行为 $Y_1,\ldots,Y_m$、次对角线为 $1$ 的这类 Hessenberg 行列式，令 $D_0=1$。沿首行展开得 $D_m=\sum_{j=1}^m(-1)^{j-1}Y_jD_{m-j}$，因为删去第 $j$ 列后的前 $j-1$ 列形成三角块，主对角全为 $1$，下方为零。这与 $E(T)\sum h_mT^m=1$ 的递推相同，故 $D_m=h_m$。题中第 $p$ 个修改后的行列式同样展开，值为 $\sum_{j=1}^{k-p}(-1)^{j-1}Y_{p+j}h_{k-p-j}$。再乘 $(-1)^p$ 求和。每个固定 $i=p+j$ 恰出现 $i$ 次，合并后正是上面的 $r_k$。

---
