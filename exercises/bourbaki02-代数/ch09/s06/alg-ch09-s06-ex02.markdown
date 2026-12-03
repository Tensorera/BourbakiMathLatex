## 题面

假设 A 是域，且 E 的维数为有限数 n。设 $\Phi$ 是 E 上的埃尔米特半双线性型，满足 § 4 第 2 小节的条件 (T)，$R = (\alpha_{ij})$ 是 $\Phi$ 关于 E 的基 ( $e_i$ ) 的矩阵。

a) 若 $\Phi$ 的秩为 $r$ ，且从 $R$ 中删去指标 $>r$ 的行与列所得的主子式（习题 1）非零，证明：存在 E 的新基 $(f_i)$ ，使得 $e_i = f_i$ （对 $1 \leqslant i \leqslant r$ ），且 $\Phi$ 关于 $(f_i)$ 的矩阵是在 $R$ 中把诸 $\alpha_{ij}$ （ $i > r$ 或 $j > r$ ）换成 0 所得的矩阵（考虑与 E 正交的子空间 E $^\circ$ ）。

b) 由 a) 推出：若 $\Phi$ 的秩为 $n$ ，且 $\Delta_{n-1}$ （ $\alpha_{nn}$ 在行列式 $\Delta = \det R$ 中的余子式）非零，则存在 E 的新基 $(f_i)$ ，使得 $f_i = e_i$ （对 $1 \leqslant i \leqslant n-1$ ），并且有

$$
\Phi (x, y) = \Phi \left(\sum_ {i = 1} ^ {n} \xi_ {i} f _ {i}, \sum_ {i = 1} ^ {n} \eta_ {i} f _ {i}\right) = \sum_ {i = 1} ^ {n - 1} \sum_ {j = 1} ^ {n - 1} \alpha_ {i j} \xi_ {i} \bar {\eta} _ {j} + \frac {\Delta}{\Delta_ {n - 1}} \xi_ {n} \bar {\eta} _ {n}
$$

（考虑这样的埃尔米特型：其关于 $(e_i)$ 的矩阵是把 $\alpha_{nn}$ 换成 $\alpha_{nn} - \frac{\Delta}{\Delta_{n-1}}$ 后在 $R$ 中所得的矩阵）。

c) 假设 $\Phi$ 的秩为 $n$ ，$\Delta_{n-1} = 0$ ，但主子式 $\Delta_{n-2}$ （由在 $R$ 中删去指标 $n-1$ 与 $n$ 所在的行与列而得的 $R$ 的主子式）非零。证明：存在 E 的新基 $(f_i)$ ，使得 $f_i = e_i$ （对 $1 \leqslant i \leqslant n-2$ ），并且有

$$
\Phi (x, y) = (\sum_ {i = 1} ^ {n} \xi_ {i} f _ {i}, \sum_ {i = 1} ^ {n} \eta_ {i} f _ {i}) = \sum_ {i = 1} ^ {n - 2} \sum_ {j = 1} ^ {n - 2} \alpha_ {i j} \xi_ {i} \bar {\eta} _ {j} + \xi_ {n - 1} \bar {\eta} _ {n} + \xi_ {n} \bar {\eta} _ {n - 1}.
$$

（若 H 是由 $e_{1},\ldots,e_{n-1}$ 生成的超平面且它是迷向的，注意与 H 正交的直线不含于由 $e_{1},\ldots,e_{n-2}$ 生成的子空间，并利用 § 4 第 2 小节命题 2）。

## 解答

**a)** 令 $F=\langle e_1,\ldots,e_r\rangle$。主子式非零，故 $F$ 的限制非退化，$E=F\perp F^\perp$。秩为 $r$ 说明 $F^\perp$ 的限制为零，且它正是整型的根空间。取它的一组基附到原来的 $e_1,\ldots,e_r$，即得到所述矩阵。

**b)** 对 $F=\langle e_1,\ldots,e_{n-1}\rangle$，取 $f_n=e_n$ 减去它到 $F$ 的正交投影。新旧基差一个行列式为 $1$ 的三角变换。新 Gram 矩阵是原 $(n-1)$ 阶主块与标量 $\Phi(f_n,f_n)$ 的直和，行列式相等便给出 $\Phi(f_n,f_n)=\Delta/\Delta_{n-1}$。

**c)** 同样分离前 $n-2$ 个向量的非退化子空间 $F$。将 $e_{n-1},e_n$ 投影到 $F^\perp$ 后得到二平面的基 $v,w$。$\Delta_{n-1}=0$ 说明 $\Phi(v,v)=0$，而该平面非退化，所以可缩放 $w$ 使 $\Phi(v,w)=1$。由条件 (T)，$\Phi(w,w)=a+\bar a$ 对某个 $a$。用 $w-av$ 代替 $w$ 后对角值为零，交叉配对仍为 $1$。取该对为最后两基向量即成。

---
