## 题面

给出一个 $\mu$ -适宜族 $t \mapsto \lambda_t$ 和一个数值函数 $f$ （定义在 $X$ 上）的例子，使得 $f$ 是 $\lambda_t$ -可测的（对所有 $t \in T$ ），但对测度 $\nu = \int \lambda_t d\mu(t)$ 不可测（取 $X = T$ 和 $\lambda_t = \varepsilon_t$ （对所有 $t \in T$ ））。

## 解答

取 \(X=T=[0,1]\)，\(\mu\) 为 Lebesgue 测度，\(\lambda_t=\varepsilon_t\)。该核淡连续，且对紧支撑测试函数 \(g\) 有 \(\lambda_t(g)=g(t)\)，故由命题 2(a) 适宜且其积分为 \(\nu=\mu\)。令 \(f=1_H\)，其中 \(H\) 为一个 Lebesgue 不可测子集。对每个 \(t\)，\(f\) 与常值 \(f(t)\) 只在 \(\varepsilon_t\)-零测集上可能不同，故 \(f\) 对 \(\lambda_t\) 可测；但它对 \(\nu=\mu\) 不可测。

---
