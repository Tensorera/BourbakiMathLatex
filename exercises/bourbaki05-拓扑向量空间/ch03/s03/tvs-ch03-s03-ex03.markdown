## 题面

设 E 是 R（相应地，C）上的一个拓扑向量空间。证明：对 R（相应地，C）的、其中没有一个是点 0 的有界子集的每个族 S，空间 $\mathcal{L}_{\mathfrak{S}}(\mathbf{R};\mathbf{E})$ （相应地，$\mathcal{L}_{\mathfrak{S}}(\mathbf{C};\mathbf{E})$ ）典范地同构于 E。由此推出：对每个整数 n > 0 以及 $R^{n}$ （相应地，$C^{n}$ ）的由有界子集组成的每个覆盖 S，$\mathcal{L}_{\mathfrak{S}}(\mathbf{R}^{n};\mathbf{E})$ （相应地，$\mathcal{L}_{\mathfrak{S}}(\mathbf{C}^{n};\mathbf{E})$ ）同构于 $E^{n}$ 。

## 解答

每个连续线性映射 $\mathbb K\to E$ 都有 $u(t)=tx$ 的形式，且 $x=u(1)$ 唯一。对任一有界标量集 $B$ 和零邻域 $U\subset E$，可取零邻域 $V$ 使 $BV\subset U$，因为 $B$ 包含于某个标量闭圆盘，其乘法作用在零附近一致连续。故 $x\mapsto u$ 连续。若某个控制集含非零 $b$，则求值 $u\mapsto u(b)$ 连续，而 $u(1)=b^{-1}u(b)$，从而逆映射也连续。题设的族只需包含这样一个集合，空族应排除。

在 $\mathbb K^n$ 上，$u$ 按各标准基向量的像与 $E^n$ 线性等同。有限维有界集的各系数一致有界，再用有限和控制，得从 $E^n$ 至映射空间连续。每个基向量落在某个控制集，故各求值连续，得逆映射连续。

---
