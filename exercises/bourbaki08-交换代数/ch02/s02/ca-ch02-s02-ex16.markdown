## 题面

**第 16 题**

设 A 是一个拓扑环（不必交换）。A 上的拓扑称为（左）线性的，如果 A 的开左理想构成 0 的一个基本邻域系。若如此，则 A 的开左理想所成的集合 F 满足下列条件：

**(1)** A 的每个包含某个理想 $m \in \mathcal{F}$ 的左理想都属于 $\mathcal{F}$ 。

**(2)** $\mathcal{F}$ 中理想的每个有限交属于 $\mathcal{F}$ 。

**(3)** 若 $\mathfrak{m} \in \mathcal{F}$ 且 $a \in \mathbf{A}$ ，则左理想 $\mathfrak{n}$ （由那些 $x \in \mathbf{A}$ ——满足 $xa \in \mathfrak{m}$ ——组成）属于 $\mathcal{F}$ 。

反之，若环 A 的左理想的一个集合 F 满足这三个条件，则存在唯一的与 A 上的环结构相容且使 F 为 A 的开左理想集合的拓扑。这样的左理想集合 F 称为（左）拓扑化集。

## 解答

若拓扑是左线性的，(1) 和 (2) 由加法群中开子群的性质立即成立。(3) 是连续右乘 $a$ 对开左理想的原像，仍为开左理想。

反之，需把 $\mathcal F$ 理解为非空族（否则 (1)–(3) 为空真却不能给出邻域基）。取 $x+\mathfrak m$（$x\in A,\mathfrak m\in\mathcal F$）为基，(2) 保证可作交，加法与负号连续，因为各 $\mathfrak m$ 是加法子群。对任意 $a,b\in A$ 和 $\mathfrak m\in\mathcal F$，取 $y\in\mathfrak m$，$x\in(\mathfrak m:b)$。则
$$
(a+x)(b+y)-ab=ay+xb+xy\in\mathfrak m,
$$
其中 $ay,xy$ 用左理想性，$xb$ 用 (3)。故乘法连续。左理想开当且仅当含有某个基本邻域，由 (1) 其族恰为 $\mathcal F$。单位处邻域基确定全拓扑，故唯一。

---
