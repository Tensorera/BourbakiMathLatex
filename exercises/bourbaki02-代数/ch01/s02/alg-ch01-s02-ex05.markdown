## 题面

对 $2 \leqslant n \leqslant 5$ ，在一个具有 n 个元素的集合 E 上，确定所有处处有定义、具有单位元且使 E 的所有元素都可消去的律；对 n = 5，证明存在满足这些条件的非结合律。

（注意：习题 6 至 17 涉及以乘法记法书写的结合律； $e$ 表示单位元（当它存在时）， $\gamma_a$ 与 $\delta_a$ 表示由元素 $a \in E$ 所作的平移；对每个子集 $X$ （属于 $E$ ），我们记 $\gamma_a(X) = aX$ , $\delta_a(X) = Xa$ 。）

## 解答

固定单位元并记为 $0$，其余元素依次编号为 $1,\ldots,n-1$。第 $i$ 行第 $j$ 列记 $i\top j$。左右消去分别等价于各行、各列没有重复条目。因为集合是有限的，这又等价于各行、各列都是所有符号的排列。单位元条件规定第 $0$ 行及第 $0$ 列均为 $0,1,\ldots,n-1$。

下面的有限枚举给出全部合成表。补第 $i$ 行时枚举以 $i$ 为首项的排列，只保留各列都避开已填条目的行。每一步使用的是必要条件，且填完时条件充分。给定合法表，其各行唯一决定一条枚举路径。

```python
from itertools import permutations

def tables(n):
    symbols = tuple(range(n))
    candidates = [
        [(i,) + tail for tail in permutations(x for x in symbols if x != i)]
        for i in symbols
    ]

    def extend(rows):
        i = len(rows)
        if i == n:
            yield rows
            return
        for row in candidates[i]:
            if all(row[j] != prior[j] for prior in rows for j in symbols):
                yield from extend(rows + (row,))

    yield from extend((symbols,))
```

| $n$ | 单位元固定时的表数 | 其中结合的表数 |
| --- | ---: | ---: |
| 2 | 1 | 1 |
| 3 | 1 | 1 |
| 4 | 4 | 4 |
| 5 | 56 | 6 |

表数可直接由上面的递归计算。例如 $n=5$ 时，第 $1$ 行作为排列无不动点且把 $0$ 送到 $1$，共有六个五轮换和五个由三轮换、二轮换组成的排列。前一类的每一行有六种补全，后一类的每一行有四种补全，共 $6\cdot6+5\cdot4=56$ 种。结合性也可逐表检查 $L_{L_{ij},k}=L_{i,L_{jk}}$。在 $n=2,3$ 时，唯一的表是相应阶的循环群。$n=4$ 时有三个四阶循环群表和一个克莱因四元群表，$n=5$ 的六个结合表都是五阶循环群表。若不预先固定单位元，表数乘以 $n$，因为每张表的单位元唯一。

五阶非结合表的一例是

| $\top$ | 0 | 1 | 2 | 3 | 4 |
| --- | --- | --- | --- | --- | --- |
| 0 | 0 | 1 | 2 | 3 | 4 |
| 1 | 1 | 0 | 3 | 4 | 2 |
| 2 | 2 | 3 | 4 | 0 | 1 |
| 3 | 3 | 4 | 1 | 2 | 0 |
| 4 | 4 | 2 | 0 | 1 | 3 |

它的行与列均为排列，$0$ 是单位元，但 $(1\top1)\top2=2$，$1\top(1\top2)=4$。

---
