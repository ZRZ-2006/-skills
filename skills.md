# Skill: 3 阶 Hill 密码密文分析与解密

## 适用场景

当题目给出一段只含英文字母的 3 阶 Hill 密码密文，并要求在未知密钥矩阵的情况下恢复明文时，使用本技能整理思路、推导解密矩阵并写出解题过程。

典型题目形式：

```text
已知一个 3 阶 Hill 密码加密后的密文为 ciphertext="..."，并说明明文均为小写英文字母，试求其明文。
```

本技能尤其适合下面这种情况：

- 密文长度较长，足以体现英文语言特征。
- 题目没有直接给出加密矩阵。
- 明文大概率是自然英文文本、经典文学片段、名言或常见句子。
- 可以通过英文统计特征、重复结构或已知明文猜测来恢复密钥。

## 核心结论

本题的密文可以识别为 3 阶 Hill 密码。通过分析开头密文块：

```text
LBS MBT RIQ ...
```

可猜测其对应明文为：

```text
itw ast heb ...
```

也就是：

```text
it was the b...
```

这对应《双城记》的经典开头：

```text
it was the best of times, it was the worst of times, ...
```

由前三组明密文块可以反推出解密矩阵：

```text
D = [[23,  1, 21],
     [ 2, 25, 23],
     [13, 11, 10]]
```

随后对每组三字母密文块计算：

```text
P = D * C mod 26
```

即可恢复全文。

## 数学原理

3 阶 Hill 密码每次处理 3 个字母。先把字母映射为模 26 数字：

```text
A/a -> 0
B/b -> 1
...
Z/z -> 25
```

设明文三字母列向量为 `P`，密文三字母列向量为 `C`，加密矩阵为 `K`，则加密过程是：

```text
C = K * P mod 26
```

解密时需要使用 `K` 在模 26 下的逆矩阵，记为 `D`：

```text
D = K^(-1) mod 26
```

于是：

```text
P = D * C mod 26
```

如果没有给出 `K`，就不能直接求逆。此时可以利用若干组已知或猜测出的明密文块来反推 `D`。

设选取三组密文块组成矩阵 `Cmat`，对应三组明文块组成矩阵 `Pmat`：

```text
Pmat = D * Cmat mod 26
```

如果 `Cmat` 在模 26 下可逆，则：

```text
D = Pmat * Cmat^(-1) mod 26
```

矩阵在模 26 下可逆的条件是：

```text
gcd(det(Cmat), 26) = 1
```

因为 26 不是素数，而是：

```text
26 = 2 * 13
```

所以只有当行列式既不被 2 整除，也不被 13 整除时，矩阵才有模 26 逆矩阵。

## 解题流程

### 1. 预处理密文

把密文统一转为大写，并按 3 个字母一组切分：

```python
ciphertext = "LBSMBTRIQ..."
blocks = [ciphertext[i:i+3] for i in range(0, len(ciphertext), 3)]
```

例如：

```text
LBSMBTRIQCVX...
```

切分为：

```text
LBS MBT RIQ CVX ...
```

如果密文长度不是 3 的倍数，需要检查是否存在填充字符。多数课堂题或竞赛题会保证长度可以被 3 整除。

### 2. 将字母块转为数字向量

采用 `A=0, B=1, ..., Z=25`：

```python
def str_to_vec(s):
    return [ord(c.upper()) - ord('A') for c in s]
```

例如：

```text
LBS -> [11, 1, 18]
MBT -> [12, 1, 19]
RIQ -> [17, 8, 16]
```

### 3. 利用英文特征猜测明文片段

未知密钥的 Hill 密码不能只靠公式唯一恢复，必须引入额外信息。本题的额外信息来自英文自然语言特征。

常见突破口：

- 英文长文本常出现 `the`、`and`、`ing`、`ion`、`was`。
- 文学、名言、课本例题常使用经典开头或常见段落。
- 密文中重复的三字母块，通常对应重复的明文三字母块。
- 如果题目提示“明文均为小写英文字母”，说明原文去掉了空格和标点，适合按连续英文阅读。

本题密文开头为：

```text
LBS MBT RIQ CVX ...
```

尝试将其对应为：

```text
itw ast heb est ...
```

连起来就是：

```text
itwasthebest...
```

加回空格：

```text
it was the best ...
```

这是《双城记》的经典开头。这个识别非常关键，因为它提供了足够的已知明文块。

### 4. 构造明文矩阵和密文矩阵

取前三组密文块：

```text
LBS MBT RIQ
```

对应猜测出的前三组明文块：

```text
itw ast heb
```

转成数字：

```text
LBS -> [11, 1, 18]
MBT -> [12, 1, 19]
RIQ -> [17, 8, 16]

itw -> [8, 19, 22]
ast -> [0, 18, 19]
heb -> [7, 4, 1]
```

由于本文采用列向量写法，把每个三字母块作为一列。因此：

```text
Cmat = [[11, 12, 17],
        [ 1,  1,  8],
        [18, 19, 16]]

Pmat = [[ 8,  0,  7],
        [19, 18,  4],
        [22, 19,  1]]
```

满足：

```text
Pmat = D * Cmat mod 26
```

先检查 `Cmat` 是否可逆：

```text
det(Cmat) = 57
det(Cmat) mod 26 = 5
gcd(5, 26) = 1
```

因此 `Cmat` 在模 26 下可逆，可以反推出 `D`。

### 5. 反推解密矩阵

根据：

```text
Pmat = D * Cmat mod 26
```

两边右乘 `Cmat^(-1)`：

```text
D = Pmat * Cmat^(-1) mod 26
```

计算得到：

```text
D = [[23,  1, 21],
     [ 2, 25, 23],
     [13, 11, 10]]
```

校验前三组：

```text
D * Cmat mod 26
= [[ 8,  0,  7],
   [19, 18,  4],
   [22, 19,  1]]
= Pmat
```

这说明矩阵方向和字母映射方式都是一致的。

### 6. 解密全文

对每个三字母密文块 `C` 执行：

```text
P = D * C mod 26
```

然后把数字转回小写字母。

例如解密第一块 `LBS`：

```text
C = [11, 1, 18]^T
```

计算：

```text
P[0] = 23*11 + 1*1 + 21*18 mod 26 = 8
P[1] =  2*11 +25*1 + 23*18 mod 26 = 19
P[2] = 13*11 +11*1 + 10*18 mod 26 = 22
```

得到：

```text
[8, 19, 22] -> itw
```

继续处理所有密文块，就得到完整明文。

## Python 参考代码

下面代码不依赖 NumPy 或 SageMath，可以直接用普通 Python 运行。

```python
ciphertext = (
    "LBSMBTRIQCVXDGHOGMGDJUUYGEJSNDJNEKEZGAULBSMBTPNNAQCXHXJXGIZDUUYGEJ"
    "IMIBYRADDUXRXFVGDJUUYGEJFRKXZWCGZNRJTQWUUYGEJFRKXZWHUEDHUVGOPRYLBS"
    "MBTZBPAIGTNEKWNXUPLBSMBTZBPAIGTNEUCDDEGAAULBSMBTZBPYATPBZWOZLNTLNN"
    "VWJGCWIMVNWOJHLLJNLJXVUQLVCPOGPEGTLAPGMACKYBXNQLFCFFXABKWZPGUIWYW"
    "KDLXEKNENNBTCHBDASFPNNTSOCEQLRWJIROEMTESBLAHMDRVDGEJDDLSLXJBMCJSTQ"
    "GTXIJPAKGQRXCGEZALVTQGNZZPQJDUUMNZYYXNRXYUITQWJHIWSUCVXMDJXQOJTCG"
    "YQDRZPLAZQYDVGHVFVMIYCGBPGOCHFVDHWKPGMTBOFYKGEJYJPZIRDFUZQKYTZSGA"
    "JJLJXCNDFTNEWIR"
)

D = [
    [23, 1, 21],
    [2, 25, 23],
    [13, 11, 10],
]

def char_to_num(c):
    return ord(c.upper()) - ord('A')

def num_to_char(n):
    return chr(n % 26 + ord('a'))

def decrypt_block(block):
    c = [char_to_num(ch) for ch in block]
    p = []
    for row in D:
        value = sum(row[i] * c[i] for i in range(3)) % 26
        p.append(value)
    return ''.join(num_to_char(x) for x in p)

plaintext = ''.join(
    decrypt_block(ciphertext[i:i+3])
    for i in range(0, len(ciphertext), 3)
)

print(plaintext)
```

## 用代码反推解密矩阵

如果不想手算矩阵逆，可以用下面代码从三组明密文块推出 `D`。

```python
from math import gcd

MOD = 26

def det3(m):
    return (
        m[0][0] * (m[1][1] * m[2][2] - m[1][2] * m[2][1])
        - m[0][1] * (m[1][0] * m[2][2] - m[1][2] * m[2][0])
        + m[0][2] * (m[1][0] * m[2][1] - m[1][1] * m[2][0])
    )

def inv_mod(a, mod):
    a %= mod
    for x in range(mod):
        if a * x % mod == 1:
            return x
    raise ValueError(f"{a} has no inverse modulo {mod}")

def mat_mul(a, b, mod):
    rows = len(a)
    cols = len(b[0])
    mid = len(b)
    return [
        [sum(a[i][k] * b[k][j] for k in range(mid)) % mod for j in range(cols)]
        for i in range(rows)
    ]

def mat_inv3(m, mod):
    d = det3(m) % mod
    if gcd(d, mod) != 1:
        raise ValueError("matrix is not invertible modulo 26")

    d_inv = inv_mod(d, mod)

    cof = [
        [
            m[1][1] * m[2][2] - m[1][2] * m[2][1],
            -(m[1][0] * m[2][2] - m[1][2] * m[2][0]),
            m[1][0] * m[2][1] - m[1][1] * m[2][0],
        ],
        [
            -(m[0][1] * m[2][2] - m[0][2] * m[2][1]),
            m[0][0] * m[2][2] - m[0][2] * m[2][0],
            -(m[0][0] * m[2][1] - m[0][1] * m[2][0]),
        ],
        [
            m[0][1] * m[1][2] - m[0][2] * m[1][1],
            -(m[0][0] * m[1][2] - m[0][2] * m[1][0]),
            m[0][0] * m[1][1] - m[0][1] * m[1][0],
        ],
    ]

    adj = [[cof[j][i] for j in range(3)] for i in range(3)]
    return [[d_inv * adj[i][j] % mod for j in range(3)] for i in range(3)]

Cmat = [
    [11, 12, 17],
    [1, 1, 8],
    [18, 19, 16],
]

Pmat = [
    [8, 0, 7],
    [19, 18, 4],
    [22, 19, 1],
]

D = mat_mul(Pmat, mat_inv3(Cmat, MOD), MOD)
print(D)
```

输出：

```text
[[23, 1, 21], [2, 25, 23], [13, 11, 10]]
```

## 本题明文结果

不加空格的恢复结果为：

```text
itwasthebestoftimesitwastheworstoftimesitwastheageofwisdomitwastheageoffoolishnessitwastheepochofbeliefitwastheepochofincredulityitwastheseasonoflightitwastheseasonofdarknessitwasthespringofhopeitwasthewinterofdespairwehadeverythingbeforeuswehadnothingbeforeuswewereallgoingdirecttoheavenwewereallgoingdirecttheotherwayinshorttheperiodwassofarlikethepresentperiodthatsomeofitsnoisiestauthoritiesinsistedonitsbeingreceivedforgodorforevilinthesuperlativedegreeofcomparisononly
```

加空格后为：

```text
it was the best of times it was the worst of times it was the age of wisdom it was the age of foolishness it was the epoch of belief it was the epoch of incredulity it was the season of light it was the season of darkness it was the spring of hope it was the winter of despair we had everything before us we had nothing before us we were all going direct to heaven we were all going direct the other way in short the period was so far like the present period that some of its noisiest authorities insisted on its being received for god or for evil in the superlative degree of comparison only
```

## 答题模板

```text
本题为 3 阶 Hill 密码。先将密文按 3 个字母一组分块，并采用 A=0, B=1, ..., Z=25 的方式映射为模 26 列向量。设解密矩阵为 D，则每组密文向量 C 与明文向量 P 满足 P = D*C (mod 26)。

由于题目没有直接给出密钥，需要利用英文语言特征猜测部分明文。密文开头 LBS MBT RIQ ... 可对应 itw ast heb ...，即 it was the b...，这与《双城记》开头 it was the best ... 相符。

取三组明密文块 LBS/itw、MBT/ast、RIQ/heb，构造密文矩阵 Cmat 和明文矩阵 Pmat。经计算 det(Cmat) mod 26 = 5，且 gcd(5,26)=1，所以 Cmat 在模 26 下可逆。由 Pmat = D*Cmat (mod 26)，可得 D = Pmat*Cmat^(-1) (mod 26)。

计算得到 D = [[23,1,21],[2,25,23],[13,11,10]]。再用该矩阵逐组计算 P = D*C (mod 26)，即可恢复明文。
```

## 注意事项

- 必须统一矩阵方向。本文使用列向量写法：`P = D * C mod 26`。
- 如果使用行向量写法，矩阵需要转置或调整乘法顺序，否则会得到乱码。
- 字母映射默认使用 `A=0` 到 `Z=25`。如果题目使用 `A=1` 到 `Z=26`，结果会完全不同。
- 反推矩阵时，选取的三组密文块必须组成模 26 可逆矩阵。
- 如果 `gcd(det(Cmat), 26) != 1`，需要换另一组三组明密文块。
- 未知密钥且没有任何已知明文时，Hill 密码题通常不能靠纯代数唯一确定答案，需要结合自然语言统计、上下文或题目提示。
- 解密结果出现局部乱码时，优先检查分组位置、矩阵乘法方向、字母映射方式和明文猜测是否一致。

