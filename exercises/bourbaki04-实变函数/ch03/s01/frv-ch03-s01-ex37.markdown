## 题面

设 $\mathbf{f}$ 是 $]0, 1[$ 上的一个规则向量函数，使得积分 $\int_0^\pi \mathbf{f}(\sin x) dx$ 收敛。试证：积分 $\int_0^\pi x \mathbf{f}(\sin x) dx$ 收敛，并且

$$
\int_ {0} ^ {\pi} x \mathbf {f} (\sin x) d x = \frac {\pi}{2} \int_ {0} ^ {\pi} \mathbf {f} (\sin x) d x.
$$

## 解答

置 $g(x)=f(\sin x)$，则 $g(\pi-x)=g(x)$。分别在 $(0,\pi/2)$ 和 $(\pi/2,\pi)$ 的紧子区间取原函数 $G$，并向两端延拓。根据题设，$G$ 在每个反常积分端点都有有限极限。在相应区间上分部积分 $\int xg(x)\,dx=xG(x)-\int G(x)\,dx$。右边在两端均有极限，因为 $G$ 有连续延拓且区间有界。这证明带 $x$ 因子的积分收敛。

现在在所得的反常积分中代入 $u=\pi-x$，得到 $\int_0^\pi xg(x)\,dx=\int_0^\pi(\pi-u)g(u)\,du$。相加后除以 $2$ 即得结论。

---
