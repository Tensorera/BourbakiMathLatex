## 题面

设 $\Gamma$ 和 $\Delta$ 是交换环上两个 n 阶可逆矩阵的行列式，且 $\Gamma_{ij}$ 是通过将 $\Gamma$ 中第 i 列替换为 $\Delta$ 的第 j 列所得到的行列式。证明

$$
\det (\Gamma_ {i j}) = \Gamma^ {n - 1} \Delta .
$$

（把 $\Gamma_{ij}$ 按第 $i$ 列展开，并利用习题 9。）

## 解答

令原矩阵为 $U,V$，行列式为 $\Gamma,\Delta$。按被更换的第 $i$ 列展开可得 $\Gamma_{ij}=(\operatorname{adj}(U)V)_{ij}$。由于 $\operatorname{adj}(U)=\Gamma U^{-1}$，取行列式得到
$$
\det(\Gamma_{ij})=\det(\Gamma U^{-1}V)
=\Gamma^n\,\Gamma^{-1}\Delta=\Gamma^{n-1}\Delta,
$$
如所求。

---
