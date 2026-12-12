## 题面

设 E 是实或复赋范空间。假设对 E 中每个（R 上的）2 维向量子空间 P，都存在一个对称双线性型 $f_{\mathbf{P}}$（定义在 $\mathbf{P} \times \mathbf{P}$ 上），使得 $f_{\mathbf{P}}(x,x) = \| x\|^2$ 对所有 $x \in \mathbf{P}$ 成立。证明 $f_{\mathbf{P}}$ 的定义无歧义，且存在一个埃尔米特半双线性型 $g$（在 $\mathbf{E} \times \mathbf{E}$ 上），使得对每个实平面 $\mathbf{P} \subset \mathbf{E}$，有 $f_{\mathbf{P}}(x,y) = \mathcal{R}g(x,y)$，从而 $g(x,x) = \| x\|^2$。（若 E 是实向量空间，注意对 E 的每一对点有 $\| x - y\|^2 + \| x + y\|^2 = 2(\| x\|^2 + \| y\|^2)$，并由此导出恒等式

$$
\left\| x + y + z \right\| ^ {2} - \left\| x + y \right\| ^ {2} - \left\| y + z \right\| ^ {2} - \left\| z + x \right\| ^ {2} + \left\| x \right\| ^ {2} + \left\| y \right\| ^ {2} + \left\| z \right\| ^ {2} = 0;
$$

若 E 是复向量空间，则应用习题 1。）

## 解答

记 $Q=\|\cdot\|^2$。实极化唯一决定每个 $f_P$。任意两向量张成至多二维，故 $Q(x+y)+Q(x-y)=2Q(x)+2Q(y)$；在一维直线上此式也直接成立。令 $B(x,y)=(Q(x+y)-Q(x-y))/4$。平行四边形恒等式给 $B(x+z,y)+B(x-z,y)=2B(x,y)$，而 $z=x$ 给 $B(2x,y)=2B(x,y)$。以 $(u+v)/2,(u-v)/2$ 代换 $x,z$，得到 $B(u+v,y)=B(u,y)+B(v,y)$。$B$ 连续且对称，因而实双线性。展开 $Q(x+y+z)=B(x+y+z,x+y+z)$ 即得题给三变量恒等式。$B(x,x)=Q(x)$，局部与 $f_P$ 一致。实空间取 $g=B$，复空间用前一题复化。

---
