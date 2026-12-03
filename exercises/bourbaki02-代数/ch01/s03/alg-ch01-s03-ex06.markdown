## 题面

¶ E 上的一个内合成律 $\top$ 称为在 E 上确定一个拟群结构，如果对所有 $x \in E$ ，左平移与右平移 $\gamma_x$ 与 $\delta_x$ 都是 E 到其自身的双射映射。称一个拟群是分配的，如果律 $\top$ 关于其自身是双重分配的。

(a) 确定一个具有 $n$ 个元素的集合上的所有分配拟群结构，对 $2 \leqslant n \leqslant 6$ 。

(b) \*证明有理数集 $\mathbf{Q}$ 配备律 $(x,y)\mapsto\frac{1}{2}(x+y)$ 是一个分配拟群。\*

(c) 在分配拟群 E 中，每个元素都是幂等的。由此推出，若 E 含有多于一个元素，则律 $\top$ 既不能有单位元，也不能是结合的。

(d) 分配拟群 E 的右平移和左平移都是 E 的自同构。

(e) 若E是有限分配拟群，则E的每个稳定子集上诱导的结构都是分配拟群结构。

(f) 设 E 是一个分配拟群。若 R 是一个与律 T 左（相应地，右）相容（第 3 号）的等价关系，则模 R 的类都是 E 的稳定子集。若 E 是有限的，则所有这些类都可以通过左（相应地，右）平移从一个得到另一个；在同一条件下，若 R 与律 T 相容，则 E/R 上的商结构是一个分配拟群结构。

(g) 设 E 是一个分配拟群。E 中与给定元素 a 可交换的元素所成的集合 $A_{a}$ 是稳定的；若 E 是有限的，则对所有 $x \in A_{a}$ 有 $A_{x} = A_{a}$ （注意，利用 (e)，存在 $y \in A_{a}$ 使得 $x = a \top y$ ），且当 x 遍历 E 时，诸集合 $A_{x}$ 与关于一个和律 T 相容的关系的等价类相同。

(h) 若 E 是有限分配拟群且律 $\top$ 是交换的，则 E 的元素个数是奇数（考察 E 的元素的有序对 $(x,y)$ ，满足 $x\top y=y\top x=a$ ，其中 a 是给定的）。

## 解答

写 $xy=x\top y$，并记 $L_x(y)=xy$、$R_x(y)=yx$。先证明 (c)–(h)，再用 (c) 完成 (a) 的有限分类。

**(c)** 由分配律 $L_x(xx)=L_x(x)L_x(x)$，即 $x(xx)=(xx)(xx)$。对右因子 $xx$ 消去，得 $xx=x$。如果有单位元 $e$，则 $xx=xe$，由左消去得 $x=e$ 对所有 $x$ 成立。如果运算结合，则 $x(xy)=(xx)y=xy$，由左消去得 $xy=y$。对任意固定 $y$，此时 $R_y$ 是常值映射，由它的单射性可知集合至多只有一个元素。

**(d)** 两个分配律分别说 $L_x$ 和 $R_x$ 保持运算。它们按拟群定义都是双射，故为自同构。

**(e)** 对稳定子集 $B$ 及 $b\in B$，$L_b$ 和 $R_b$ 都把 $B$ 映入自身。原来的平移是单射，因此当 $B$ 有限时，两个限制都是双射。分配律也限制到 $B$。

**(f)** 若 $R$ 左相容且 $y\equiv x\pmod R$，则 $xy\equiv xx=x\pmod R$。右相容时用 $xy\equiv yy=y\pmod R$，结论相同。所以每个类都是稳定子集。有限时，左相容意味着 $L_t$ 保持关系；因 $L_t$ 是有限集上的置换，它的逆是它的一个非负整数次幂，也保持关系。因此 $L_t$ 把一个类送到一个完整的类。给定两个类，选其中代表 $a,b$，由 $R_a$ 的满射性可取 $t$ 使 $ta=b$，此时 $L_t$ 把 $a$ 的类送到 $b$ 的类。右相容的情况用 $R_t$ 及方程 $at=b$。

若 $R$ 同时左右相容，则 $[x][y]=[xy]$ 定义良好，因为改变任一代表只在同一个类内改变结果。分配律随投影传到商上。商的左、右平移由 $L_x,R_x$ 诱导；前面证明了它们的逆也保持 $R$，所以诱导的平移仍是双射。

**(g)** 若 $x,y\in A_a$，由 (d) 有
$$
a(xy)=(ax)(ay)=(xa)(ya)=(xy)a.
$$
故 $A_a$ 稳定。它含 $a$，有限时由 (e) 它本身是拟群。任取 $x\in A_a$，有 $y\in A_a$ 使 $x=ay=ya$。于是 $R_y$ 在 $A_a$ 上限制为自同构，并把 $a$ 送到 $x$。$a$ 和 $A_a$ 的每个元素都交换，故其像 $x$ 和 $A_a$ 的每个元素也都交换，即 $A_a\subseteq A_x$。又因为 $a\in A_x$，同一论证给出反向包含。因此 $A_a=A_x$。这说明可交换关系是等价关系，各类正是 $A_a$。由 (d)，所有左、右平移都保持可交换关系，所以这个等价关系与律相容。

**(h)** 固定 $a$。交换性下，满足 $xy=yx=a$ 的有序对共有 $|E|$ 个，因为对每个 $x$ 有唯一的 $y$ 使 $xy=a$。交换两个坐标给出这个有限集合的一个对合。固定点满足 $x=y$ 且 $xx=a$，由 (c) 只有 $(a,a)$。其余元素两两配对，所以 $|E|$ 是奇数。

**(b)** 在 $\mathbf Q$ 上，方程 $(x+y)/2=z$ 给出 $y=2z-x$（固定 $x$）或 $x=2z-y$（固定 $y$），故两个平移都是双射。左分配律的两边都等于 $(2x+y+z)/4$；由交换性也有右分配律。

**(a)** 在任意给定的 $n$ 元集合上，以下是全部结构，允许对代表元重新标号。

| $n$ | 同构代表 | 同构类数 | 固定标号的运算数 |
| --- | --- | --- | --- |
| 2 | 无 | 0 | 0 |
| 3 | $\mathbf F_3$ 上 $xy=2x+2y$ | 1 | 1 |
| 4 | $\mathbf F_4=\mathbf F_2[t]/(t^2+t+1)$ 上 $xy=tx+(1-t)y$ | 1 | 2 |
| 5 | $\mathbf F_5$ 上 $xy=ax+(1-a)y$，分别取 $a=2,3,4$ | 3 | 18 |
| 6 | 无 | 0 | 0 |

对表中的仿射律，两个系数均非零，所以平移为双射。若 $b=1-a$，则左分配律两边均为 $ax+aby+b^2z$，右分配律两边均为 $a^2x+aby+bz$，所以这些律确为分配拟群。

下面给出有限穷举证明。将集合标为 $0,\ldots,n-1$。由 (c)，表的第 $i$ 行必须是第 $i$ 位等于 $i$ 的一个排列。逐行填表时排除已有相同符号的列，所以填满后各列恰是排列。再对所有三元组检验两个分配律。这个过程遍历每个可能的运算表且只接受分配拟群。最后对每个代表施加全部重标号，检查所得集合恰是接受的表，并用各轨道的大小之和检查轨道互不重叠。以下代码完整实现该检查。

```python
from itertools import permutations, product

def distributive_tables(n):
    elements = range(n)
    rows = [
        [row for row in permutations(elements) if row[i] == i]
        for i in elements
    ]
    table = []
    used = [set() for _ in elements]

    def extend(i):
        if i == n:
            for x, y, z in product(elements, repeat=3):
                xy, xz, yz = table[x][y], table[x][z], table[y][z]
                if table[x][yz] != table[xy][xz]:
                    return
                if table[xy][z] != table[xz][yz]:
                    return
            yield tuple(table)
            return
        for row in rows[i]:
            if any(value in used[j] for j, value in enumerate(row)):
                continue
            table.append(row)
            for j, value in enumerate(row):
                used[j].add(value)
            yield from extend(i + 1)
            for j, value in enumerate(row):
                used[j].remove(value)
            table.pop()

    return set(extend(0))

def relabel(table, permutation):
    n = len(table)
    result = [[None] * n for _ in range(n)]
    for x, y in product(range(n), repeat=2):
        result[permutation[x]][permutation[y]] = permutation[table[x][y]]
    return tuple(tuple(row) for row in result)

def representatives(n):
    if n in (3, 5):
        return [
            tuple(tuple((a*x + (1-a)*y) % n for y in range(n)) for x in range(n))
            for a in range(2, n)
        ]
    if n == 4:
        mul_t = (0, 2, 3, 1)
        return [tuple(tuple(mul_t[x] ^ y ^ mul_t[y] for y in range(4)) for x in range(4))]
    return []

for n in range(2, 7):
    actual = distributive_tables(n)
    orbits = [{relabel(table, p) for p in permutations(range(n))}
              for table in representatives(n)]
    assert actual == set().union(*orbits)
    assert len(actual) == sum(map(len, orbits))
    print(n, len(actual), len(orbits))
```

各行输出依次为 `2 0 0`、`3 1 1`、`4 2 1`、`5 18 3`、`6 0 0`，三列分别是集合大小、固定标号的运算数和同构类数。

---
