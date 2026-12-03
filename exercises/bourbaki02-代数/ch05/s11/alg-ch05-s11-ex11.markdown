## 题面

设 $\mathbf{K}$ 是一个域，其代数闭包 $\Omega$ 是一个有限次 $> 1$ 的 $\mathbf{K}$ 的扩张。证明 $\Omega = \mathbf{K}(i)$ ，其中 $i^2 = -1$ 。（如果我们有 $\Omega \neq \mathbf{K}(i)$ ，借助伽罗瓦理论和西罗定理证明，那么就会存在一个域 $E$ 使得 $\mathbf{K}(i) \subset E \subset \Omega$ 且 $\Omega$ 是 $E$ 的素数次扩张；现在应用习题 10。）

## 解答

由上一题 a) 的纯不可分次数论证，$K$ 完全，故 $\Omega/K$ 是有限伽罗瓦扩张。取 $i\in\Omega$ 使 $i^2=-1$。如果 $\Omega\ne K(i)$，由 Cauchy 定理，$\operatorname{Gal}(\Omega/K(i))$ 有素数阶子群 $H$。其固定域 $E$ 包含 $i$，且 $\Omega$ 是 $E$ 的代数闭包，$[\Omega:E]=|H|$。习题 10 将给出 $\Omega=E(i)=E$，矛盾。因而 $\Omega=K(i)$。

---
