## 题面

除非另有说明，以下巴拿赫空间与希尔伯特空间均假定为复空间。

设 $S \subset \mathbf{C}$ 为闭子集。给出一个稠定闭算子 $u$ （定义在希尔伯特空间 $E$ 上）的例子，使得 $\operatorname{Sp}(u) = S$ 。

## 解答

若 $S\ne\varnothing$，取在 $S$ 中稠密的序列 $(a_n)_{n\ge1}$，允许重复。在 $\ell^2$ 上设
$$
u(x)_n=a_n x_n,\qquad
\operatorname{dom}u=\{x:(a_nx_n)\in\ell^2\}.
$$
定义域含有限支撑序列，故稠密；逐坐标取极限证明闭性。若 $\lambda\notin S$，有 $\inf_n|\lambda-a_n|>0$，且 $a_n/(\lambda-a_n)$ 也有界。因此坐标乘以 $(\lambda-a_n)^{-1}$ 是处处有界的逆，像落在定义域。若 $\lambda\in S$，则单位坐标向量满足 $\inf_n\|(\lambda-u)e_n\|=0$，所以 $\lambda-u$ 不可能有有界逆。故 $\operatorname{Sp}(u)=S$。

对 $S=\varnothing$，在非零的 $L^2(0,1)$ 上也有例子。令 $u f=f'$，定义域为 $\{f\in H^1(0,1):f(0)=0\}$。它含紧支撑光滑函数，且其图范数为 $H^1$ 范数，零端点迹条件在该范数下闭。对每个 $\lambda\in\mathbb C$，$(\lambda-u)f=g$ 的唯一解是
$$
f(t)=-\int_0^t e^{\lambda(t-s)}g(s)\,ds.
$$
它属于该定义域，可由弱微分或绝对连续性验证方程。积分核在单位正方形上有界，所以逆在 $L^2$ 上有界，故谱为空。

---
