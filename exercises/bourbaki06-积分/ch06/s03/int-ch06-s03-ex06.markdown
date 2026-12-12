## 题面

设 T 是波兰局部紧空间，$\mu$ 是 T 上的正测度，R 是 T 中的 $\mu$ -可测等价关系，p 是 T 到波兰局部紧空间 B 中的 $\mu$ -可测映射，使得 $p(x) = p(y)$ 等价于 $R\{x, y\}$ ，$\nu$ 是 $\mu$ 在 p 下的伪像测度，而 $b \mapsto \lambda_b$ 是 $\mu$ 按关系 R 的一种分解。对每个 $b \in B$ (满足 $\lambda_b \neq 0$ 的)，设 $C(b)$ 是承载 $\lambda_b$ 的模 R 等价类；证明 $\varphi_{C(b)} \cdot \mu$ 与 $\lambda_b$ 成比例。给出一个例子，其中 $\varphi_{C(b)} \cdot \mu = 0$ 对每个 $b \in B$ 成立。

## 解答

固定 $b$ 且 $\lambda_b\ne0$。类 $C(b)=p^{-1}(\{b\})$ 可测。对每个非负紧支集测试 $a$，分解的迭代公式给出
$$
\int_{C(b)} a\,d\mu=\int_B\!\int_{C(b)}a\,d\lambda_{b'}\,d\nu(b')
=\nu(\{b\})\int_Ta\,d\lambda_b .
$$
最后一步因为不同纤维不交，且 $\lambda_{b'}$ 由其纤维承载；若单点质量为零，外层积分亦为零。因此 $\mathbf1_{C(b)}\mu=\nu(\{b\})\lambda_b$。例如取 $T=B=[0,1]$、$\mu=\nu$ 为 Lebesgue 测度、$p$ 为恒等映射、$\lambda_b=\varepsilon_b$，每个类的限制测度都为零。

---
