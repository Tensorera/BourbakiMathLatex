## 题面

**第 1 题**

设 $\mathrm{G}$ 是一个有限维、连通、交换的复李群，且 $\mathrm{V}$ 是其李代数。

**a)** 映射 $\exp_{\mathrm{G}}: \mathrm{V} \to \mathrm{G}$ 是满同态；其核 $\Gamma$ 是 $\mathrm{V}$ 的离散子群。

**b)** G 紧当且仅当 $\Gamma$ 是 V 中的一个格；此时称 G 为复环面。

**c)** 设 $\Gamma$ 是 $\mathbf{C}^2$ 的离散子群，由元素 $e_1 = (1,0), e_2 = (0,1), e_3 = (\sqrt{2},i)$ 生成；令 $\mathrm{G} = \mathrm{C}^2 / \Gamma$，$\mathrm{H} = (\Gamma + \mathrm{C}e_1) / \Gamma$。证明 H 同构于 $\mathbf{C}^*$，G/H 是维数为 1 的复环面，但 G 不包含非零复环面。

**d)** 每个有限维连通紧复李群都是复环面（参见~第 III 章，§6，节 3，命题 6）。

## 解答

a) 交换性使指数满足 \(\exp(x+y)=\exp(x)\exp(y)\)，而其在零点的微分是恒等，故像是开子群，连通性推出满射。指数在零点附近单射，故其核离散。

b) 从而 \(G\simeq V/\Gamma\)。若 \(\Gamma\) 是满格，闭平行多面体映满商，故紧；否则其实张成空间是真子空间，商连续满射到一个正维实向量空间，不紧。

c) 三个所给生成元实线性无关，所以 \(\Gamma\) 离散且秩三。交 \(\mathbb C e_1\) 为 \(\mathbb Z e_1\)，故 \(H\simeq\mathbb C/\mathbb Z\simeq\mathbb C^*\)。第二坐标给 \(G/H\simeq\mathbb C/(\mathbb Z+i\mathbb Z)\)。非零复子环面若存在，只能一维，因为 \(G\) 本身非紧。其 Lie 直线 \(L\) 必与 \(\Gamma\) 交成秩二格。若 \(L=\mathbb C e_1\) 已排除；否则 \(L=\{(az,z):z\in\mathbb C\}\)，且该交的第二坐标在 \(\mathbb Z+i\mathbb Z\) 中满秩，因而含 \(N\) 与 \(Mi\)，其中 \(N,M\) 为正整数。从 \((aN,N)\in\Gamma\) 得 \(aN\in\mathbb Z\)，所以 \(a\) 实。从 \((aMi,Mi)\in\Gamma\) 的第一坐标实性得 \(a=0\)，但这又要求 \(0=k+M\sqrt2\) 对某整数 \(k\)，矛盾。

d) 紧连通复李群的 \(\operatorname{Ad}\) 是复解析映射到矩阵空间，其各矩阵元在紧复流形上都是常数。所以 \(\operatorname{Ad}=1\)，微分得 Lie 代数交换，因 \(G\) 连通它由指数元生成，故 \(G\) 交换。用 a)、b) 即得。

---
