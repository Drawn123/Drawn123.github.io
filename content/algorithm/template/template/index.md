---
aliases:
  - "/algorithm/solutions/basic-algorithms/2024shandong-a/"
  - "/algorithm/solutions/basic-algorithms/cf-1878e/"
  - "/algorithm/solutions/basic-algorithms/cf-1878d/"
  - "/algorithm/solutions/basic-algorithms/lg-p1314/"
  - "/algorithm/solutions/basic-algorithms/cf-1398c/"
  - "/algorithm/solutions/implementation/cf-1705c/"
  - "/algorithm/solutions/data-structure/abc-287e/"
  - "/algorithm/solutions/data-structure/cf-52c/"
  - "/algorithm/solutions/data-structure/cf-1883d/"
  - "/algorithm/solutions/data-structure/cf-339d/"
  - "/algorithm/solutions/data-structure/trie/lg-p2580/"
  - "/algorithm/solutions/dynamic-programming/memo-dfs/abc-473d/"
  - "/algorithm/solutions/dynamic-programming/memo-dfs/cf-1526c1/"
  - "/algorithm/solutions/dynamic-programming/memo-dfs/cf-1851e/"
  - "/algorithm/solutions/dynamic-programming/memo-dfs/cf-698a/"
  - "/algorithm/solutions/dynamic-programming/memo-dfs/lg-p1004/"
  - "/algorithm/solutions/dynamic-programming/memo-dfs/lg-p11246/"
  - "/algorithm/solutions/dynamic-programming/memo-dfs/lg-p1164/"
  - "/algorithm/solutions/dynamic-programming/memo-dfs/lg-p1278/"
  - "/algorithm/solutions/dynamic-programming/memo-dfs/lg-p1466/"
  - "/algorithm/solutions/dynamic-programming/memo-dfs/lg-p1725/"
  - "/algorithm/solutions/graph-theory/cf-427c/"
  - "/algorithm/solutions/graph-theory/cf-999e/"
  - "/algorithm/solutions/graph-theory/shortest-path/cf-1063b/"
  - "/algorithm/solutions/graph-theory/shortest-path/cf-295b/"
  - "/algorithm/solutions/graph-theory/shortest-path/cf-1473e/"
  - "/algorithm/solutions/graph-theory/topo/cf-1027d/"
  - "/algorithm/solutions/graph-theory/tree/abc479-e/"
  - "/algorithm/solutions/greedy/2024shandong-c/"
  - "/algorithm/solutions/greedy/cf-1249d2/"
  - "/algorithm/solutions/greedy/cf-1526c2/"
  - "/algorithm/solutions/greedy/cf-1779c/"
  - "/algorithm/solutions/greedy/cf-1832c/"
  - "/algorithm/solutions/greedy/sequence-greedy/qoj-23635/"
  - "/algorithm/solutions/math/cf-2260b/"
  - "/algorithm/solutions/math/cf-1475c/"
  - "/algorithm/solutions/math/abc-467d/"
  - "/algorithm/solutions/greedy/cf-1798c/"
  - "/algorithm/solutions/basic-algorithms/binary-search/"
  - "/algorithm/solutions/basic-algorithms/difference/"
  - "/algorithm/solutions/basic-algorithms/prefix-sum/"
  - "/algorithm/solutions/basic-algorithms/reverse-processing/"
  - "/algorithm/solutions/data-structure/ordered-set/"
  - "/algorithm/solutions/data-structure/segment-tree/"
  - "/algorithm/solutions/graph-theory/scc/"
  - "/algorithm/solutions/graph-theory/shortest-path/floyd/"
  - "/algorithm/solutions/graph-theory/shortest-path/layered-graph/"
  - "/algorithm/solutions/greedy/regret-greedy/"
  - "/algorithm/solutions/greedy/sequence-greedy/"
  - "/algorithm/solutions/math/combinatorics/"
  - "/algorithm/solutions/math/computational-geometry/"
  - "/categories/总结--conclusion/"
knowledge_id: "algorithm-template"
url: "/algorithm/template/template/"
title: "ICPC 算法模板"
date: 2025-12-23
lastmod: 2026-11-27
tags:
  - "ICPC"
  - "前缀和 | Prefix Sum"
  - "字典树 | Trie"
  - "线段树 | Segment Tree"
  - "有序集合 | Ordered Set"
  - "强连通分量 | SCC"
  - "分层图最短路 | Layered Shortest Path"
  - "0-1 BFS"
  - "树上差分 | Tree Difference"
  - "背包 | Knapsack"
  - "记忆化搜索 | Memoized DFS"
  - "状压动态规划 | Bitmask DP"
  - "单调队列 | Monotonic Queue"
  - "整除分块 | Division Block"
  - "差分 | Difference Array"
  - "双指针 | Two Pointers"
  - "连通块 | Connected Components"
  - "反悔贪心 | Regret Greedy"
  - "等差数列 | Arithmetic Progression"
  - "等比数列 | Geometric Progression"
  - "值域动态规划 | Value-based DP"
  - "高精度 | Big Integer"
  - "容斥原理 | Inclusion-Exclusion"
  - "最长上升子序列 | LIS"
  - "最长公共子序列 | LCS"
  - "树形动态规划 | Tree DP"
  - "数位动态规划 | Digit DP"
  - "状态机动态规划 | Automaton DP"
  - "最大子段和 | Maximum Subarray"
  - "基环树 | Unicyclic Graph"
  - "多源 BFS | Multi-source BFS"
  - "虚拟点建图 | Virtual Nodes"
  - "贡献法 | Contribution Technique"
  - "交换论证 | Exchange Argument"
  - "最长上升子序列 | LIS"
  - "最长公共子序列 | LCS"
  - "树形 DP | Tree DP"
  - "数位 DP | Digit DP"
  - "结尾分类 DP | Ending-state DP"
  - "容斥原理 | Inclusion-Exclusion"

weight: 1
pinned: true
draft: false
---

[TOC]

> [!NOTE]
>
> **全局代码约定（Global Conventions）**：
>
> 1. **数据类型**：除特殊说明（如显式使用 `__int128`、`double` 或局部位运算变量）外，默认全文代码开头均包含 `#define int long long`。
> 2. **数值上限**：在默认 `long long` 语境下，无穷大 `INF` 统一采用 `1e18`。
> 3. **数组下标**：图论、树形结构及数据结构模板默认采用 **1-based** 下标。
> 4. **输入输出**：默认开启 `ios::sync_with_stdio(false); cin.tie(nullptr);`，`endl` 默认宏替换为 `'\n'`，只换行、不刷新。交互题见[换行与交互题](#换行与交互题)。



## 数据结构

### 一维前缀和与差分

前缀和把区间求和变成两次查询，差分把区间加变成两次单点修改。

$$
pre_i=pre_{i-1}+a_i,\qquad \sum_{i=l}^{r}a_i=pre_r-pre_{l-1}.
$$

对闭区间 $[l,r]$ 加 $w$，只记 `diff[l]+=w`、`diff[r+1]-=w`，最后做一次前缀和。若已有初始数组，先令 `diff[i]=a[i]-a[i-1]`；从零开始统计覆盖次数时，差分数组也从零开始。

#### 例题

##### CF 276C Little Girl and Maximum Sum {#例题cf-276c-little-girl-and-maximum-sum}

[题目链接](https://codeforces.com/contest/276/problem/C)

给定数组和 $q$ 个查询区间，可以先任意重排数组，求所有区间和之和的最大值。$n,q\le2\times10^5$。

**区间固定以后，每个位置被计算的次数也固定了。** 设位置 $i$ 被覆盖 $cnt_i$ 次，答案就是 $\sum a_i cnt_i$。先用差分求覆盖次数，再把两组数同向排序相乘。

若 $x\le y$、$c\le d$，把大数放在大系数上，相比交叉放置增加了

$$
xc+yd-(xd+yc)=(y-x)(d-c)\ge0.
$$

遇到很多次区间求和，最后又把结果加起来，可以先换个方向：**一个元素总共贡献了几次？** 区间重叠只会增加系数，不需要逐个处理区间之间的关系。

```c++
void solve(){
    int n,q;
    cin>>n>>q;
    vector<int> a(n+1),pre(n+2,0),diff(n+2,0);
    for(int i=1;i<=n;i++) cin>>a[i];
    while(q--){
        int l,r;
        cin>>l>>r;
        diff[l]++;
        diff[r+1]--;
    }
    for(int i=1;i<=n;i++) pre[i]=pre[i-1]+diff[i];

    sort(a.begin()+1,a.begin()+n+1);
    sort(pre.begin()+1,pre.begin()+n+1);
    int ans=0;
    for(int i=1;i<=n;i++) ans += a[i]*pre[i];
    cout<<ans<<endl;
}
```

**时间复杂度：**$O(n\log n+q)$。排序只处理 $1\sim n$，不把差分预留的 $n+1$ 位置算进去。

##### CF 1398C Good Subarrays {#example-cf-1398c}

[题目链接](https://codeforces.com/contest/1398/problem/C)

数字串中，统计数位和等于区间长度的子数组数量。每位减一后，条件变成区间和为零，也就是两端前缀和相同。

边扫描边做 `ans+=cnt[cur]`，再增加 `cnt[cur]`。空前缀先计一次，查询一定放在增加计数之前，否则会把空区间算进去。更一般地，区间和为 $k$ 时，查的是 `cnt[cur-k]`。

这里保留数组偏移的写法，前缀和可以为负。每组沿原路径清空访问过的计数，多测总时间为 $O(\sum n)$。


```c++
vector<int> cnt(1e6);
void solve(){
    int n;
    cin>>n;
    string s;
    cin>>s;
    s=" "+s;

    int ans=0;
    int cur=0;
    int of=1e5;
    cnt[0+of]=1;// 空前缀一次
    for(int i=1;i<=n;i++){
        int x=s[i]-'0'-1;
        cur += x;

        ans += cnt[cur+of];
        cnt[cur+of]++;
    }
    cout<<ans<<endl;

    cnt[0+of]=0;
    cur=0;
    for(int i=1;i<=n;i++){
        cur += s[i]-'0'-1;
        cnt[cur+of]=0;
    }

}
```

##### CF 1878D Reverse Madness {#example-cf-1878d}

[题目链接](https://codeforces.com/contest/1878/problem/D)

字符串被若干互不重叠的连续区间覆盖。给出位置 $x$，在所属段 $[L,R]$ 内反转关于中点对称的区间 $[\min(x,L+R-x),\max(x,L+R-x)]$。

每次反转都是交换若干对固定的对称位置，所以操作之间可以合并：同一对交换偶数次还原，奇数次才交换。差分记录覆盖次数，最后只扫各段左半边，覆盖为奇数就交换一次。

普通的区间反转不能这样处理，能合并是因为这里每次操作的对称中心固定。时间复杂度 $O(n+q\log k)$；预处理每个位置所属段后，可以降到 $O(n+q)$。


```c++
void solve(){
    int n,k,q;
    string s;
    cin>>n>>k;
    cin>>s;
    s=" "+s;
    vector<int> l(k+1),r(k+1);
    for(int i=1;i<=k;i++) cin>>l[i];
    for(int i=1;i<=k;i++) cin>>r[i];

    cin>>q;
    vector<int> diff(n+2,0);
    while(q--){
        int x;
        cin>>x;
        int idx=upper_bound(l.begin()+1,l.end(),x)-l.begin()-1;
        int L=l[idx],R=r[idx];
        int a=min(x,L+R-x);
        int b=max(x,L+R-x);

        diff[a]++;
        diff[b+1]--;
    }

    vector<int> pre(n+2,0);
    for(int i=1;i<=n;i++){
        pre[i]=pre[i-1]+diff[i];
    }

    for(int i=1;i<=k;i++){
        int L=l[i],R=r[i];
        int mid=(L+R)/2;

        for(int j=L;j<=mid;j++){
            int m=L+R-j;
            if(pre[j]%2!=0){
                swap(s[j],s[m]);
            }
        }
    }
    cout<<s.substr(1)<<endl;
}
```

##### ABC 444D Many Repunit Sum {#example-abc-444d}

[题目链接](https://atcoder.jp/contests/abc444/tasks/abc444_d)

$a_i$ 表示一个由 $a_i$ 个 `1` 组成的整数，求这些整数的和。$n,a_i\le2\times10^5$。

不用把每个大数造出来。长度为 $a_i$ 的数，会给从个位开始的前 $a_i$ 位各贡献一个 `1`，正好是一次区间加。差分还原出每一列的总和，再从低位到高位处理进位。

这里的下标表示十进制位数。时间复杂度 $O(n+\max a_i)$，最高位之后仍要把剩余进位输出完。

```c++
void solve(){
    int n;
    cin>>n;
    vector<int> a(n);
    int mx=0;
    for(int &x:a){
        cin>>x;
        mx=max(mx,x);
    }
    vector<int> diff(mx+2);
    for(int x:a){
        diff[0]++;
        diff[x]--;
    }
    string ans;
    int pre=0,ad=0;
    for(int i=0;i<mx || ad;i++){
        if(i<mx) pre+=diff[i];
        else pre=0;
        int cur=pre+ad;
        ans.push_back('0'+cur%10);
        ad=cur/10;
    }
    reverse(ans.begin(),ans.end());
    cout<<ans<<endl;
}
```

### 前缀计数差与容斥

区间里两类元素数量相等，可以移项成两个端点的“前缀计数差”相等。三类同时相等，就保存两个独立的差。注意先统计旧状态，再加入当前前缀，并把空前缀算进去。

#### 例题

##### ABC 455E Unbalanced ABC Substrings {#example-abc-455e}

[题目链接](https://atcoder.jp/contests/abc455/tasks/abc455_e)

字符串只含 `A/B/C`，求三种字符出现次数两两不同的非空子串数，$n\le2\times10^5$。没有出现的字符次数为零，也要参与比较。

设 $f_{AB}$ 表示 `A`、`B` 数量相等的子串数，其他同理；$f_{ABC}$ 表示三者相等的子串数。三个“两类相等”事件的任意交集都是“三类相等”，容斥得到

$$
ans=\frac{n(n+1)}2-f_{AB}-f_{AC}-f_{BC}+2f_{ABC}.
$$

用三个单差和一个二元组分别计数即可，时间复杂度 $O(n\log n)$。

```c++
void solve(){
    int n;
    string s;
    cin>>n>>s;
    map<int,int> ab,ac,bc;
    map<pii,int> abc;
    ab[0]=ac[0]=bc[0]=1;
    abc[{0,0}]=1;
    int a=0,b=0,c=0;
    int ans=n*(n+1)/2;
    for(char ch:s){
        a+=(ch=='A');
        b+=(ch=='B');
        c+=(ch=='C');
        ans-=ab[a-b]+ac[a-c]+bc[b-c];
        ans+=2*abc[{a-b,a-c}];
        ab[a-b]++;
        ac[a-c]++;
        bc[b-c]++;
        abc[{a-b,a-c}]++;
    }
    cout<<ans<<endl;
}
```

### 二维前缀和

```c++
for(int i=1;i<=n;i++){
    for(int j=1;j<=m;j++){
        pre[i][j]=pre[i-1][j]+pre[i][j-1]-pre[i-1][j-1]+a[i][j];
    }  
} 
// 查询矩形区域内的前缀和
while(q--){
    int x1,y1,x2,y2;
    cin>>x1>>y1>>x2>>y2;
    cout<<pre[x2][y2]-pre[x2][y1-1]-pre[x1-1][y2]+pre[x1-1][y1-1]<<endl;
}
```

#### 例题

##### ABC 461D Count Subgrid Sum = K {#example-abc-461d}

[题目链接](https://atcoder.jp/contests/abc461/tasks/abc461_d)

给定 $H\times W$ 的 `01` 矩阵，统计元素和为 $K$ 的非空子矩形。$H,W\le500$，允许 $K=0$。

四个边界一起枚举会到 $O(H^2W^2)$。固定上下边界后，把每一列压成一个数，就只剩“一维数组中有多少个区间和为 $K$”。枚举右端点，查询此前出现过多少个 $pre-K$，再加入当前前缀和。

前缀和不超过 $HW$，可以直接用数组计数。每轮只撤销本轮插入的前缀和，连同最初的空前缀一起撤销，避免每次清空整个值域。前缀和为零可能出现多次，不能先把 `cnt[0]` 置零，再继续减它。时间复杂度 $O(H^2W)$。

```c++
void solve(){
    int h,w,k;
    cin>>h>>w>>k;
    vector<string> g(h);
    for(auto &s:g) cin>>s;
    vector<int> cnt(h*w+1);
    int ans=0;
    for(int r1=0;r1<h;r1++){
        vector<int> col(w);
        for(int r2=r1;r2<h;r2++){
            cnt[0]++;
            int pre=0;
            for(int j=0;j<w;j++){
                col[j]+=g[r2][j]-'0';
                pre+=col[j];
                if(pre>=k) ans+=cnt[pre-k];
                cnt[pre]++;
            }
            cnt[0]--;
            pre=0;
            for(int x:col){
                pre+=x;
                cnt[pre]--;
            }
        }
    }
    cout<<ans<<endl;
}
```

### 二维差分

```c++
// diff（差分矩阵）和 pre（结果前缀和矩阵）
vector<vector<int>> diff(n + 2, vector<int>(m + 2, 0));
vector<vector<int>> pre(n + 2, vector<int>(m + 2, 0)); 
// 矩阵内所有的点 +w
void add(int x1,int y1,int x2,int y2,int w){
    diff[x1][y1] += w;
    diff[x1][y2+1] -= w;
    diff[x2+1][y1] -= w;
    diff[x2+1][y2+1] += w;
}
void get(){
    for(int i = 1; i <= n; i++){
        for(int j = 1; j <= m; j++){
            pre[i][j] = pre[i-1][j] + pre[i][j-1] - pre[i-1][j-1] + diff[i][j];
        }
    }
    // 此时的 pre[i][j] 就是差分修改后、你想要的最终原数组
}
```



### 并查集

```c++
struct DSU{
  vector<int> fa,sz;// 父节点，集合大小
  int cnt;
  DSU(int n):fa(n+1),sz(n+1,1),cnt(n){
    for(int i=1;i<=n;i++) fa[i]=i;
  }
  int find(int x){
    if(fa[x]==x) return x;
    return fa[x]=find(fa[x]);
  }
  void merge(int x,int y){
    int fx=find(x),fy=find(y);
    if(fx==fy) return ;
    if(sz[fx]<sz[fy]) swap(fx,fy);
    fa[fy]=fx;
    sz[fx] += sz[fy];
    cnt--;
  }
  bool same(int x,int y){
    return find(x)==find(y);
  }
  // x所在集合的元素个数
  int size(int x){
    return sz[find(x)];// 先找根
  }
};
```

### 扩展域并查集 



### 带权并查集



### 树状数组

- 核心用于维护**可逆的前缀和**（如加减法、异或），**不支持**动态修改下的区间最值（Max / Min）；**不支持**复杂的区间覆盖、乘法等非可逆操作。
- **常见模式、写法与复杂度**

| **使用模式**                  | **维护对象**                          | **修改方式**                                            | **查询方式**                                  | **时间复杂度**                     |
| ----------------------------- | ------------------------------------- | ------------------------------------------------------- | --------------------------------------------- | ---------------------------------- |
| **单点修改 + 区间查询**       | 原数组 $A$                            | `add(x, k)`  位置 $x$ 增加 $k$                          | `range(L, R)`  返回区间 $[L, R]$ 的和         | 修改 $O(\log N)$  查询 $O(\log N)$ |
| **区间修改 + 单点查询**       | 差分数组 $D$  ($D_i = A_i - A_{i-1}$) | `add(L, k)`  `add(R + 1, -k)`  区间 $[L, R]$ 统一加 $k$ | `query(x)`  返回位置 $x$ 的当前真实值 $A_x$   | 修改 $O(\log N)$  查询 $O(\log N)$ |
| **权值树状数组（第 $k$ 小）** | 数值出现频次                          | `add(val, 1)`  插入数值 $val$                           | `kth(k)`  通过内部倍增返回全局第 $k$ 小的数值 | 插入 $O(\log N)$  查询 $O(\log N)$ |

```c++
// 树状数组 (Binary Indexed Tree)
// 时间复杂度：add/query/range/kth 均为 O(log n)
// 提示：下标从 1 开始，范围 [1, n]。kth 传入的 k 代表排名
struct BIT{
    int n;
    vector<int> tr;
    BIT(int n):n(n){
        tr.resize(n+10,0);
    }
    void clear(){
        fill(tr.begin(),tr.end(),0);
    }
    inline int lowbit(int x){
        return x & -x;
    }
    // 单点修改：位置 x 加上 k
    void add(int x,int k){
        if(x<=0) return; 
        while(x<=n){
            tr[x] += k;
            x += lowbit(x);
        }
    }
    // 查询 [1, x] 前缀和
    int query(int x){
        int s=0;
        while(x>0){
            s += tr[x]; 
            x -= lowbit(x);
        }
        return s;
    }
    // 查询 [x, y] 区间和
    int range(int x,int y){
        if(y<x) return 0; 
        x=max(1LL,x); 
        return query(y)-query(x-1);
    }
    // 倍增查询全局第 k 小对应的数值（即下标）
    int kth(int k){
        int s=0;
        int i=1;
        while((i<<1)<=n) i <<= 1; 

        while(i>0){
            if(s+i<=n && tr[s+i]<k){ 
                k -= tr[s+i]; // 先扣除准备跳过的这一块的贡献
                s += i;       // 再移动指针
            }
            i >>= 1;
        }
        return s+1; 
    }
};
```

### 逆序对

逆序对定义为：在序列 $a$ 中，若 $i < j$ 且 $a[i] > a[j]$，则 $(i, j)$ 构成一个逆序对。

#### 归并排序解法

```c++
int find(int l,int r){
  if(l>=r) return 0;
  int ret=0;
  int mid=(l+r)/2;
  ret += find(l,mid);
  ret += find(mid+1,r);
  int i=l,j=mid+1,k=0;
  while(i<=mid && j<=r){
    if(a[i]<=a[j]) temp[k++]=a[i++];
    else{
      temp[k++]=a[j++];
      ret += mid-(i-1);
    }
  }
  while(i<=mid) temp[k++]=a[i++];
  while(j<=r) temp[k++]=a[j++];
  for(int i=l,k=0;i<=r;k++,i++){
    a[i]=temp[k];
  }
  return ret;
}
```

#### 树状数组解法

- **倒序遍历**：从后往前（从 $n$ 到 $1$）依次扫描数组 $a$。
- **查询贡献**：对于当前的 $a[i]$，利用 `query(a[i] - 1)` 查询树状数组中**已加入且严格小于 $a[i]$ 的数字个数**。因为是从后往前扫描，这些已加入的数字下标一定比 $i$ 大，数值又比 $a[i]$ 小，所以刚好构成以 $a[i]$ 为左端点的逆序对。
- **插入状态**：查询完后，用 `add(a[i], 1)` 将 $a[i]$ 的频次加 1，加入树状数组。

*(注：如果数值较大（如 $a[i] \ge 10^9$），需要先离散化；以下代码假设数值在 $1 \sim N$ 范围内，若包含 0 或负数需统一做偏移或离散化。)*

**时间复杂度**：$O(N \log M)$，其中 $N$ 为数组长度，$M$ 为数组元素的最大值（离散化后 $M = N$）

```c++
struct BIT{
    ...
};

void solve(){
    int n=5;
    // 1-based 数组，样例数组为 {5,4,2,6,3}
    vector<int> a={0,5,4,2,6,3};

    // 树状数组的值域边界（假设最大数值为 max_val）
    int max_val=6;
    BIT bit(max_val);

    long long ans=0; // 逆序对总数可能达到 O(N^2)，必须用 long long

    // 倒序遍历数组
    for(int i=n;i>=1;i--){
        // 1. 查询当前树状数组中比 a[i] 严格小的数字个数（区间 [1, a[i]-1] 的和）
        ans += bit.query(a[i]-1);

        // 2. 将当前数值 a[i] 加入树状数组，频次 +1
        bit.add(a[i],1);
    }

    cout << "逆序对数量: " << ans << "\n"; // 共 6 对
}
```



### 线段树

基于分治思想，专用于解决**区间批量修改与区间查询**（如区间加/乘/覆盖、求和/最值/GCD）的数据结构。支持所有满足**结合律**的运算，在 $O(\log N)$ 时间内完成更新与查询。

**常见模式、写法与复杂度**

| **使用模式**           | **维护对象 / 标记**               | **修改方式**                                            | **查询方式**                                  | **时间复杂度**                     | **空间复杂度**           |
| ---------------------- | --------------------------------- | ------------------------------------------------------- | --------------------------------------------- | ---------------------------------- | ------------------------ |
| **基础与复合区间修改** | 区间和 / 最值（加法、乘法、覆盖） | `add(1, L, R, v)`  `mul(1, L, R, v)`  `set(1, L, R, v)` | `sum(1, L, R)`  `mx(1, L, R)` / `mn(1, L, R)` | 修改 $O(\log N)$  查询 $O(\log N)$ | $O(N)$  （开 $4N$ 空间） |

**基础版线段树（SegTree）：支持区间加、区间乘法、区间覆盖（Set）、区间和、区间最大值/最小值。**

```c++
// 计算左子节点与右子节点下标
#define ls(p) (p<<1)
#define rs(p) (p<<1|1)

// 支持单点/区间的加、乘、覆盖与查询
struct SegTree {
    // 节点定义
    struct Node {
        int l,r;                  // 维护的区间左右边界[l,r]
        int sum,mx,mn;           // 区间和、最大值、最小值
        int lazy_add,lazy_mul,lazy_set; // 加法、乘法、覆盖懒标记
        bool has_set;             // 是否存在覆盖标记
        int mxid,mnid;            // 最大值位置、最小值位置
    };

    int n;
    vector<int> arr;
    vector<Node> tree;

    // 构造函数：初始化并建树（a的下标需从1开始）
    SegTree(const vector<int>& a) {
        n=a.size()-1;
        arr=a;
        tree.resize((n+5)<<2); // 开4N空间
        build(1,1,n);
    }

    // 向上更新：由子节点合并出父节点信息
    void push_up(int p) {
        tree[p].sum=tree[ls(p)].sum+tree[rs(p)].sum;

        if(tree[ls(p)].mx>=tree[rs(p)].mx){
            tree[p].mx=tree[ls(p)].mx;
            tree[p].mxid=tree[ls(p)].mxid;
        }
        else{
            tree[p].mx=tree[rs(p)].mx;
            tree[p].mxid=tree[rs(p)].mxid;
        }

        if(tree[ls(p)].mn<=tree[rs(p)].mn){
            tree[p].mn=tree[ls(p)].mn;
            tree[p].mnid=tree[ls(p)].mnid;
        }
        else{
            tree[p].mn=tree[rs(p)].mn;
            tree[p].mnid=tree[rs(p)].mnid;
        }
    }

    // 应用“覆盖”修改
    void apply_set(int p,int val) {
        tree[p].sum=val*(tree[p].r-tree[p].l+1);
        tree[p].mx=tree[p].mn=val;
        tree[p].mxid=tree[p].mnid=tree[p].l; // 覆盖后区间值相同，位置取左端点即可
        tree[p].lazy_set=val;
        tree[p].has_set=true;
        tree[p].lazy_mul=1;     // 清空乘法标记
        tree[p].lazy_add=0;     // 清空加法标记
    }

    // 应用“乘法”修改（val非负情况下）
    void apply_mul(int p,int val) {
        tree[p].sum *= val;

        if(val >= 0) {
            tree[p].mx *= val;
            tree[p].mn *= val;// 若val是负值记得比较后再更新
        } else {
            swap(tree[p].mx,tree[p].mn);
            swap(tree[p].mxid,tree[p].mnid);
            tree[p].mx *= val;
            tree[p].mn *= val;
        }

        if(tree[p].has_set) {
            tree[p].lazy_set *= val;
        }
        else{
            tree[p].lazy_mul *= val;
            tree[p].lazy_add *= val; // 乘法同时影响之前的加法标记
        }
    }

    // 应用“加法”修改
    void apply_add(int p,int val) {
        tree[p].sum+=val*(tree[p].r-tree[p].l+1);
        tree[p].mx+=val;
        tree[p].mn+=val;
        // 加法不改变最大值/最小值位置
        if(tree[p].has_set) {
            tree[p].lazy_set+=val;
        }
        else{
            tree[p].lazy_add+=val;
        }
    }

    // 向下传递标记（优先级：覆盖 > 乘法 > 加法）
    void push_down(int p) {
        if(tree[p].has_set) {
            apply_set(ls(p),tree[p].lazy_set);
            apply_set(rs(p),tree[p].lazy_set);
            tree[p].has_set=false;
        }
        if(tree[p].lazy_mul!=1) {
            apply_mul(ls(p),tree[p].lazy_mul);
            apply_mul(rs(p),tree[p].lazy_mul);
            tree[p].lazy_mul=1;
        }
        if(tree[p].lazy_add!=0) {
            apply_add(ls(p),tree[p].lazy_add);
            apply_add(rs(p),tree[p].lazy_add);
            tree[p].lazy_add=0;
        }
    }

    // 建树
    void build(int p,int l,int r) {
        tree[p]={l,r,0,0,0,0,1,0,false};
        if(l==r) {
            tree[p].sum=tree[p].mx=tree[p].mn=arr[l];
            tree[p].mxid=tree[p].mnid=l;
            return;
        }
        int mid=(l+r)>>1;
        build(ls(p),l,mid);
        build(rs(p),mid+1,r);
        push_up(p);
    }

    // 区间/单点覆盖修改（单点传ql=qr=pos即可）
    void set(int p,int ql,int qr,int val) {
        if(ql<=tree[p].l && tree[p].r<=qr) {
            apply_set(p,val);
            return;
        }
        push_down(p);
        int mid=(tree[p].l+tree[p].r)>>1;
        if(ql<=mid) set(ls(p),ql,qr,val);
        if(qr>mid) set(rs(p),ql,qr,val);
        push_up(p);
    }

    // 区间/单点乘法修改（单点传ql=qr=pos即可）
    void mul(int p,int ql,int qr,int val) {
        if(ql<=tree[p].l && tree[p].r<=qr) {
            apply_mul(p,val);
            return;
        }
        push_down(p);
        int mid=(tree[p].l+tree[p].r)>>1;
        if(ql<=mid) mul(ls(p),ql,qr,val);
        if(qr>mid) mul(rs(p),ql,qr,val);
        push_up(p);
    }

    // 区间/单点加法修改（单点传ql=qr=pos即可）
    void add(int p,int ql,int qr,int val) {
        if(ql<=tree[p].l && tree[p].r<=qr) {
            apply_add(p,val);
            return;
        }
        push_down(p);
        int mid=(tree[p].l+tree[p].r)>>1;
        if(ql<=mid) add(ls(p),ql,qr,val);
        if(qr>mid) add(rs(p),ql,qr,val);
        push_up(p);
    }

    // 区间/单点求和查询（单点传ql=qr=pos即可）
    int sum(int p,int ql,int qr) {
        if(ql<=tree[p].l && tree[p].r<=qr) return tree[p].sum;
        push_down(p);
        int mid=(tree[p].l+tree[p].r)>>1;
        int res=0;
        if(ql<=mid) res+=sum(ls(p),ql,qr);
        if(qr>mid) res+=sum(rs(p),ql,qr);
        return res;
    }

    // 区间/单点最大值查询
    // 返回 {最大值, 最大值位置}
    pii mx(int p,int ql,int qr) {
        if(ql<=tree[p].l && tree[p].r<=qr) return {tree[p].mx,tree[p].mxid};
        push_down(p);
        int mid=(tree[p].l+tree[p].r)>>1;
        if(qr<=mid) return mx(ls(p),ql,qr);
        if(ql>mid) return mx(rs(p),ql,qr);
        pii L=mx(ls(p),ql,qr);
        pii R=mx(rs(p),ql,qr);
        if(L.first>=R.first) return L;
        return R;
    }

    // 区间/单点最小值查询
    // 返回 {最小值, 最小值位置}
    pii mn(int p,int ql,int qr) {
        if(ql<=tree[p].l && tree[p].r<=qr) return {tree[p].mn,tree[p].mnid};
        push_down(p);
        int mid=(tree[p].l+tree[p].r)>>1;
        if(qr<=mid) return mn(ls(p),ql,qr);
        if(ql>mid) return mn(rs(p),ql,qr);
        pii L=mn(ls(p),ql,qr);
        pii R=mn(rs(p),ql,qr);
        if(L.first<=R.first) return L;
        return R;
    }

    /*
    如果不需要求最大值和最小值的位置，可以这样简化：

    1. Node 里删掉 mxid、mnid；
    2. push_up 里直接：
       tree[p].mx=max(tree[ls(p)].mx,tree[rs(p)].mx);
       tree[p].mn=min(tree[ls(p)].mn,tree[rs(p)].mn);
    3. apply_set 里不用设置 mxid、mnid；
    4. apply_mul 里如果只考虑非负数，直接：
       tree[p].mx *= val;
       tree[p].mn *= val;
       如果考虑负数，则先 swap(mx,mn) 再乘；
    5. 查询直接返回 int：

    int mx(int p,int ql,int qr) {
        if(ql<=tree[p].l && tree[p].r<=qr) return tree[p].mx;
        push_down(p);
        int mid=(tree[p].l+tree[p].r)>>1;
        if(qr<=mid) return mx(ls(p),ql,qr);
        if(ql>mid) return mx(rs(p),ql,qr);
        return max(mx(ls(p),ql,qr),mx(rs(p),ql,qr));
    }

    int mn(int p,int ql,int qr) {
        if(ql<=tree[p].l && tree[p].r<=qr) return tree[p].mn;
        push_down(p);
        int mid=(tree[p].l+tree[p].r)>>1;
        if(qr<=mid) return mn(ls(p),ql,qr);
        if(ql>mid) return mn(rs(p),ql,qr);
        return min(mn(ls(p),ql,qr),mn(rs(p),ql,qr));
    }
    */
};

void solve() {
    // 初始数据[1..5]: {1,2,3,4,5}
    vector<int> a={0,1,2,3,4,5}; 
    SegTree seg(a);

    seg.add(1,1,3,2); // 区间加：[3,4,5,4,5]
    seg.add(1,2,2,1); // 单点加：[3,5,5,4,5]
    seg.mul(1,2,4,3); // 区间乘：[3,15,15,12,5]
    seg.set(1,4,5,10);// 区间覆盖：[3,15,15,10,10]

    // 查询[2,5]即{15,15,10,10}
    cout<<"Sum: "<<seg.sum(1,2,5)<<"\n"; // 50
    cout<<"Max: "<<seg.mx(1,2,5).first<<"\n";  // 15
    cout<<"Min: "<<seg.mn(1,2,5).first<<"\n";  // 10
}
```



#### 例题

##### CF 52C Circular RMQ {#example-cf-52c}

[题目链接](https://codeforces.com/contest/52/problem/C)

环形数组上做区间加、区间最小值查询。$l\le r$ 时是一段，$l>r$ 时拆成 $[l,n-1]$ 和 $[0,r]$，两段分别修改，查询取较小值。

输入每行两个数表示查询，三个数表示修改，用 `getline` 和 `stringstream` 区分。原题从 $0$ 编号，读入后把端点加一，接上本节的 `SegTree` 即可。`mn` 返回最小值和位置，这里只取 `.first`。时间复杂度 $O(n+m\log n)$。


```c++
void solve(){
    int n;
    cin>>n;
    vector<int> a(n+1);
    for(int i=1;i<=n;i++) cin>>a[i];

    SegTree seg(a);
    int m;
    cin>>m;
    string line;
    getline(cin,line);

    while(m--){
        int l,r,k;
        string line;
        getline(cin,line);
        stringstream ss(line);
        ss>>l>>r;

        l++;
        r++;
        // 修改
        if(ss>>k){
            if(l<=r){
                seg.add(1,l,r,k);
            }
            else{
                seg.add(1,l,n,k);
                seg.add(1,1,r,k);
            }
        }
        // 查询
        else{
            int ans=1e18;
            // 也可能跨界
            if(l<=r){
                ans=seg.mn(1,l,r).first;
            }
            else{
                ans=min(ans,seg.mn(1,1,r).first);
                ans=min(ans,seg.mn(1,l,n).first);
            }
            cout<<ans<<endl;
        }

    }
}
```

##### CF 339D Xenia and Bit Operations {#example-cf-339d}

[题目链接](https://codeforces.com/contest/339/problem/D)

长度为 $2^n$ 的数组，每轮把相邻两项合并，依次交替做或、异或，单点修改后问最终结果。

整棵计算树固定，叶子高度为 $0$，奇数高度做或，偶数高度做异或。节点需要记录高度，修改后沿祖先重新合并即可。这里维护的是整棵固定计算树的结果，不能把交替操作当成普通的区间结合运算。

建树 $O(2^n)$，每次修改 $O(n)$。


```c++
// 单点覆盖修改，逐层交替或、异或运算
struct SegTree {
    // 节点定义
    struct Node {
        int l,r;
        int sum;
        int h;// 叶子高度为0，向上一层加1
    };

    int n;
    vector<int> arr;
    vector<Node> tree;

    SegTree(const vector<int>& a) {
        n=a.size()-1;
        arr=a;
        tree.resize((n+5)<<2);
        build(1,1,n);
    }

    // 向上更新：由子节点合并出父节点信息
    void push_up(int p) {
        if(tree[p].h&1)
            tree[p].sum=tree[ls(p)].sum|tree[rs(p)].sum;
        else
            tree[p].sum=tree[ls(p)].sum^tree[rs(p)].sum;
    }

    // 建树
    void build(int p,int l,int r) {
        tree[p]={l,r,0,0};
        if(l==r) {
            tree[p].sum=arr[l];
            return;
        }
        int mid=(l+r)>>1;
        build(ls(p),l,mid);
        build(rs(p),mid+1,r);
        tree[p].h=tree[ls(p)].h+1;
        push_up(p);
    }

    // 单点覆盖修改，调用时传ql=qr=pos
    void set(int p,int ql,int qr,int val) {
        if(ql<=tree[p].l && tree[p].r<=qr) {
            tree[p].sum=val;
            return;
        }
        int mid=(tree[p].l+tree[p].r)>>1;
        if(ql<=mid) set(ls(p),ql,qr,val);
        if(qr>mid) set(rs(p),ql,qr,val);
        push_up(p);
    }

};
void solve(){
    int n,m;
    cin>>n>>m;
    int len=1<<n;
    vector<int> a(len+1);
    for(int i=1;i<=len;i++) cin>>a[i];

    SegTree seg(a);
    while(m--){
        int pos,val;
        cin>>pos>>val;
        seg.set(1,pos,pos,val);
        cout<<seg.tree[1].sum<<endl;
    }
}
```

### ST表

**ST表核心定位**：静态数组 + 频繁查询 + 满足可重叠性的区间信息。

- **静态数据**：建表后不可修改（无单点/区间修改）。
- **极速查询**：预处理 $O(N \log N)$，查询 $O(1)$。
- **可重叠性**：信息须满足重叠计算不影响结果，如 $\max$、$\min$、$\gcd$、按位与（&）、按位或（|）。

**DP 预处理（倍增）**

- 定义 $f[i][j]$ 为从 $i$ 开始长度为 $2^j$ 的区间信息 $[i, i+2^j-1]$。

- 拆分为左右两段长为 $2^{j-1}$ 的子区间：左段 $f[i][j-1]$，右段 $f[i+2^{j-1}][j-1]$。

- 转移方程：

  $$f[i][j] = \max\left(f[i][j-1], \; f[i + 2^{j-1}][j-1]\right)$$

**O(1) 区间查询**

- 查询 $[l, r]$ 时，长度 $\text{len} = r - l + 1$，取 $k = \lfloor \log_2(\text{len}) \rfloor$。

- 用两段长为 $2^k$ 的区间前后覆盖：左段 $f[l][k]$，右段 $f[r-2^k+1][k]$。

- 拼合答案：

  $$\text{Ans} = \max\left(f[l][k], \; f[r-2^k+1][k]\right)$$

**位运算查询说明**

- **`query_and(l, r)`**：求区间元素按位与（&），用于判断指定二进制位是否全为 1。
- **`query_or(l, r)`**：求区间元素按位或（|），用于合并统计区间二进制位状态。

```c++
struct ST{
    int n;
    vector<vector<int>>stmax,stmin,stgcd,stand,stor;

    ST(int n,const vector<int>&a):n(n){
        if(n<=0)return;
        int logn=__lg(n)+1;

        stmax.assign(n+1,vector<int>(logn));
        stmin.assign(n+1,vector<int>(logn));
        stgcd.assign(n+1,vector<int>(logn));
        stand.assign(n+1,vector<int>(logn));
        stor.assign(n+1,vector<int>(logn));

        for(int i=1;i<=n;i++){
            stmax[i][0]=a[i];
            stmin[i][0]=a[i];
            stgcd[i][0]=a[i];
            stand[i][0]=a[i];
            stor[i][0]=a[i];
        }

        for(int p=1;p<logn;p++){
            for(int i=1;i+(1<<p)-1<=n;i++){
                int next_idx=i+(1<<(p-1));
                stmax[i][p]=max(stmax[i][p-1],stmax[next_idx][p-1]);
                stmin[i][p]=min(stmin[i][p-1],stmin[next_idx][p-1]);
                stgcd[i][p]=std::gcd(stgcd[i][p-1],stgcd[next_idx][p-1]);
                stand[i][p]=stand[i][p-1]&stand[next_idx][p-1];
                stor[i][p]=stor[i][p-1]|stor[next_idx][p-1];
            }
        }
    }

    int query_max(int l,int r)const{
        int k=__lg(r-l+1);
        return max(stmax[l][k],stmax[r-(1<<k)+1][k]);
    }

    int query_min(int l,int r)const{
        int k=__lg(r-l+1);
        return min(stmin[l][k],stmin[r-(1<<k)+1][k]);
    }

    int query_gcd(int l,int r)const{
        int k=__lg(r-l+1);
        return std::gcd(stgcd[l][k],stgcd[r-(1<<k)+1][k]);
    }

    int query_and(int l,int r)const{
        int k=__lg(r-l+1);
        return stand[l][k]&stand[r-(1<<k)+1][k];
    }

    int query_or(int l,int r)const{
        int k=__lg(r-l+1);
        return stor[l][k]|stor[r-(1<<k)+1][k];
    }
};

void solve(){
    int n=6;
    // 1-based 数组
    vector<int>a={0,12,6,18,9,21,15};

    ST st(n,a);// nlogn

    // 查询闭区间 [2,5]
    int l=2,r=5;

    cout<<"[2, 5] 区间最大值: "<<st.query_max(l,r)<<"\n"; 
    cout<<"[2, 5] 区间最小值: "<<st.query_min(l,r)<<"\n"; 
    cout<<"[2, 5] 区间 GCD  : "<<st.query_gcd(l,r)<<"\n"; 
    cout<<"[2, 5] 区间按位与: "<<st.query_and(l,r)<<"\n"; 
    cout<<"[2, 5] 区间按位或: "<<st.query_or(l,r)<<"\n"; 
}
```



#### 例题

##### CF 1878E Iva & Pav {#example-cf-1878e}

[题目链接](https://codeforces.com/contest/1878/problem/E)

每次给出 $l,k$，找最大的 $r\ge l$，使区间按位与不小于 $k$。固定左端点，向右扩展只会丢失二进制位，结果不会增大，因此可以二分最远合法右端点。

按位前缀计数中，一位在区间内全为 $1$，区间与的这一位才是 $1$。下面沿用这种写法，预处理 $O(30n)$，每次查询 $O(30\log n)$。也可以用上面的 ST 表 `query_and` 查询区间与，将单次询问降到 $O(\log n)$。


```c++
int n,q;
vector<int> a;
vector<vector<int>> pre;// 前i个数的第b位是1的个数

int get(int l,int r){// [l,r]的&值
    int len=r-l+1;
    int res=0;
    for(int b=0;b<30;b++){
        if(pre[r][b]-pre[l-1][b]==len){
            res |= (1<<b);
        }
    }
    return res;
}

void solve(){
    cin>>n;
    a.resize(n+1);
    pre.assign(n+1,vector<int> (30,0));
    for(int i=1;i<=n;i++) cin>>a[i];
    for(int i=1;i<=n;i++){
        for(int b=0;b<30;b++){
            pre[i][b]=pre[i-1][b]+((a[i]>>b)&1);
        }
    }

    cin>>q;
    while(q--){
        int L,k;
        cin>>L>>k;
        int l=L,r=n;
        int ans=-1;
        while(l<=r){
            int mid=(l+r)/2;
            if(get(L,mid)>=k){
                ans=mid;
                l=mid+1;
            }
            else{
                r=mid-1;
            }
        }
        cout<<ans<<" ";
    }
    cout<<endl;
}
```

### 离散化

```c++
struct Trans{
    vector<int> F;
    void init(const vector<int>& A){
        // 可以适当调一下下标从0开始还是从1开始
        for(int i=0;i<A.size();i++) F.push_back(A[i]);
        sort(F.begin(),F.end());
        F.erase(unique(F.begin(),F.end()),F.end());
    }
    // 找到val对应离散化之后的值
    // ！！！注意val这个数必须参加过才能正确查询
    int get(int val){
        int x=lower_bound(F.begin(),F.end(),val)-F.begin()+1;
        return x;
    }
    // 找到第一个>=val的离散化后的值（也就是离散化之后的排名）
    int findhigh(int val){
        int x=lower_bound(F.begin(),F.end(),val)-F.begin()+1;
        return x;
    }
    // 找到最后一个<=val的离散化后的值
    int findlow(int val){
        int x=upper_bound(F.begin(),F.end(),val)-F.begin();
        return x;
    }
    // 把数组A里面的数都替换成离散化之后的结果
    void change(vector<int>& A,int n){
        for(int i=1;i<=n;i++) A[i]=get(A[i]);
    }
    // 取原排名为rank的原数组中的值
    int origin(int rank){
        return F[rank-1];
    }
};
```



### 单调栈

1. 左进右出，大值递增栈，小值递减栈
2. 根据题目要求判断是否加等号 

**STL版单调栈**

```c++
// 1. 右边第一个比当前元素大 (正向遍历 + 出栈记录)
// 原理：栈内维护单调递减。出现更大元素时，栈内比它小的元素依次出栈，它们的右边更大者就是 a[i]
vector<int> nextGreaterElement(const vector<int>& a, int n){
    vector<int> res(n + 1, -1);
    stack<int> st;
    for(int i = 1; i <= n; i++){
        while(!st.empty() && a[st.top()] < a[i]){
            res[st.top()] = a[i]; // 栈顶遇到了右边第一个比它大的 a[i]
            st.pop();
        }
        st.push(i);
    }
    return res;
}

// 2. 右边第一个比当前元素小 (正向遍历 + 出栈记录)
// 原理：栈内维护单调递增。出现更小元素时，栈内比它大的元素依次出栈，它们的右边更小者就是 a[i]
vector<int> nextSmallerElement(const vector<int>& a, int n){
    vector<int> res(n + 1, -1);
    stack<int> st;
    for(int i = 1; i <= n; i++){
        while(!st.empty() && a[st.top()] > a[i]){
            res[st.top()] = a[i]; // 栈顶遇到了右边第一个比它小的 a[i]
            st.pop();
        }
        st.push(i);
    }
    return res;
}

// 3. 左边第一个比当前元素大 (正向遍历 + 入栈前记录)
// 原理：栈内维护单调递减。弹出所有 <= a[i] 的元素，剩下还在栈顶的就是左边第一个严格比它大的
vector<int> prevGreaterElement(const vector<int>& a, int n){
    vector<int> res(n + 1, -1);
    stack<int> st;
    for(int i = 1; i <= n; i++){
        while(!st.empty() && a[st.top()] <= a[i]){
            st.pop(); // 阻挡答案的无用较小元素全部剔除
        }
        if(!st.empty()) res[i] = a[st.top()]; // 剩下的栈顶即为左边第一个更大者
        st.push(i);
    }
    return res;
}

// 4. 左边第一个比当前元素小 (正向遍历 + 入栈前记录)
// 原理：栈内维护单调递增。弹出所有 >= a[i] 的元素，剩下还在栈顶的就是左边第一个严格比它小的
vector<int> prevSmallerElement(const vector<int>& a, int n){
    vector<int> res(n + 1, -1);
    stack<int> st;
    for(int i = 1; i <= n; i++){
        while(!st.empty() && a[st.top()] >= a[i]){
            st.pop(); // 阻挡答案的无用较大元素全部剔除
        }
        if(!st.empty()) res[i] = a[st.top()]; // 剩下的栈顶即为左边第一个更小者
        st.push(i);
    }
    return res;
}
```

**数组模拟单调栈**

```c++
// 1. 右边第一个比当前元素严格大 (vector 模拟数组版本)
// 原理：栈内维护单调递减。出现更大元素时，栈内比它小的元素依次出栈，它们的右边更大者就是 a[i]
vector<int> nextGreaterElement(const vector<int>& a, int n){
    vector<int> res(n + 1, -1);
    vector<int> stk(n + 1); // vector 模拟栈
    int top = 0; // top == 0 表示栈空
    
    for(int i = 1; i <= n; i++){
        while(top > 0 && a[stk[top]] < a[i]){
            res[stk[top]] = a[i]; // 栈顶遇到了右边第一个比它大的 a[i]
            top--; // 出栈
        }
        stk[++top] = i; // 进栈
    }
    return res;
}

// 2. 右边第一个比当前元素严格小 (vector 模拟数组版本)
// 原理：栈内维护单调递增。出现更小元素时，栈内比它大的元素依次出栈，它们的右边更小者就是 a[i]
vector<int> nextSmallerElement(const vector<int>& a, int n){
    vector<int> res(n + 1, -1);
    vector<int> stk(n + 1);
    int top = 0;
    
    for(int i = 1; i <= n; i++){
        while(top > 0 && a[stk[top]] > a[i]){
            res[stk[top]] = a[i]; // 栈顶遇到了右边第一个比它小的 a[i]
            top--; // 出栈
        }
        stk[++top] = i; // 进栈
    }
    return res;
}

// 3. 左边第一个比当前元素严格大 (vector 模拟数组版本)
// 原理：栈内维护单调递减。弹出所有 <= a[i] 的元素，剩下还在栈顶的就是左边第一个严格比它大的
vector<int> prevGreaterElement(const vector<int>& a, int n){
    vector<int> res(n + 1, -1);
    vector<int> stk(n + 1);
    int top = 0;
    
    for(int i = 1; i <= n; i++){
        while(top > 0 && a[stk[top]] <= a[i]){
            top--; // 剔除无用的较小或相等元素
        }
        if(top > 0) res[i] = a[stk[top]]; // 剩下的栈顶即为左边第一个严格更大者
        stk[++top] = i; // 进栈
    }
    return res;
}

// 4. 左边第一个比当前元素严格小 (vector 模拟数组版本)
// 原理：栈内维护单调递增。弹出所有 >= a[i] 的元素，剩下还在栈顶的就是左边第一个严格比它小的
vector<int> prevSmallerElement(const vector<int>& a, int n){
    vector<int> res(n + 1, -1);
    vector<int> stk(n + 1);
    int top = 0;
    
    for(int i = 1; i <= n; i++){
        while(top > 0 && a[stk[top]] >= a[i]){
            top--; // 剔除无用的较大或相等元素
        }
        if(top > 0) res[i] = a[stk[top]]; // 剩下的栈顶即为左边第一个严格更小者
        stk[++top] = i; // 进栈
    }
    return res;
}
```



### 单调队列

**STL版单调队列**

```c++
// 单调队列：滑动窗口最小值 (STL 版本)
// 原理：维护双端队列，队首始终是窗口内最小值，队内元素单调递增
vector<int> slidingWindowMin(const vector<int>& a, int n, int k){
    vector<int> mn;
    deque<int> q; // 存放下标

    for(int i = 1; i <= n; i++){
        // 移除超出窗口左边界 [i-k+1, i] 的下标
        while(!q.empty() && q.front() < i - k + 1){
            q.pop_front();
        }
        // 移除队尾所有大于 a[i] 的元素，保持单调递增
        while(!q.empty() && a[q.back()] > a[i]){
            q.pop_back();
        }
        q.push_back(i);
        // 窗口形成后（i >= k），队首元素对应的值就是最小值
        if(i >= k) mn.push_back(a[q.front()]);
    }
    return mn;
}

// 单调队列：滑动窗口最大值 (STL 版本)
// 原理：维护双端队列，队首始终是窗口内最大值，队内元素单调递减
vector<int> slidingWindowMax(const vector<int>& a, int n, int k){
    vector<int> mx;
    deque<int> q; // 存放下标

    for(int i = 1; i <= n; i++){
        // 移除超出窗口左边界 [i-k+1, i] 的下标
        while(!q.empty() && q.front() < i - k + 1){
            q.pop_front();
        }
        // 移除队尾所有小于 a[i] 的元素，保持单调递减
        while(!q.empty() && a[q.back()] < a[i]){
            q.pop_back();
        }
        q.push_back(i);
        // 窗口形成后（i >= k），队首元素对应的值就是最大值
        if(i >= k) mx.push_back(a[q.front()]);
    }
    return mx;
}
```

**数组模拟单调队列**

```c++
// 单调队列：滑动窗口最小值 (vector 模拟数组版本)
// 原理：用 head 和 tail 指针维护 vector 队列，队首始终是窗口内最小值
vector<int> slidingWindowMin(const vector<int>& a, int n, int k){
    vector<int> mn;
    vector<int> q(n + 1); // vector 模拟队列空间
    int head = 1, tail = 0; // 初始化：head > tail 表示队空

    for(int i = 1; i <= n; i++){
        // 移除超出窗口左边界 [i-k+1, i] 的下标 (队头出队)
        while(head <= tail && q[head] < i - k + 1){
            head++;
        }
        // 移除队尾所有大于 a[i] 的元素，保持单调递增 (队尾出队)
        while(head <= tail && a[q[tail]] > a[i]){
            tail--;
        }
        q[++tail] = i; // 进队尾
        // 窗口形成后（i >= k），队首元素对应的值就是最小值
        if(i >= k) mn.push_back(a[q[head]]);
    }
    return mn;
}

// 单调队列：滑动窗口最大值 (vector 模拟数组版本)
// 原理：用 head 和 tail 指针维护 vector 队列，队首始终是窗口内最大值
vector<int> slidingWindowMax(const vector<int>& a, int n, int k){
    vector<int> mx;
    vector<int> q(n + 1);
    int head = 1, tail = 0; // 初始化：head > tail 表示队空

    for(int i = 1; i <= n; i++){
        // 移除超出窗口左边界 [i-k+1, i] 的下标 (队头出队)
        while(head <= tail && q[head] < i - k + 1){
            head++;
        }
        // 移除队尾所有小于 a[i] 的元素，保持单调递减 (队尾出队)
        while(head <= tail && a[q[tail]] < a[i]){
            tail--;
        }
        q[++tail] = i; // 进队尾
        // 窗口形成后（i >= k），队首元素对应的值就是最大值
        if(i >= k) mx.push_back(a[q[head]]);
    }
    return mx;
}
```



### 有序集合维护区间端点

#### 例题

##### CF 1883D In Love {#example-cf-1883d}

[题目链接](https://codeforces.com/contest/1883/problem/D)

动态插入、删除闭区间，判断是否存在两条不相交的区间。条件恰好为

$$
\min r_i<\max l_i.
$$

若成立，取到这两个端点的区间就不相交，而且不会是同一条区间；若不成立，所有区间都包含 $\max l_i$ 这个公共点。

两个 `multiset` 分别维护左右端点。端点相等仍相交；删除用迭代器，只删掉一个重复值。每次操作 $O(\log q)$。


```c++
void solve(){
    int q;
    cin>>q;
    multiset<int> l,r;
    while(q--){
        int ll,rr;
        char op;
        cin>>op>>ll>>rr;
        if(op=='+'){
            l.insert(ll);
            r.insert(rr);
        }
        else{
            l.erase(l.find(ll));
            r.erase(r.find(rr));
        }
        if(!l.empty() && *r.begin()<*l.rbegin()){
            cout<<"YES"<<endl;
        }
        else{
            cout<<"NO"<<endl;
        }
    }
}
```

### 树的前中后序遍历

**栈模拟树的前后序遍历**

* 前序遍历（根->孩子）

  **思路：**栈弹出时处理节点，然后把孩子**逆序**压入栈（保证最左边的孩子先被弹出处理）

```c++
vector<int> preorder;
vector<int> st={root};
while (!st.empty()) {
    int u = st.back();
    st.pop_back();
    preorder.push_back(u); // 处理根
    
    // 逆序压入孩子（保证正序弹出）
    for (int i=ch[u].size()-1;i>=0;--i) {
        st.push_back(ch[u][i]);
    }
}
```

* 后序遍历（孩子->根）

  **思路：**利用“根 -> 右 -> 左”的遍历，最后把结果**反转**，就变成了“左 -> 右 -> 根”（后序）

```c++
vector<int> order;
vector<int> st={root};
while (!st.empty()) {
    int u=st.back();
    st.pop_back();
    order.push_back(u); // 先记录根
    
    // 这里正序压入孩子即可（出栈顺序无所谓，反正最后要反转）
    for (int v:ch[u]){
        st.push_back(v); 
    }
}
reverse(order.begin(), order.end());
```

* 二叉树的中序遍历（左根右）

  **思路：** 必须用一个指针 `cur` 一路向左走到底，模拟递归的压栈。

```c++
vector<int> inorder;
stack<Node*> st;
Node* cur = root;

while (cur != nullptr || !st.empty()) {
    // 1. 一路向左，把所有左孩子压栈
    while (cur != nullptr) {
        st.push(cur);
        cur = cur->left;
    }
    
    // 2. 弹出最左节点，处理它
    cur = st.top(); st.pop();
    inorder.push_back(cur->val); // 处理根
    
    // 3. 转向右子树（下次循环会处理右子树的左链）
    cur = cur->right;
}
```



## 图论

### 连通块与度数

无向图里，度数表示与这个点相连的边数，一条边给两端的度数各加 $1$，所以

$$
\sum_{u=1}^{n}d_u=2m.
$$

题目描述一整块图的形状时，可以先遍历连通块，统计点数、边数和度数，再判断结构。下面都讨论**无自环、无重边的无向图**。

| 结构 | 判断条件 |
| --- | --- |
| 树 | 连通，且边数等于点数减一 |
| 简单路径 | 单个孤立点；或连通、恰有两个点度数为 $1$，其余点度数为 $2$ |
| 简单环 | 连通，且每个点的度数都为 $2$ |
| 恰有一个环的连通块 | 连通，且边数等于点数；允许环上挂树 |

**边数等于点数，不能直接说明整个连通块就是环。** 三角形外接一个叶子，也满足边数等于点数，但出现了度数为 $1$ 和 $3$ 的点。

#### 例题

##### CF 977E Cyclic Components {#例题cf-977e-cyclic-components}

[题目链接](https://codeforces.com/contest/977/problem/E)

给定无向简单图，统计有多少个连通块本身是简单环，$n,m\le2\times10^5$。

环上的每个点恰好连接前后两个点，因此度数都是 $2$。反过来，连通块里每个点的度数都是 $2$，沿边走一定会回到走过的点，形成一个环。环上各点的两条边已经用完，不可能再连着环外的点，所以整个连通块就是这个环。

用 BFS 遍历每个连通块，检查是否所有点的度数均为 $2$。即使中途发现不满足，也要把这一块遍历完，不能提前退出后让剩下的点被当作新连通块。

```c++
void solve(){
    int n,m;
    cin>>n>>m;
    vector<vector<int>> g(n+1);
    vector<int> d(n+1,0),vis(n+1,0);
    for(int i=0;i<m;i++){
        int u,v;
        cin>>u>>v;
        g[u].push_back(v);
        g[v].push_back(u);
        d[u]++;
        d[v]++;
    }

    int ans=0;
    queue<int> q;
    for(int i=1;i<=n;i++){
        if(vis[i]) continue;
        bool flag=true;
        q.push(i);
        vis[i]=1;
        while(!q.empty()){
            int u=q.front();
            q.pop();
            if(d[u]!=2) flag=false;
            for(int v:g[u]){
                if(vis[v]) continue;
                vis[v]=1;
                q.push(v);
            }
        }
        if(flag) ans++;
    }
    cout<<ans<<endl;
}
```

**时间复杂度：**$O(n+m)$。入队时就标记，避免同一个点重复入队。

### 链式前向星建图

```c++
const int N=1e5+10;// 最大节点数
const int M=2e5+10;// 最大边数（无向图开两倍）
int head[N];
int cnt;

struct edge{
    int to;
    int w;
    int next;
}e[M];

void add(int u,int v,int w){
    e[cnt].to=v;
    e[cnt].w=w;
    e[cnt].next=head[u];
    head[u]=cnt++;
}

void init(int n){
    memset(head,-1,sizeof head);
    cnt=0;
}

void print_neighbors(int u){
    cout<<"节点"<<u<<"的邻居："<<endl;;
    for(int i=head[u];i!=-1;i=e[i].next){
        int v=e[i].to;
        int w=e[i].w;
        cout<<v<<"（权："<<w<<"）"<<endl;;
    }
    cout<<endl;
}

void bfs_graph(int start,int n){
    vector<int> vis(n+1,0);
    queue<int> q;

    q.push(start);
    vis[start]=1;

    cout<<"BFS遍历图的顺序："<<endl;
    while(!q.empty()){
        int u=q.front();
        q.pop();
        cout<<u<<" ";
        for(int i=head[u];i!=-1;i=e[i].next){
            int v=e[i].to;
            if(!vis[v]){
                vis[v]=1;
                q.push(v);
            }
        }
    }
    cout<<endl;
}

void solve(){
    int n=5;
    init(n);

    add(1,2,10);
    add(1,3,5);
    add(2,4,3);
    add(3,4,8);
    add(4,5,2);

    print_neighbors(1);
    bfs_graph(1,n);
}
```



### 最短路

| **算法类型**        | **适用场景**   | **边权限制**           | **时间复杂度**             | **核心思想**                           |
| ------------------- | -------------- | ---------------------- | -------------------------- | -------------------------------------- |
| **朴素 Dijkstra**   | 稠密图（单源） | 非负边权               | $O(n^2)$                   | 贪心：每次找未确定节点的最小值         |
| **堆优化 Dijkstra** | 稀疏图（单源） | 非负边权               | $O(m \log n)$              | 贪心 + 优先队列维护极小值              |
| **Bellman-Ford**    | 通用（单源）   | 可含负权边，可检测负环 | $O(mn)$                    | 动态规划：对所有边松弛 $n-1$ 轮        |
| **SPFA (BF优化)**   | 稀疏图（单源） | 可含负权边，可检测负环 | 平均 $O(km)$，最坏 $O(mn)$ | 队列优化：只将距离变小的节点入队松弛   |
| **Floyd-Warshall**  | 全图（多源）   | 可含负权边，不能有负环 | $O(n^3)$                   | 动态规划：依次以每个点作为中间节点松弛 |



#### Dijkstra

**单源最短路**

**不能处理负权边和负环**

- \(n\le 1000\)、稠密图 → 朴素 Dijkstra \(O(n^2)\)
- n 上万、稀疏图 → **堆优化 Dijkstra \(O(m\log n)\)**

```c++
// 朴素版 稠密图
struct edge{int v,w;};
vector<edge> e[N];
int d[N],vis[N];
void dijkstra(int s){
  	// 初始化距离
  	for(int i=0;i<=n;i++) d[i]=inf;
  	d[s]=0;
  	// 枚举次数（n-1次找到剩下n-1个点的最小距离）
  	for(int i=1;i<n;i++){
    	int u=0;
    	// 枚举点（未确定最小距离的点中找距离最小的）
    	for(int j=1;j<=n;j++){
      		if(!vis[j]&&d[j]<d[u]) u=j;
    	}
        if(u==0 || d[u]==inf) break;// 剩余点不连通
   		vis[u]=1;// 已经确定当前点的最小距离
    	// 枚举邻边
    	for(auto ed:e[u]){
      		int v=ed.v,w=ed.w;
      		if(d[v]>d[u]+w) d[v]=d[u]+w;
    	}
  	}
}

// 堆优化版 稀疏图
// Dijkstra 堆优化：单源最短路，适用于非负权图
// 原理：贪心 + 优先队列，每次取出距离最小的节点进行松弛
struct edge{int v,w;};
vector<edge> e[N];
int d[N],vis[N];
#define pii pair<int,int>  // 距离 节点编号
priority_queue<pii,vector<pii>,greater<pii>> q;

void dijkstra(int s){
    for(int i=0;i<=n;i++) d[i]=inf;
 	d[s]=0;
  	q.push({0,s});
    
  	while(!q.empty()){
    	auto t=q.top();q.pop();
    	int u=t.second;
      
    	if(vis[u]) continue;
    	vis[u]=1;
      
    	for(auto ed:e[u]){
      		int v=ed.v,w=ed.w;
      		if(d[v]>d[u]+w){
        		d[v]=d[u]+w;
        		q.push({d[v],v});
      		}
    	}
  	}
}
```

* 稠密图边数 m 接近 $n^2$
* 稀疏图边数 m 远小于 $n^2$

如果要输出路径，可以记录前驱点，也就是父亲节点，然后进行路径回溯 

```c++
#define pii pair<int,int>

int n,m;
struct p{
    int v,w;
};
vector<vector<p>> g;

void solve(){
    cin>>n>>m;
    g.resize(n+1,vector<p> ());
    for(int i=0;i<m;i++){
        int u,v,w;
        cin>>u>>v>>w;
        if(v==u) continue;
        g[u].push_back({v,w});
        g[v].push_back({u,w});
    }

    priority_queue<pii,vector<pii>,greater<pii>> q;
    vector<int> fa(n+1,-1);
    vector<int> dis(n+1,1e18);
    vector<int> vis(n+1,0);
    dis[1]=0;
    q.push({0,1});

    while(!q.empty()){
        auto [d,u]=q.top();
        q.pop();
        
        if(vis[u]) continue;
        vis[u]=1;// .

        for(auto [v,w]:g[u]){
            if(dis[v]>dis[u]+w){
                dis[v]=dis[u]+w;
                fa[v]=u;
                q.push({dis[v],v});
            }
        }
        
    }
    if(dis[n]==1e18){
        cout<<-1<<endl;
        return ;
    }
    
    // 路径回溯
    vector<int> path;
    for(int v=n;v!=-1;v=fa[v]){
        path.push_back(v);
    }
    reverse(path.begin(),path.end());
    for(auto x:path){
        cout<<x<<" ";
    }
    cout<<endl;
}
```



**如果要从点1到n的路径：**

```c++
int n,m;
struct p{
    int v,w;
};
vector<vector<p>> g;

void solve(){
    cin>>n>>m;
    g.resize(n+1,vector<p> ());
    for(int i=0;i<m;i++){
        int u,v,w;
        cin>>u>>v>>w;
        if(v==u) continue;
        g[u].push_back({v,w});
        g[v].push_back({u,w});
    }

    priority_queue<pii,vector<pii>,greater<pii>> q;
    vector<int> fa(n+1,-1),dis(n+1,1e18),vis(n+1,0);
    dis[1]=0;
    q.push({0,1});

    while(!q.empty()){
        auto [d,u]=q.top();
        q.pop();
        
        if(vis[u]) continue;
        vis[u]=1;// .

        for(auto [v,w]:g[u]){
            if(dis[v]>dis[u]+w){
                dis[v]=dis[u]+w;
                fa[v]=u;
                q.push({dis[v],v});
            }
        }
        
    }
    if(dis[n]==1e18){
        cout<<-1<<endl;
        return ;
    }
    vector<int> path;
    for(int v=n;v!=-1;v=fa[v]){
        path.push_back(v);
    }
    reverse(path.begin(),path.end());
    for(auto x:path){
        cout<<x<<" ";
    }
    cout<<endl;
}
```



#### 虚拟点压缩稠密边

##### 例题

###### ABC 463E Roads and Gates {#example-abc-463e}

[题目链接](https://atcoder.jp/contests/abc463/tasks/abc463_e)

有 $n$ 个城市、$m$ 条无向正权道路，任意 $i,j$ 之间还可以花费 $X_i+X_j+Y$ 传送。求城市 $1$ 到其他城市的最短时间，$n,m\le2\times10^5$。

完全图的边权能拆成“只与起点有关 + 公共代价 + 只与终点有关”，就不必真的建 $n^2$ 条边。增加两个虚拟点 $A,B$，建

$$i\xrightarrow{X_i}A\xrightarrow{Y}B\xrightarrow{X_j}j.$$

每次传送都能对应这条三段路径，反过来也一样，且费用相同。原道路照常保留，新增边必须按上述方向建。点边数降为 $O(n+m)$ 后跑 Dijkstra，时间复杂度 $O((n+m)\log n)$。

```c++
void solve(){
    int n,m,y;
    cin>>n>>m>>y;
    vector<vector<pii>> g(n+3);
    while(m--){
        int u,v,t;
        cin>>u>>v>>t;
        g[u].push_back({v,t});
        g[v].push_back({u,t});
    }
    int A=n+1,B=n+2;
    for(int i=1;i<=n;i++){
        int x;
        cin>>x;
        g[i].push_back({A,x});
        g[B].push_back({i,x});
    }
    g[A].push_back({B,y});
    vector<int> dis(n+3,1e18),vis(n+3);
    priority_queue<pii,vector<pii>,greater<pii>> q;
    dis[1]=0;
    q.push({0,1});
    while(!q.empty()){
        auto [d,u]=q.top();q.pop();
        if(vis[u]) continue;
        vis[u]=1;
        for(auto [v,w]:g[u]) if(dis[v]>d+w){
            dis[v]=d+w;
            q.push({dis[v],v});
        }
    }
    for(int i=2;i<=n;i++) cout<<dis[i]<<" ";
    cout<<endl;
}
```

#### 分层图最短路

当最短路还受“最多使用 $k$ 次免费机会”等限制时，把点拆成 $(u,p)$：当前在 $u$，已使用 $p$ 次机会。

以 [P4568 飞行路线](https://www.luogu.com.cn/problem/P4568) 为例，城市编号为 $0\sim n-1$，航线双向。普通经过 $(u,v,w)$ 时，同层转移并加 $w$；使用免费机会时，转移到下一层，费用不变。无需显式建出所有层，扩展状态时枚举原图边即可。

终点取所有层的最小值；Dijkstra 第一次弹出任意终点状态时也可以直接返回。要求转移费用非负，时间复杂度 $O((k+1)(n+m)\log((k+1)n))$。

```c++
int n,m,k;
int s,t;
struct p{
    int v,w;
};
vector<vector<p>> g;
struct S{
    int d,u,p;// 距离 节点编号 使用的免费次数
    bool operator>(const S& other)const{
        return d>other.d;
    };
};

void solve(){
    cin>>n>>m>>k;
    cin>>s>>t;
    g.assign(n+1,vector<p>());
    for(int i=0;i<m;i++){
        int u,v,w;
        cin>>u>>v>>w;
        g[u].push_back({v,w});
        g[v].push_back({u,w});
    }
    vector dis(n+1,vector<int>(k+1,1e18));
    priority_queue<S,vector<S>,greater<S>> q;

    dis[s][0]=0;
    q.push({0,s,0});

    while(!q.empty()){
        auto [d,u,p]=q.top();
        q.pop();

        if(d>dis[u][p]) continue;// vis

        if(u==t){
            cout<<d<<endl;
            return ;
        }

        for(auto [v,w]:g[u]){
            // 不使用免费机会 同层
            if(dis[v][p]>dis[u][p]+w){
                dis[v][p]=dis[u][p]+w;
                q.push({dis[v][p],v,p});
            }
            // 使用免费机会 下一层
            if(p+1<=k && dis[v][p+1]>dis[u][p]){
                dis[v][p+1]=dis[u][p];
                q.push({dis[v][p+1],v,p+1});
            }
        }
    }

    int ans=1e18;
    for(int i=0;i<=k;i++){
        ans=min(ans,dis[t][i]);
    }
    cout<<ans<<endl;
}
```

##### 例题

###### CF 1473E Minimum Path {#example-cf-1473e}

[题目链接](https://codeforces.com/contest/1473/problem/E) · [官方题解](https://codeforces.com/blog/entry/86827)

路径代价为边权和减去最大边，再加上最小边。这里允许重复经过点或边，不能额外限制为简单路径。把它看成一次免费机会和一次加倍机会：固定路径时，免费用在最大边，加倍用在最小边，恰好得到原代价。

用两位 `mask` 记录两次机会是否已经使用，每条边可以不用机会、仅免费、仅加倍、两次一起用，代价分别为 $w,0,2w,w$。两次可以用在同一条边，所以单边路径也能覆盖。终点必须取状态 $3$，表示两次机会都恰好用过。

当路径费用包含“减去最大值、加上最小值”这类项时，可以先想能否改写为有限次特殊操作，再把使用情况加入状态。时间复杂度 $O((n+m)\log n)$。


```c++
int n,m;
struct Edge{
    int v,w;
};
struct Node{
    int u,mask,dis;
    bool operator>(const Node& other)const{
        return dis>other.dis;
    };
};

void solve(){
    cin>>n>>m;
    vector<vector<Edge>> g(n+1);
    for(int i=0;i<m;i++){
        int u,v,w;
        cin>>u>>v>>w;
        g[u].push_back({v,w});
        g[v].push_back({u,w});
    }

    vector<vector<int>> dis(n+1,vector<int>(4,1e18));
    priority_queue<Node,vector<Node>,greater<Node>> q;

    dis[1][0]=0;
    q.push({1,0,0});

    while(!q.empty()){
        auto [u,mask,d]=q.top();
        q.pop();

        if(d>dis[u][mask]) continue;

        for(auto e:g[u]){
            int v=e.v;
            int w=e.w;
            for(int i=0;i<4;i++){
                // 用过了就不能再用了
                if((mask&i)!=0) continue;
                // 使用之后的新状态
                int nxt=mask | i;

                int cost=w;
                if(i&1) cost -= w;// 免费卡
                if(i&2) cost += w;// 加倍卡

                if(dis[u][mask]+cost<dis[v][nxt]){
                    dis[v][nxt]=dis[u][mask]+cost;
                    q.push({v,nxt,dis[v][nxt]});
                }

            }
        }

    }

    for(int i=2;i<=n;i++){
        cout<<dis[i][3]<<" ";
    }
    cout<<endl;
}
```

#### 非空最短环

[ABC 191E Come Back Quickly](https://atcoder.jp/contests/abc191/tasks/abc191_e)：对有向正权图中的每个点，求从它出发、至少经过一条边再返回的最短距离，不存在输出 $-1$。

以 $i$ 为起点时，不设置 `dis[i]=0`，改为先用所有出边初始化距离，再跑 Dijkstra。这样 `dis[i]` 必须实际走过边才会被更新，自环和重边也都能处理。

时间复杂度 $O(n(n+m)\log(n+m))$。

```c++
void solve(){
    int n,m;
    cin>>n>>m;
    vector<vector<pii>> g(n+1,vector<pii>());
    for(int i=0;i<m;i++){
        int u,v,w;
        cin>>u>>v>>w;
        g[u].push_back({v,w});
    }
    for(int i=1;i<=n;i++){
        vector<int> dis(n+1,1e18),vis(n+1,0);

        priority_queue<pii,vector<pii>,greater<pii>> q;

        // 先走一条出边，排除长度为0的空路径
        for(auto [v,w]:g[i]){
            if(dis[v]>w){
                dis[v]=w;
                q.push({dis[v],v});
            }
        }

        while(!q.empty()){
            auto [d,u]=q.top();
            q.pop();
            if(vis[u]) continue;
            vis[u]=1;
            for(auto [v,w]:g[u]){
                if(dis[v]>dis[u]+w){
                    dis[v]=dis[u]+w;
                    q.push({dis[v],v});
                }
            }
        }
        if(dis[i]==1e18){
            cout<<-1<<endl;
        }
        else cout<<dis[i]<<endl;
    }
}
```

#### Floyd

**多源最短路**

**不能处理负环（最短路得存在），可以处理负权边和检测负环**

只要最后存在任意一个节点 i 使得 `dis[i][i]<0 ` 就说明图中存在负权环

加上 `if(d[i][k]<1e18 && d[k][j]<1e18)` 判断：防止负权边错误更新两个不可达的点

时间复杂度为 $O(n^3)$ 

```c++
// 初始化
for(int i=1;i<=n;i++){
    for(int j=1;j<=n;j++){
        d[i][j]=1e18;
        if(i==j) d[i][j]=0;
    }
}
// 读入邻接矩阵

// floyed
for(int k=1;k<=n;k++){// 先枚举每一个中间点
    for(int i=1;i<=n;i++){
        for(int j=1;j<=n;j++){
            if(d[i][k]<1e18 && d[k][j]<1e18){
           		d[i][j]=min(d[i][j],d[i][k]+d[k][j]);     
            }
        }
    }
}
```

##### Floyd 传递闭包

二元关系具有传递性，通过传递性判断更多元素之间的关系被称为传递闭包

**$i$ 能到达 $j$**，当且仅当：

1. $i$ **原本就能直接到达** $j$；
2. **或者**： $i$ **能够到达中转点** $k$，**并且** 中转点 $k$ **能够到达** $j$。

```c++
int d[N][N];
int n,m;
void solve(){
    cin>>n>>m;
    for(int i=1;i<=n;i++) d[i][i]=1;
    for(int i=1;i<=m;i++){
        int x,y;
        cin>>x>>y;
        d[x][y]=d[y][x]=1;
    }
    for(int k=1;k<=n;k++){
        for(int i=1;i<=n;i++){
            if(!d[i][k]) continue;
            for(int j=1;j<=n;j++){
                d[i][j] |= d[i][k]&d[k][j];
            }
        }
    }
}
```

例如，可以用 floyd 传递闭包解决**拓扑排序**问题，给出了每个人的后代信息，要求输出一个序列，使得每个人的后辈都比那个人后列出。

- **错误做法**：将传递闭包的偏序关系直接传给 `sort` 比较，并在两元素无亲缘关系时写了 `return a < b`。
- **正确做法**：跑完传递闭包后**统计每个点能到达的节点总数（包含自己）**，长辈的可达点数必然大于后辈，按**可达点数从大到小排序**即可。

**错误原因**

原逻辑认为“无长辈/后辈关系时谁前谁后都可以”，于是用 `return a < b` 强行指定顺序。但这破坏了 `sort` 必须满足的**传递性**（Strict Weak Ordering）。

例如：若 $A$ 与 $B$ 无关系（判定 $A < B$），$B$ 与 $C$ 无关系（判定 $B < C$），`sort` 会推导 $A < C$；但若图中恰好存在 $C \to A$ 的长辈关系，代码又会根据 `d[C][A] == 1` 判定 $C < A$（即 $A > C$）。这构成了 $A < B < C < A$ 的逻辑矛盾，导致 `sort` 内部逻辑错误。

```c++
const int N=110;
int d[N][N];
int cnt[N];
int n;

void solve(){
    memset(d,0,sizeof(d));
    memset(cnt,0,sizeof(cnt));

    cin>>n;
    for(int i=1;i<=n;i++){
        d[i][i]=1;
        int c;
        while(cin>>c && c!=0){
            d[i][c]=1;
        }
    }

    for(int k=1;k<=n;k++){
        for(int i=1;i<=n;i++){
            if(!d[i][k]) continue;
            for(int j=1;j<=n;j++){
                d[i][j] |= d[i][k]&d[k][j];
            }
        }
    }

    vector<int> p(n);
    for(int i=1;i<=n;i++){
        p[i-1]=i;
        for(int j=1;j<=n;j++){
            if(d[i][j]) cnt[i]++;
        }
    }

    sort(p.begin(),p.end(),[&](int a,int b){
        if(cnt[a]!=cnt[b]) return cnt[a]>cnt[b];
        return a<b;
    });

    for(int i=0;i<n;i++){
        cout<<p[i]<<" ";
    }
    cout<<endl;
}
```

##### 例题

###### CF 295B Greg and Graph {#example-cf-295b}

[题目链接](https://codeforces.com/contest/295/problem/B)

依次删除点，每次删除前求剩余点之间的最短路之和。删点会使最短路变长，不容易直接维护，可以倒过来加点。

加入 $u$ 时，以它作为新的中转点，执行一轮 Floyd。**更新距离时枚举所有点对，求和时才限制两端已经加入。** 未加入点的距离也要保留经过已有中转点的结果，否则它以后加入时会漏掉路径。

答案按加入顺序倒着存回原位置。时间复杂度 $O(n^3)$。


```c++
void solve(){
    int n;
    cin>>n;
    vector d(n+1,vector<int> (n+1,0));
    for(int i=1;i<=n;i++){
        for(int j=1;j<=n;j++){
            cin>>d[i][j];
        }
    }
    vector<int> x(n+1);
    for(int i=1;i<=n;i++) cin>>x[i];

    vector<int> vis(n+1,0);
    vector<int> ans(n+1);
    // floyed
    for(int k=n;k>=1;k--){
        int u=x[k];
        vis[u]=1;

        for(int i=1;i<=n;i++){
            for(int j=1;j<=n;j++){
                d[i][j]=min(d[i][j],d[i][u]+d[u][j]);
            }
        }
        int sum=0;
        for(int i=1;i<=n;i++){
            for(int j=1;j<=n;j++){
                if(vis[i] && vis[j]) sum += d[i][j];
            }
        }
        ans[k]=sum;
    }

    for(int i=1;i<=n;i++){
        cout<<ans[i]<<" ";
    }
    cout<<endl;
}
```

#### Bellman-Ford

**单源最短路**

**不能在负环图上求最短路，可以检测负环**

每一轮对每一条边进行松弛操作，当某一轮不再有松弛操作出现时停止，这里轮次 k 指的是最多经过 k 条边两点之间的最短距离，显然最多只有 n-1 轮（没有负环情况下）

**推广：可以判断某个点出发能不能到达负环**

没有负环，松弛操作轮数必然 <=n - 1 ，如果发现从点  A 出发，第 n 轮时松弛操作依然存在，说明从 A 出发能够到达负环

时间复杂度为 $O(m\times n)$

```c++
struct Edge{
    int u,v,w;
};
vector<Edge> g;

void bellman_ford(int n,int s){
    vector<int> d(n+1,1e18);
    d[s]=0;

    for(int i=1;i<n;i++){
        bool flag=0;
        for(auto e:g){
            int u=e.u,v=e.v,w=e.w;
            if(d[u]!=1e18 && d[v]>d[u]+w){
                d[v]=d[u]+w;
                flag=1;
            } 
        }
        if(!flag) break;
    }
    // 第n轮判断负环
    for(auto e:g){
        if(d[e.u]!=1e18 && d[e.v]>d[e.u]+e.w){
            cout<<"NO"<<endl;// 存在负环
            return ;
        }
    }
    for(int i=1;i<=n;i++){
        if(d[i]==1e18) cout<<-1<<" ";
        else cout<<d[i]<<" ";
    }
    cout<<endl;
}
```



#### SPFA

**Bellman-Ford算法的优化版：**只有上一轮松驰过的节点、距离变小的节点才有可能引起下一轮松弛操作，用一个队列维护刚刚哪些节点的距离变小了即可

用cnt数组检测从一个起点能不能走到负环，cnt数组表示路径上的边数

**时间复杂度为 $O(nm)$** 

**如果想判断整张图有没有负环，需要设置虚拟源点，**到其他所有点的边权为 0 ，判定条件改为 `cnt[v]>=n+1`

```c++
struct Edge{
    int v,w;
};
vector<vector<Edge>> g;

void spfa(int n,int s){
    vector<int> d(n+1,1e18);
    vector<int> vis(n+1,0);// 记录是否在队列里面 
    vector<int> cnt(n+1,0);// 记录路径上的边数
    queue<int> q;

    d[s]=0,vis[s]=1;
    q.push(s);

    while(!q.empty()){
        int u=q.front();q.pop();
        vis[u]=0;

        for(auto e:g[u]){
            int v=e.v,w=e.w;
            if(d[v]>d[u]+w){
                d[v]=d[u]+w;
                // 只要发生松弛，计数就增加（无论 v 是否在队列中）
                cnt[v]=cnt[u]+1; // 记录从起点到 v 的最短路包含的边数
                if (cnt[v]>=n){   // 存在负环
                    cout<<"NO"<<endl;
                    return;
                }

                // 只有不在队列时才入队
                if(!vis[v]){
                    q.push(v);
                    vis[v]=1;
                }
            }
        }
    }
    for(int i=1;i<=n;i++){
        if(d[i]==1e18) cout<<-1<<" ";
        else cout<<d[i]<<" ";
    }
    cout<<endl;
}
```



#### 差分约束

将每个约束 $x_v-x_u\le w$ 改写为 $x_v\le x_u+w$，连有向边 $u\to v$，边权为 $w$。

新增虚拟源点 $0$，向所有变量连权为 $0$ 的边，跑 SPFA。若无负环，最短距离满足每条边对应的不等式，就是一组可行解；若有负环，沿环累加会得到 $0<0$，无解。

例题：[P5960 差分约束](https://www.luogu.com.cn/problem/P5960)。图中共有 $n+1$ 个点，`cnt[v]` 记录松弛路径的边数，达到 $n+1$ 即判负环。最坏时间复杂度 $O(n(n+m))$。

```c++
int n,m;
struct p{
    int v,w;
};
vector<vector<p>> g;

void solve(){
    cin>>n>>m;
    g.assign(n+1,vector<p>());

    for(int i=0;i<m;i++){
        int u,v,w;
        cin>>v>>u>>w;
        g[u].push_back({v,w});
    }

    for(int i=1;i<=n;i++){
        g[0].push_back({i,0});
    }

    vector<int> d(n+1,1e18),vis(n+1,0),cnt(n+1,0);
    queue<int> q;
    d[0]=0;
    vis[0]=1;
    q.push(0);

    while(!q.empty()){
        int u=q.front();
        q.pop();
        vis[u]=0;

        for(auto [v,w]:g[u]){
            if(d[v]>d[u]+w){
                d[v]=d[u]+w;

                cnt[v]=cnt[u]+1;
                if(cnt[v]>=n+1){
                    cout<<"NO"<<endl;
                    return ;
                }
                if(!vis[v]){
                    q.push(v);
                    vis[v]=1;
                }
            }
        }
    }

    for(int i=1;i<=n;i++){
        cout<<d[i]<<' ';
    }
    cout<<endl;

}
```

### 反向建图与可达性筛点

问“哪些点能走到 $t$”，就把边反过来，从 $t$ 搜索。题目还限制路径上的点时，先把资格判定完成，再在保留下来的点中求最短路。

#### 例题

##### P2296 寻找道路 {#example-lg-p2296}

[题目链接](https://www.luogu.com.cn/problem/P2296)

有向图边权为 $1$，求 $s$ 到 $t$ 的最短路，要求路径上每个点的所有出边终点都能到达 $t$。终点没有出边，图中允许重边、自环。

反图 BFS 得到 `vis[u]`：$u$ 在原图能否到达 $t$。再令 `ok[u]` 表示自身可达，且所有出边终点都满足 `vis`。最后只经过 `ok` 点跑 BFS。

“能到达终点”在原图中判定，不能反复剥掉不满足 `ok` 的点；一个邻点本身不能出现在答案路径上，并不等于它在原图中走不到终点。重边、自环不会影响正确性，也无需专门去重。时间复杂度 $O(n+m)$。

```c++
void solve(){
    int n,m;
    cin>>n>>m;
    vector<vector<int>> g(n+1),rg(n+1);
    while(m--){
        int u,v;
        cin>>u>>v;
        g[u].push_back(v);
        rg[v].push_back(u);
    }
    int s,t;
    cin>>s>>t;
    vector<int> vis(n+1),ok(n+1),dis(n+1,-1);
    queue<int> q;
    vis[t]=1;
    q.push(t);
    while(!q.empty()){
        int u=q.front();q.pop();
        for(int v:rg[u]) if(!vis[v]){
            vis[v]=1;
            q.push(v);
        }
    }
    for(int u=1;u<=n;u++){
        ok[u]=vis[u];
        for(int v:g[u]) if(!vis[v]) ok[u]=0;
    }
    if(!ok[s]){
        cout<<-1<<endl;
        return;
    }
    dis[s]=0;
    q.push(s);
    while(!q.empty()){
        int u=q.front();q.pop();
        for(int v:g[u]) if(ok[v] && dis[v]==-1){
            dis[v]=dis[u]+1;
            q.push(v);
        }
    }
    cout<<dis[t]<<endl;
}
```

### 拓扑排序

```c++
const int N=2e5+10;
int n,m;
vector<int> g[N];
int in[N];
vector<int> topo;
// Kahn 拓扑排序
// 时间复杂度：O(n+m)
// 若图中存在环，返回 false
bool topo_sort(){
    queue<int> q;
    for(int i=1;i<=n;i++){
        if(in[i]==0){
            q.push(i);
        }
    }
    while(!q.empty()){
        int u=q.front();
        q.pop();
        topo.push_back(u);
        for(int v:g[u]){
            if(--in[v]==0){
                q.push(v);
            }
        }
    }
    return (int)topo.size()==n;
}
void solve(){
    cin>>n>>m;

    for(int i=1;i<=m;i++){
        int u,v;
        cin>>u>>v;
        g[u].push_back(v);
        in[v]++;
    }
    if(!topo_sort()){
        cout<<-1<<endl;
        return;
    }
    for(int x:topo){
        cout<<x<<" ";
    }
    cout<<endl;
}
```


#### DAG 路径计数

例题：[P4017 最大食物链计数](https://www.luogu.com.cn/problem/P4017)。边由被捕食者指向捕食者，统计从入度为 $0$ 的生产者到出度为 $0$ 的消费者的路径条数，模 $80112002$。这里的“最大”指链无法继续延伸，并非只统计长度最长的链。

`dp[u]` 表示从任意源点到 $u$ 的路径数。所有源点初始化为 $1$，按拓扑序将 `dp[u]` 累加给后继，最后汇总所有汇点。图必须无环，时间复杂度 $O(n+m)$。

```c++
const int MOD=80112002;
const int N=5e5+10;
int dp[N],in[N],out[N];
int n,m;
vector<int> g[N];

// 拓扑排序 动态规划
// dp[i]表示从任意生产者到i的食物链数量

void solve(){
    cin>>n>>m;
    for(int i=1;i<=m;i++){
        int u,v;
        cin>>u>>v;
        g[u].push_back(v);
        in[v]++;
        out[u]++;
    }

    queue<int> q;
    for(int i=1;i<=n;i++){
        if(in[i]==0){
            q.push(i);
            dp[i]=1;
        }
    }

    while(!q.empty()){
        int u=q.front();
        q.pop();
        for(auto v:g[u]){
            dp[v]=(dp[v]+dp[u])%MOD;
            in[v]--;
            if(in[v]==0){
                q.push(v);
            }
        }
    }

    int ans=0;
    for(int i=1;i<=n;i++){
        if(out[i]==0){
            ans=(ans+dp[i])%MOD;
        }
    }
    cout<<ans<<endl;
}
```

#### 例题

##### P1137 旅行计划 {#example-lg-p1137}

[题目链接](https://www.luogu.com.cn/problem/P1137)

有向无环图中，对每个点求以它为终点的最长路径点数。可以任选起点，$n\le10^5,m\le2\times10^5$。

`dp[u]` 表示答案，初始全部为 $1$，因为单点也是一条路径。按拓扑序处理边 $u\to v$，转移 `dp[v]=max(dp[v],dp[u]+1)`。等到 $v$ 入度归零时，所有前驱的贡献已经算完。时间复杂度 $O(n+m)$。

```c++
void solve(){
    int n,m;
    cin>>n>>m;
    vector<vector<int>> g(n+1);
    vector<int> in(n+1),dp(n+1,1);
    while(m--){
        int u,v;
        cin>>u>>v;
        g[u].push_back(v);
        in[v]++;
    }
    queue<int> q;
    for(int i=1;i<=n;i++) if(!in[i]) q.push(i);
    while(!q.empty()){
        int u=q.front();q.pop();
        for(int v:g[u]){
            dp[v]=max(dp[v],dp[u]+1);
            if(--in[v]==0) q.push(v);
        }
    }
    for(int i=1;i<=n;i++) cout<<dp[i]<<endl;
}
```

### 函数图剥叶找环

每个点恰有一条出边的有向图，称为函数图。它的每个弱连通分量中恰有一个有向环，其他点沿出边最终进入这个环，自环也算环。

不断删除入度为零的点，同时减少其后继的入度，最后留下来的点恰好是环上的点。不能用原来的入度判断谁在环上，因为环上也可能挂着入树。

#### 例题

##### CF 1027D Mouse Hunt {#example-cf-1027d}

[题目链接](https://codeforces.com/contest/1027/problem/D)

老鼠每秒从房间 $i$ 移到 $a_i$，起点可能任意。选择房间放陷阱，要求一定能抓到老鼠，费用最小。

老鼠最终一定绕着环走，所以每个环至少放一个陷阱，取环上最便宜的点即可。先剥叶，再沿出边遍历剩余的各个环，累加最小费用。时间复杂度 $O(n)$。


```c++
void solve(){
    int n;
    cin>>n;
    vector<int> a(n+1),c(n+1),d(n+1,0),vis(n+1,0);
    for(int i=1;i<=n;i++) cin>>c[i];
    for(int i=1;i<=n;i++){
        cin>>a[i];
        d[a[i]]++;
    }
    queue<int> q;
    for(int i=1;i<=n;i++) if(d[i]==0) q.push(i);
    while(!q.empty()){
        int u=q.front();
        q.pop();
        if(--d[a[u]]==0) q.push(a[u]);
    }
    int ans=0;
    for(int i=1;i<=n;i++){
        if(d[i]==0 || vis[i]) continue;
        int u=i,mn=1e18;
        while(!vis[u]){
            vis[u]=1;
            mn=min(mn,c[u]);
            u=a[u];
        }
        ans += mn;
    }
    cout<<ans<<endl;
}
```

### 无向基环树剥叶找环

连通无向图有 $n$ 个点、$n$ 条边时，恰好只有一个环。不断删除度数为 $1$ 的点，留下来的就是环。这里用无向度数，与函数图删入度为零的点不同。

#### 例题

##### CF 1873H Mad City {#example-cf-1873h}

[题目链接](https://codeforces.com/contest/1873/problem/H)

追捕者从 $a$ 出发，逃跑者从 $b$ 出发，每轮可以走到邻点或停留；逃跑者能预知追捕者本轮的选择。同点或在同一条边相遇算被抓，问能否永远逃脱。图连通且无重边、自环，$n\le2\times10^5$。

树枝上没有绕开的路，关键是能否抢先进入环。剥叶得到所有环点，再分别从 $a,b$ BFS。如果存在环点 $x$ 满足 $dis_b[x]<dis_a[x]$，逃跑者能先到环上，并利用预知能力选择安全方向；否则追捕者能堵住它进入环的入口。$a=b$ 时已被抓。时间复杂度 $O(n)$。

```c++
void solve(){
    int n,a,b;
    cin>>n>>a>>b;
    vector<vector<int>> g(n+1);
    vector<int> d(n+1);
    for(int i=0;i<n;i++){
        int u,v;
        cin>>u>>v;
        g[u].push_back(v);
        g[v].push_back(u);
        d[u]++,d[v]++;
    }
    queue<int> q;
    for(int i=1;i<=n;i++) if(d[i]==1) q.push(i);
    while(!q.empty()){
        int u=q.front();q.pop();
        d[u]=0;
        for(int v:g[u]) if(d[v] && --d[v]==1) q.push(v);
    }
    auto bfs=[&](int s){
        vector<int> dis(n+1,-1);
        queue<int> q;
        dis[s]=0;
        q.push(s);
        while(!q.empty()){
            int u=q.front();q.pop();
            for(int v:g[u]) if(dis[v]==-1){
                dis[v]=dis[u]+1;
                q.push(v);
            }
        }
        return dis;
    };
    auto disa=bfs(a),disb=bfs(b);
    for(int i=1;i<=n;i++) if(d[i] && disb[i]<disa[i]){
        cout<<"YES"<<endl;
        return;
    }
    cout<<"NO"<<endl;
}
```

### Tarjan 强连通分量与缩点

#### 基本概念

* **强连通：** 有向图中，两个点 $u,v$ 互相可达，即 $u$ 能走到 $v$，$v$ 也能走到 $u$。
* **强连通分量（SCC）：** 极大的强连通子图，内部任意两点都互相可达，再加入其他点就不满足这个条件。每个点恰好属于一个 SCC，单个点也可以构成 SCC。
* **缩点：** 把每个 SCC 合并为一个点，只保留不同 SCC 之间的有向边。缩点后一定是有向无环图（DAG）：如果多个 SCC 之间形成环，它们就能互相到达，应当属于同一个 SCC。因此可以在缩点后的图上做拓扑排序、DAG DP 等。

#### 算法原理

Tarjan 在一次 DFS 中维护时间戳和一个栈：

* `dfn[u]`：第一次访问 $u$ 的时间戳，`dfn[u]==0` 表示还没访问。
* `low[u]`：从 $u$ 出发，沿 DFS 树边向下，再至多经过一条指向栈内节点的边，能到达的最小 `dfn`，也包括 $u$ 自己。
* `s`：保存已访问但还没有分配 SCC 编号的节点。DFS 返回时不一定出栈，所以它与函数递归调用栈不同。

遍历边 $u\to v$ 时，如果 $v$ 没访问过，先递归，再用 `low[v]` 更新 `low[u]`；如果 $v$ 已访问且仍在栈内，用 `dfn[v]` 更新 `low[u]`。已经分配 SCC 编号的点不参与更新。

当 `dfn[u]==low[u]` 时，说明 $u$ 是当前 SCC 在 DFS 中最先访问的点，这部分节点无法再连回更早的栈内节点。从栈顶一直弹到 $u$，弹出的节点恰好组成一个 SCC。

`scc[u]` 是 $u$ 所属的 SCC 编号，编号范围为 `1~scnt`；`nodes[i]` 和 `sz[i]` 分别记录第 $i$ 个 SCC 的节点及数量。遍历原图的边，将跨 SCC 的边加入 `dag`，同时统计缩点后的入度 `in`。

**时间复杂度：** Tarjan 和缩点均为 $O(n+m)$。

#### 代码

```c++
const int N=1e5+10;
const int MOD=1e9+7;

vector<int> g[N];
int dfn[N];     // 时间戳 dfn序
int low[N];     // 按上述规则能到达的最小dfn
stack<int> s;   // 尚未分配SCC编号的节点栈
int t=0;        // 时间戳计数器

int scnt=0;     // 强连通分量计数器
int scc[N];     // scc[u]表示u属于第几个scc

vector<int> nodes[N];// 记录每个scc包含的节点
int sz[N];      // 每个scc的节点数量

void tarjan(int u){
    dfn[u]=low[u]=++t;
    s.push(u);

    for(auto v:g[u]){
        if(!dfn[v]){// 树边
            tarjan(v);
            low[u]=min(low[u],low[v]);
        }
        else{// 指向已访问节点的边
            if(scc[v]==0){// 还在栈里 没有被分配强连通编号
                low[u]=min(low[u],dfn[v]);
            }
        }
    }
    if(dfn[u]==low[u]){
        scnt++;
        while(true){
            int v=s.top();
            s.pop();

            scc[v]=scnt;
            sz[scnt]++;
            nodes[scnt].push_back(v);

            if(u==v) break;
        }
    }
}

vector<int> dag[N];
int in[N];

void build_dag(int n){
    for(int u=1;u<=n;u++){
        for(int v:g[u]){
            if(scc[u]!=scc[v]){
                dag[scc[u]].push_back(scc[v]);
                in[scc[v]]++;
            }
        }
    }
}

void solve(){
    int n,m;
    cin>>n>>m;
    for(int i=0;i<m;i++){
        int u,v;
        cin>>u>>v;
        g[u].push_back(v);
    }
    // 从每个未访问的点出发 遍历整张有向图
    for(int i=1;i<=n;i++){
        if(!dfn[i]){
            tarjan(i);
        }
    }
    // 缩点生成有向无环图
    build_dag(n);

}
```

* `build_dag` 保留重边，`in` 也按重边条数统计；拓扑排序时遍历 `dag` 的每条边并减少对应入度即可。如果题目要求统计不同后继的数量，需要另行去重。
* 在缩点后的图上做拓扑排序时，遍历 `1~scnt`，邻接表使用 `dag`。
* 以上是单组数据写法。多测时清空上一组用到的 `g、dag、nodes`，将 `dfn、low、scc、sz、in` 置零，重置 `t、scnt` 并清空栈。
* 递归深度最坏为 $O(n)$，长链图需要留意运行环境的栈空间。


下面两个例题接上本节的 `tarjan`、全局数组和 `build_dag`，各自替换 `solve()`。均为单组数据，多测先按上面的说明清空。

#### 例题

##### CF 427C Checkposts {#example-cf-427c}

[题目链接](https://codeforces.com/contest/427/problem/C)

检查站只能保护能从站点出发再返回的点，也就是同一个强连通分量。每个 SCC 选一个费用最低的点，费用相加；若有多个最低费用的点，各分量选择独立，方案数相乘。

即使最低费用为零，也只选一个，以满足最少站数。时间复杂度 $O(n+m)$。


```c++
void solve(){
    int n,m;
    cin>>n;
    vector<int> cost(n+1);
    for(int i=1;i<=n;i++) cin>>cost[i];
    cin>>m;
    for(int i=0;i<m;i++){
        int u,v;
        cin>>u>>v;
        g[u].push_back(v);
    }
    for(int i=1;i<=n;i++) if(!dfn[i]) tarjan(i);
    int cst=0,cnt=1;
    for(int i=1;i<=scnt;i++){
        int mn=1e18,num=0;
        for(int u:nodes[i]){
            if(cost[u]<mn){
                mn=cost[u];
                num=1;
            }
            else if(cost[u]==mn) num++;
        }
        cst += mn;
        cnt=cnt*num%MOD;
    }
    cout<<cst<<" "<<cnt<<endl;
}
```

##### CF 999E Reachability from the Capital {#example-cf-999e}

[题目链接](https://codeforces.com/contest/999/problem/E)

最少添加几条有向边，使起点 $s$ 能到达所有点。先缩点，DAG 中每个入度为零、且不包含 $s$ 的分量都必须有一条新边进入它，这是下界。

从 $s$ 所在分量直接连向这些源点就能做到，因为 DAG 中任意点都能从某个源点到达。答案就是这些源点的数量，不需要额外搜索“哪些点已经可达”。时间复杂度 $O(n+m)$。


```c++
void solve(){
    int n,m,start;
    cin>>n>>m>>start;
    for(int i=0;i<m;i++){
        int u,v;
        cin>>u>>v;
        g[u].push_back(v);
    }
    for(int i=1;i<=n;i++) if(!dfn[i]) tarjan(i);
    build_dag(n);
    int ans=0;
    for(int i=1;i<=scnt;i++){
        if(i!=scc[start] && in[i]==0) ans++;
    }
    cout<<ans<<endl;
}
```

### 01BFS

可以解决边权只有0和1的单源最短路问题

用双端队列维护队列的单调性：

* **边权为 $0$ 的边**：节点 $v$ 的距离与当前节点 $u$ **完全相同**，说明它的优先级最高！我们直接将 $v$ 插到**队头**（`push_front`）。

* **边权为 $1$ 的边**：节点 $v$ 的距离等于 $dist[u] + 1$，按照普通 BFS 规则，插到**队尾**（`push_back`）。

时间复杂度为 $O(M+N)$

```c++
struct Edge{
    int v,w;
};
int n,m;
vector<vector<Edge>> g;
vector<int> d;

void bfs01(int s){
    d.assign(n+1,1e18);
    deque<int> dq;
    
    d[s]=0;
    dq.push_back(s);
    
    while(!dq.empty()){
        int u=dq.front();
        dq.pop_front();
        
        for(auto &e:g[u]){
            int v=e.v;
            int w=e.w;
            if(d[v]>d[u]+w){
                d[v]=d[u]+w;
                
                if(w==0){
                    dq.push_front(v);
                }
                else{
                    dq.push_back(v);
                }
            }
        }
    }
}
void solve(){
    cin>>n>>m;
    g.assign(n+1,{});
    
    for(int i=0;i<m;i++){
        int u,v,w;
        cin>>u>>v>>w;
        g[u].push_back({v,w});
        g[v].push_back({u,w});
    }
    int s=1;
    bfs01(s);
    for(int i=1;i<=n;i++){
        if(d[i]==1e18) cout<<-1<<" ";
        else cout<<d[i]<<" ";
    }
    cout<<endl;
}
```



#### 例题

##### CF 1063B Labyrinth {#example-cf-1063b}

[题目链接](https://codeforces.com/problemset/problem/1063/B)

迷宫中上下移动不限，向左最多 $x$ 次、向右最多 $y$ 次，求能到达的格子数。到达列 $j$ 时，左右次数满足 $R-L=j-c$，所以最小化左移次数，也同时最小化了右移次数。

把向左的边设为 $1$，其余方向设为 $0$，01BFS 求出最少左移次数 $L$，再由位移算出 $R$，检查两边上限即可。

这是把两个限制降为一个最短路状态的例子，关键是先找到 $R-L$ 固定的关系。时间复杂度 $O(nm)$；不能像普通 BFS 一样在第一次入队时就把距离锁死。


```c++
int dx[4]={0,0,-1,1};
int dy[4]={1,-1,0,0};
int cost[4]={0,1,0,0};// 右 左 上 下

void solve(){
    int n,m,r,c,x,y;
    cin>>n>>m>>r>>c>>x>>y;
    r--,c--;

    vector<string> s(n);
    for(int i=0;i<n;i++){
        cin>>s[i];
    }

    deque<pii> q;
    vector dis(n,vector<int>(m,1e18));
    dis[r][c]=0;
    q.push_front({r,c});

    while(!q.empty()){
        auto [x,y]=q.front();
        q.pop_front();

        for(int i=0;i<4;i++){
            int cx=x+dx[i],cy=y+dy[i];
            int w=cost[i];

            if(cx>=n || cy>=m || cx<0 || cy<0) continue;
            if(s[cx][cy]=='*') continue;

            if(dis[cx][cy]>dis[x][y]+w){
                dis[cx][cy]=dis[x][y]+w;
                if(i==1){
                    q.push_back({cx,cy});
                }
                else{
                    q.push_front({cx,cy});
                }
            }
        }
    }

    int ans=0;
    for(int i=0;i<n;i++){
        for(int j=0;j<m;j++){
            if(dis[i][j]==1e18) continue;
            int ll=dis[i][j];
            int rr=ll+j-c;
            if(ll<=x && rr<=y) ans++;
        }
    }
    cout<<ans<<endl;
}
```

##### ABC 176D Wizard in Maze {#example-abc-176d}

[题目链接](https://atcoder.jp/contests/abc176/tasks/abc176_d)

迷宫中，走到四邻空地不消耗魔法，也可以花一次魔法传送到以自己为中心的 $5\times5$ 范围内的任意空地。求最少魔法次数，无法到达输出 $-1$。$H,W\le1000$。

把两种移动分别看成边权 $0,1$，用双端队列维护最短路。不是统计走了几格，也不能把墙当成传送落点。每个格子的出边数为常数，时间复杂度 $O(HW)$。

```c++
void solve(){
    int h,w,ch,cw,dh,dw;
    cin>>h>>w>>ch>>cw>>dh>>dw;
    ch--,cw--,dh--,dw--;
    vector<string> g(h);
    for(auto &s:g) cin>>s;
    vector<vector<int>> dis(h,vector<int>(w,1e18)),vis(h,vector<int>(w));
    deque<pii> q;
    dis[ch][cw]=0;
    q.push_front({ch,cw});
    while(!q.empty()){
        auto [x,y]=q.front();q.pop_front();
        if(vis[x][y]) continue;
        vis[x][y]=1;
        for(int i=-2;i<=2;i++) for(int j=-2;j<=2;j++){
            int cx=x+i,cy=y+j;
            if(cx<0 || cx>=h || cy<0 || cy>=w || g[cx][cy]=='#') continue;
            int cost=(abs(i)+abs(j)!=1);
            if(dis[cx][cy]>dis[x][y]+cost){
                dis[cx][cy]=dis[x][y]+cost;
                if(cost) q.push_back({cx,cy});
                else q.push_front({cx,cy});
            }
        }
    }
    cout<<(dis[dh][dw]==1e18?-1:dis[dh][dw])<<endl;
}
```

#### 二分答案与 01BFS

例题：[P1948 Telephone Lines S](https://www.luogu.com.cn/problem/P1948)。从 $1$ 到 $n$ 选一条路径，最多 $k$ 条边免费，其余边只按最大边权计费，求最小费用，不连通输出 $-1$。

二分费用上限 `lim`。原边权大于 `lim` 时记为 $1$，否则记为 $0$；此时最短路表示需要免费处理的边数，不超过 $k$ 就可行。上限越大越容易满足，可以用 01BFS 检查，零权边放队首，一权边放队尾。

先检查最大原边权，排除不连通；答案从 $0$ 开始二分，路径不超过 $k$ 条边时费用可以为 $0$。时间复杂度 $O((n+m)\log(W+1))$。

```c++
int n,p,k;
vector<vector<pii>> g;

bool check(int lim){
    vector<int> dis(n+1,1e18);
    deque<pii> q;
    dis[1]=0;
    q.push_front({0,1});
    while(!q.empty()){
        auto [d,u]=q.front();
        q.pop_front();
        if(d>dis[u]) continue;
        for(auto [v,w]:g[u]){
            int cost=0;
            if(w>lim) cost=1;
            if(dis[v]>d+cost){
                dis[v]=d+cost;
                if(cost==0) q.push_front({dis[v],v});
                else q.push_back({dis[v],v});
            }
        }
    }
    return dis[n]<=k;
}

void solve(){
    cin>>n>>p>>k;
    g.assign(n+1,vector<pii>());
    int mx=0;
    for(int i=0;i<p;i++){
        int u,v,w;
        cin>>u>>v>>w;
        g[u].push_back({v,w});
        g[v].push_back({u,w});
        mx=max(mx,w);
    }
    if(!check(mx)){
        cout<<-1<<endl;
        return ;
    }
    int l=0,r=mx;
    while(l<r){
        int mid=(l+r)/2;
        if(check(mid)) r=mid;
        else l=mid+1;
    }
    cout<<l<<endl;
}
```

### 带资源状态的 BFS

同一个位置，如果剩余资源不同，后续能走的路也可能不同。只标记坐标会丢掉可行解，应把会影响下一步的资源一起放进状态。边权仍为 $1$ 时照常 BFS。

#### 例题

##### P2802 回家 {#example-lg-p2802}

[题目链接](https://www.luogu.com.cn/problem/P2802)

起始血量为 $6$，每走一格扣 $1$，`0` 是墙、`2` 是起点、`3` 是家、`4` 可以补满血量。补给可重复使用，但血量降为零时立即死亡，即使这一格是补给或终点也不行。求最短回家时间，$n,m\le9$。

状态为 $(x,y,hp)$。先扣血、判断是否存活，再处理补给和到家；顺序不能反。最多 $6nm$ 个状态，时间复杂度 $O(nm)$。

```c++
void solve(){
    int n,m;
    cin>>n>>m;
    vector<vector<int>> a(n,vector<int>(m));
    int sx=0,sy=0;
    for(int i=0;i<n;i++) for(int j=0;j<m;j++){
        cin>>a[i][j];
        if(a[i][j]==2) sx=i,sy=j;
    }
    vector<vector<array<int,7>>> dis(n,vector<array<int,7>>(m));
    for(auto &row:dis) for(auto &d:row) d.fill(-1);
    queue<array<int,3>> q;
    q.push({sx,sy,6});
    dis[sx][sy][6]=0;
    int dx[]={0,0,-1,1},dy[]={1,-1,0,0};
    while(!q.empty()){
        auto [x,y,hp]=q.front();q.pop();
        for(int i=0;i<4;i++){
            int cx=x+dx[i],cy=y+dy[i],bl=hp-1;
            if(cx<0 || cx>=n || cy<0 || cy>=m || !a[cx][cy] || !bl) continue;
            if(a[cx][cy]==4) bl=6;
            if(a[cx][cy]==3){
                cout<<dis[x][y][hp]+1<<endl;
                return;
            }
            if(dis[cx][cy][bl]==-1){
                dis[cx][cy][bl]=dis[x][y][hp]+1;
                q.push({cx,cy,bl});
            }
        }
    }
    cout<<-1<<endl;
}
```

### 最小生成树

#### Kruskal

```c++
const int N=2e5+10;
int n,m;
int fa[N];
// Kruskal 最小生成树
// 时间复杂度：O(mlogm)
// 若图不连通，返回 -1
struct edge{
    int u,v,w;
    bool operator<(const edge& other) const{
        return w<other.w;
    }
}e[N];
int find(int x){
    if(fa[x]==x){
        return x;
    }
    return fa[x]=find(fa[x]);
}
void merge(int x,int y){
    int fx=find(x);
    int fy=find(y);
    if(fx==fy){
        return;
    }
    // Kruskal 一般不用按秩合并
    fa[fx]=fy;
}
int kruskal(){
    sort(e+1,e+m+1);
    for(int i=1;i<=n;i++) fa[i]=i;
    int ans=0,cnt=0;
    for(int i=1;i<=m;i++){
        int u=e[i].u,v=e[i].v,w=e[i].w;
        if(find(u)!=find(v)){
            merge(u,v);
            ans+=w;
            cnt++;
            if(cnt==n-1) break;
        }
    }
    if(cnt!=n-1) return -1;
    return ans;
}
void solve(){
    cin>>n>>m;
    for(int i=1;i<=m;i++){
        cin>>e[i].u>>e[i].v>>e[i].w;
    }
    cout<<kruskal()<<endl;
}
```



### 树的直径 

**法一：树形 dp 求树的直径**

以任意节点为根（通常设 1 号为根）。对于节点 $u$：

- 定义 $d_1[u]$ 为以 $u$ 为根的子树中，从 $u$ 出发向下的**最长路径**。
- 定义 $d_2[u]$ 为以 $u$ 为根的子树中，从 $u$ 出发向下的**次长路径**（不能与最长路径走同一条分支）。
- 经过节点 $u$ 的最长简单路径长度为 $d_1[u] + d_2[u]$。
- **遍历整棵树，所有节点的 $(d_1[u] + d_2[u])$ 中的最大值即为树的直径。**

```c++
struct Edge{
    int v,w;
};
int n;
vector<vector<Edge>> g;
int ans;
int dfs(int u,int fa){
    int d1=0;
    int d2=0;
    
    for(auto &e:g[u]){
        int v=e.v;
        if(v==fa) continue;
        int d=dfs(v,u)+e.w;
        if(d>d1){
            d2=d1;
            d1=d;
        }
        else if(d>d2){
            d2=d;
        }
    }
    ans=max(ans,d1+d2);
    return d1;
}
int get_d(){
    ans=0;
    dfs(1,0);
    return ans;
}
```

**法二：两次 DFS 求树的直径**

只适用于**边权非负**的情况，如果有负边权，需要考虑树形 dp，但是两次 DFS 更有利于还原路径 

1. 从任意节点出发找到最远节点 $A$（$A$ 即为直径的一个端点）
2. 从 $A$ 出发再次搜索找到最远节点 $B$，$A$ 到 $B$ 的路径即为树的直径

时间复杂度为 $O(N)$

```c++
struct Edge{
    int v,w;
};
int n;
vector<vector<Edge>> g;
int p1;// 最远点
int mxd;// 最长距离（树的直径）
void dfs(int u,int fa,int d){
    if(d>mxd){
        mxd=d;
        p1=u;// 刷新最远点
    }
    for(auto &e:g[u]){
        if(e.v!=fa){
            dfs(e.v,u,d+e.w);
        }
    }
}

void get_d(){
    // 第一次dfs：从1号点出发，找到最远点A
    mxd=-1;
    dfs(1,0,0);
    int A=p1;
    // 第二次dfs：从A出发，找到最远点B
    mxd=-1;
    dfs(A,0,0);
    return mxd;
}
```



### 树的重心

在树中删去节点 $u$ 后，剩余部分会形成若干个连通块（即子树）。使**最大连通块的节点数最小**的那个节点 $u$，就称为这棵树的**重心**。

**核心性质**

1. **子树限制**：以重心为根时，它的任何一棵子树（包含它的父节点方向的那棵“上子树”）的节点数都不超过 $\lfloor \frac{N}{2} \rfloor$。
2. **重心个数**：一棵树最多有 2 个重心；若有 2 个重心，它们必然相邻。
3. **距离和最小**：树上所有节点到重心的距离之和是最小的（即树的最佳“集散中心”）。

求重心（一次dfs）

1. 设 $sz[u]$ 表示以节点 $u$ 为根的子树的大小。

2. 在递归回溯时，算出的最大子树节点数即为：

   $$\text{max\_part} = \max\left( \max_{v \in \text{child}(u)} sz[v], \ N - sz[u] \right)$$

   其中 $N - sz[u]$ 就是 $u$ **向上**连接的那部分连通块的大小。

3. 比较所有节点的 $\text{max\_part}$，值最小的节点即为重心。

```c++
int n;
vector<vector<int>> g;
vector<int> sz;
vector<int> center;// 存储重心（最多两个）
int mn;// 全局最小的最大连通块大小
void dfs(int u,int fa){
    sz[u]=1;
    int mxp=0;// 删掉u后 产生的最大连通块大小
    for(int v:g[u]){
        if(v==fa) continue;
        dfs(v,u);
        sz[u] += sz[v];
        mxp=max(mxp,sz[v]);
    }
    // 上方子树
    mxp=max(mxp,n-sz[u]);
    if(mxp<mn){
        mn=mxp;
        center.clear();
        center.push_back(u);
    }
    else if(mxp==mn){
        center.push_back(u);
    }
}
void get_center(){
    sz.assign(n+1,0);
    center.clear();
    mn=1e18;
    dfs(1,0);
}
```



### LCA

时间复杂度为 $O((M+N)\log N)$

```c++
const int N=5e5+10;
int n,m,s,ans;
vector<int> g[N];
int dep[N];
int fa[N][21];// 开大一点
// 预处理深度和fa
// fa[u][k]=fa[fa[u][k-1]][k-1]
void dfs(int u,int fat){
  dep[u]=dep[fat]+1;
  fa[u][0]=fat;
  for(int i=1;i<=20;i++){
    fa[u][i]=fa[fa[u][i-1]][i-1];
  }
  for(int v:g[u]){
    if(v==fat) continue;
    dfs(v,u);
  }
}
int lca(int u,int v){
  // 让u是深的
  if(dep[u]<dep[v]) swap(u,v);
  // 提升u的深度
  for(int i=20;i>=0;i--){
    if(dep[fa[u][i]]>=dep[v]){
      u=fa[u][i];
    }
  }
  if(u==v) return u;
  for(int i=20;i>=0;i--){
    if(fa[u][i]!=fa[v][i]){
      u=fa[u][i];
      v=fa[v][i];
    }
  }
  // 父节点即为lca
  return fa[u][0];
}
void solve(){
  cin>>n>>m>>s;
  for(int i=0;i<n-1;i++){
    int a,b;
    cin>>a>>b;
    g[a].push_back(b);
    g[b].push_back(a);
  }
  dep[0]=-1;// 根节点的父节点设为0，避免数组越界
  dfs(s,0);
  while(m--){
    int a,b;
    cin>>a>>b;
    cout<<lca(a,b)<<endl;
  }
}
```

#### 例题

##### ABC 465D X to Y {#example-abc-465d}

[题目链接](https://atcoder.jp/contests/abc465/tasks/abc465_d)

给定非负整数 $X,Y$ 和 $K\ge2$，一次可以把 $x$ 换成满足 $\lfloor x/K\rfloor=y$ 或 $\lfloor y/K\rfloor=x$ 的整数 $y$，求从 $X$ 到 $Y$ 的最少步数。多组测试，$X,Y,K\le10^{18}$。

对非负数看父亲 $fa(x)=\lfloor x/K\rfloor$，除去根 $0$ 的自环后就是一棵树。往上走相当于删除 $K$ 进制的最低位，所以 LCA 是两个表示的最长公共前缀。两边剩余位数之和就是距离。

虽然题面允许选择整数，但非负部分只能通过 $0$ 与负数部分相连，绕过去仍要回到 $0$，不会更短。$0$ 用空位序列表示。时间复杂度 $O(\log_K(\max(X,Y)+1))$。

```c++
void solve(){
    int x,y,k;
    cin>>x>>y>>k;
    vector<int> dx,dy;
    while(x){
        dx.push_back(x%k);
        x/=k;
    }
    while(y){
        dy.push_back(y%k);
        y/=k;
    }
    reverse(dx.begin(),dx.end());
    reverse(dy.begin(),dy.end());
    int cnt=0;
    while(cnt<dx.size() && cnt<dy.size() && dx[cnt]==dy[cnt]) cnt++;
    cout<<dx.size()+dy.size()-2*cnt<<endl;
}
```

### 树上差分

基于自底向上子树求和

- **点差分**（修改路径 $u \to v$ 上的节点）：

  $$\text{diff}[u] += x, \quad \text{diff}[v] += x, \quad \text{diff}[\text{LCA}] -= x, \quad \text{diff}[\text{fa}_{\text{LCA}}] -= x$$

  - *逻辑*：$u, v$ 向上传播；$\text{LCA}$ 抵消一次多加；$\text{fa}_{\text{LCA}}$ 截断向上传播。

- **边差分**（修改路径 $u \to v$ 上的边，点 $u$ 代表连向父节点的边）：

  $$\text{diff}[u] += x, \quad \text{diff}[v] += x, \quad \text{diff}[\text{LCA}] -= 2x$$

  - *逻辑*：$u, v$ 向上传播；$\text{LCA}$ 处完全扣除 $2x$，不影响 $\text{LCA}$ 到其父节点的边。

时间复杂度为 $O((M+N)\log N)$

| **概念**     | **点差分中的 diff[u]**              | **边差分中的 diff[u]**                                       |
| ------------ | ----------------------------------- | ------------------------------------------------------------ |
| **代表对象** | 代表 **节点 $u$ 本身** 的点权修改量 | 代表 **节点 $u$ 与其父节点 `fa[u]` 之间的那条边** 的边权修改量 |
| **最终答案** | `val[u]` 就是节点 $u$ 的最终点权    | `val[u]` 就是边 $(u, \text{fa}[u])$ 的最终边权               |

```c++
int n,m;
vector<vector<int>> g;
vector<int> dep;
vector<vector<int>> fa;// 倍增数组 fa[u][i]
vector<int> diff;
vector<int> val;// 每个节点最终权值

// dfs预处理深度与倍增lca数组
void dfs_lca(int u,int pa,int d){
	dep[u]=d;
    fa[u][0]=pa;
    for(int i=1;i<20;i++){
        fa[u][i]=fa[fa[u][i-1]][i-1];
    }
    for(int v:g[u]){
        if(v!=pa){
            dfs_lca(v,u,d+1);
        }
    }
}
// 倍增求lca
int get_lca(int u,int v){
    if(dep[u]<dep[v]) swap(u,v);
    for(int i=19;i>=0;i--){
        if(dep[u]-(1<<i)>=dep[v]){
            u=fa[u][i];
        }
    }
    if(u==v) return u;
    for(int i=19;i>=0;i--){
        if(fa[u][i]!=fa[v][i]){
            u=fa[u][i];
            v=fa[v][i];
        }
    }
    return fa[u][0];
}

// 点差分修改
void add_node(int u,int v,int x){
    int lca=get_lca(u,v);
    int p=fa[lca][0];
    
    diff[u] += x;
    diff[v] += x;
    diff[lca] -= x;
    if(p!=0) diff[p] -= x;
}
// 边差分修改
void add_edge(int u,int v,int x){
    int lca=get_lca(u,v);
    diff[u] += x;
    diff[v] += x;
    diff[lca] -= 2*x;
}

// 自底向上汇总差分值（回溯）
void dfs_sum(int u,int p){
    val[u]=diff[u];
    for(int v:g[u]){
        if(v!=p){
            dfs_sum(v,u);
            val[u] += val[v];
        }
    }
}
void solve(){
    cin>>n>>m;
    
    g.resize(n+1);
    dep.resize(n+1);
    fa.assign(n+1,vector<int>(20,0));
    diff.assign(n+1,0);
    val.assign(n+1,0);
    
    for(int i=0;i<n-1;i++){
        int u,v;
        cin>>u>>v;
        g[u].push_back(v);
        g[v].push_back(u);
    }
    
    dfs_lca(1,0,1);
    
    while(m--){
        int u,v,x;
        cin>>u>>v>>x;
        add_node(u,v,x);
    }
    
    dfs_sum(1,0);
    for(int i=1;i<=n;i++){
        cout<<val[i]<<" ";
    }
    // 在需要输出边权时，只需遍历2~n的 val[i] 即可（val[i]对应点i与其父节点连接的那条边
    cout<<endl;
}
```



#### 子树修改与子树外修改

把树定根后，给子树外所有点加 $w$，可以拆成“全体加 $w$，这棵子树减 $w$”。用 `all` 记录全体增加量，用 `diff[u]` 记录整棵子树的标记，再从根向下累加。

##### 例题

###### ABC 479E Cut and Add {#example-abc479-e}

[题目链接](https://atcoder.jp/contests/abc479/tasks/abc479_e)

树的点数为奇数，依次暂时删去边 $i$，给点数较多的一侧加 $i$，再恢复边。每次独立，只需要看删边两侧的点数。

设子节点为 $v$，两侧大小为 $sz_v$ 和 $n-sz_v$。子树大就记 `diff[v]+=i`；子树外大就记 `all+=i,diff[v]-=i`。最后把根到每个点的标记累加，再加 `all`。

下面用父亲先于儿子的遍历序列，倒序求子树大小，正序累加标记，避免长链上的递归栈。时间复杂度 $O(n)$。


```c++
void solve(){
    int n;
    cin>>n;
    vector<vector<pii>> g(n+1);
    for(int i=1;i<n;i++){
        int u,v;
        cin>>u>>v;
        g[u].push_back({v,i});
        g[v].push_back({u,i});
    }
    vector<int> fa(n+1,0),id(n+1,0),ord(1,1);
    for(int i=0;i<(int)ord.size();i++){
        int u=ord[i];
        for(auto [v,w]:g[u]){
            if(v==fa[u]) continue;
            fa[v]=u;
            id[v]=w;
            ord.push_back(v);
        }
    }
    vector<int> sz(n+1,1),diff(n+1,0);
    int all=0;
    for(int i=n-1;i>=1;i--){
        int v=ord[i];
        sz[fa[v]] += sz[v];
        if(sz[v]>n/2) diff[v] += id[v];
        else{
            all += id[v];
            diff[v] -= id[v];
        }
    }
    for(int u:ord) diff[u] += diff[fa[u]];
    for(int u=1;u<=n;u++) cout<<all+diff[u]<<" ";
    cout<<endl;
}
```

### 二分图

#### 二分图染色法判定

* 二分图不存在奇环
* 非连通图是二分图，当且仅当每一个连通分量都是二分图

```c++
const int N=2e5+10;
vector<int> g[N];
int color[N];// 0表示未染色 1和-1表示两种不同颜色

bool dfs(int u,int c){
    color[u]=c;
    for(int v:g[u]){
        if(color[v]==0){
            if(!dfs(v,-c)) return false;
        }
        else if(color[v]==c){
            return false;
        }
    }
    return true;
}
void solve(){
    int n,m;
    cin>>n>>m;

    for(int i=1;i<=m;i++){
        int u,v;
        cin>>u>>v;
        g[u].push_back(v);
        g[v].push_back(u);
    }g
    bool flag=true;
    for(int i=1;i<=n;i++){
        if(color[i]==0){// 处理非连通图
            if(!dfs(i,1)){
                flag=false;
                break;
            }
        }
    }
    if(flag) cout<<"YES"<<endl;
    else cout<<"NO"<<endl;
}
```



#### 寻找奇环

无向图是二分图，当且仅当不存在奇环。DFS 交替染色，遇到同色的返祖边 $u\to v$ 时，树上 $u$ 到祖先 $v$ 的路径长为偶数，加上这条边就得到奇环。

记录 DFS 父节点 `fa`，从 $u$ 沿父链回到 $v$ 即可还原。发现后立即返回，不继续搜索。适用于简单无向图，时间复杂度 $O(n+m)$。

例题：[ABC 472E Odd Cycle](https://atcoder.jp/contests/abc472/tasks/abc472_e)，找不到输出 $-1$，否则依次输出奇环顶点，不重复输出起点。

```c++
int n,m;
vector<vector<int>> g;

vector<int> color;// 0表示未染色 1和-1表示两种不同颜色
vector<int> fa;
int st,en;

bool dfs(int u,int c,int p){
    color[u]=c;
    for(int v:g[u]){
        if(v==p) continue;
        if(color[v]==0){
            fa[v]=u;
            if(dfs(v,-c,u)) return true;// 发现奇环
        }
        else if(color[v]==c){
            st=v;
            en=u;
            return true;
        }
    }
    return false;
}

void solve(){
    cin>>n>>m;
    g.assign(n+1,vector<int>());
    color.assign(n+1,0);
    fa.resize(n+1);
    for(int i=0;i<m;i++){
        int u,v;
        cin>>u>>v;
        g[u].push_back(v);
        g[v].push_back(u);
    }
    // 二分图不存在奇环 如果不是二分图就是存在奇环吧

    bool flag=false;
    for(int i=1;i<=n;i++){
        if(color[i]==0){// 处理非连通图
            if(dfs(i,1,0)){
                flag=true;
                break;
            }
        }
    }
    if(!flag){
        cout<<-1<<endl;
        return ;
    }
    vector<int> path;
    path.push_back(st);
    for(int v=en;v!=st;v=fa[v]){
        path.push_back(v);
    }
    cout<<path.size()<<endl;
    for(int x:path){
        cout<<x<<" ";
    }
    cout<<endl;
}
```

#### 匈牙利算法

**匹配：** “任意两条边都没有公共端点”的边的集合被称为图的一组匹配

**最大匹配：** 二分图中，包含边数最多的一组匹配被称为二分图的最大匹配

**增广路：** 对于任意组匹配 $S$（$S$ 是一个边集合），属于 $S$ 的边称为**匹配边**，不属于 $S$ 的边称为**非匹配边**。匹配边的端点称为**匹配点**，其他节点称为**非匹配点**。如果在二分图中存在一条连接**两个非匹配点**的路径 $\text{path}$，使得**非匹配边**与**匹配边**在 $\text{path}$ 上**交替出现**，那么称 $\text{path}$ 是匹配 $S$ 的**增广路**（也称交错路）。

**增广路性质：**

1. 长度 len 是奇数
2. 路径上第 1、3、5…… len 奇数条边是非匹配边，第 2、4、6…… len-1 偶数条边是匹配边。



**二分图的一组匹配 $S$ 是最大匹配，当且仅当该图中不存在 $S$ 的增广路。**

**匈牙利算法**

可以采用深搜实现：

对于二分图的每一轮查找，我们的目标是：**尝试给左边的一个未匹配点 $u$ 找一个配偶。**

1. 从左边的未匹配点 $u$ 出发，随便找一条连出去的边，到达右边的一个邻居节点 $v$。
2. 这里会出现两种情况：
   - **情况 A：$v$ 还没有被匹配过。**
     - 直接连上，$u$ 和 $v$ 结成伴侣。这条路径（$u \to v$）就是一个长度为 1 的增广路（起点 $u$ 是非匹配点，终点 $v$ 也是非匹配点）。
   - **情况 B：$v$ 已经被别人（比如 $w$）匹配了。**
     - 此时不能放弃，我们要施展“腾位子”**策略：看看现在的占用者 $v$ 的原伴侣 $w$，能不能去匹配**别人？
     - 于是我们递归地去为 $w$ 寻找新伴侣。如果 $w$ 成功找到了新去处，那么 $v$ 就可以空出来让给 $u$。
     - 如果成功了，就相当于找到了一条长一点的增广路，并且顺便完成了“状态取反”（也就是重新分配伴侣）。

时间复杂度为 $O(N_1\times M)$

```c++
vector<int> match;// 记录右顶点v匹配的是哪个左顶点
vector<int> vis;// 当前轮dfs右顶点是否被访问过
vector<vector<int>> g;

bool dfs(int u){
    for(int v:g[u]){
        if(!vis[v]){
            vis[v]=1;

            // v还没有匹配对象，或v的原对象可以腾地方
            if(match[v]==0 || dfs(match[v])){
                match[v]=u;// 匹配成功
                return true;
            }
        }
    }
    return false;
}

void solve(){
    int n,m,e;
    cin>>n>>m>>e;
    g.assign(n+1,vector<int>());
    
    for(int i=0;i<e;i++){
        int u,v;
        cin>>u>>v;
        g[u].push_back(v);
    }

    match.assign(m+1,0);
    int ans=0;

    for(int i=1;i<=n;i++){
        vis.assign(m+1,0);// 每次换新起点前清空访问标记
        if(dfs(i)){
            ans++;
        }
    }
    cout<<ans<<endl;
}

```



## 字符串

### 字典树

#### 字符串字典树

字典树（Trie）是一种利用字符串的**公共前缀**来减少无谓比较的数据结构，可以在 $O(L)$ 时间复杂度内（$L$ 为字符串长度）高效完成字符串的存储、检索与删除。

**核心变量**

- `tree[u][c]`：状态转移表，表示节点 $u$ 沿着字符 $c$（映射为 $0 \sim 25$）到达的子节点编号。
- `cnt[u]`：经过节点 $u$ 的字符串数量（用于**前缀频次**统计）。
- `endcnt[u]`：恰好以节点 $u$ 结尾的字符串数量（用于**完全匹配频次**统计）。
- `have[u]`：标记是否有单词在节点 $u$ 结尾。
- `max_idx`：记录历史使用过的最大节点编号（保证多组数据 $O(\text{max\_idx})$ 极速安全清空）。

**函数功能**

- `init()`：**重置字典树**。清空历史用到的所有节点信息，在多组测试数据（$T > 1$）时写在 `solve()` 开头。
- `insert(s)`：**插入字符串** $s$。构建路径并维护沿途节点及结尾的计数。
- `query_cnt(s)`：**精确匹配查询**。返回字典树中完全等于 $s$ 的字符串出现次数。
- `query_pre(s)`：**前缀匹配查询**。返回字典树中所有以 $s$ 为前缀的字符串总数。
- `delet(s)`：**删除字符串** $s$。若树中存在 $s$，将其沿途的频次计数均减 1。

**时间复杂度：** 插入、查询、删除均为 $O(L)$（$L$ 为字符串长度）；`init()` 清空复杂度为 $O(\text{max\_idx})$。

```c++
const int N=5e5+10;
const int M=26;

struct Trie{
    int32_t tree[N][M]; // 表示从节点u沿字符c走到的子节点编号
    int cnt[N];     // 经过该节点的字符串总数（包含了穿过它的和在这里结尾的）
    int endcnt[N];  // 恰好以该节点结尾的字符串数量
    bool have[N];   // 标记是否有单词以该节点结尾
    int idx;        // 当前测试用例中分配到的最新节点编号（0为根节点）
    int max_idx;    // 历史分配过的最大节点编号

    void init(){
        for(int i=0;i<=max_idx;i++){
            cnt[i]=0;
            endcnt[i]=0;
            have[i]=false;
            memset(tree[i],0,sizeof tree[i]);
        }
        idx=0;
        max_idx=0;
    }

    Trie(){
        max_idx=0;
        idx=0;
        init();
    }

    // 1.插入字符串
    void insert(const string& s){
        int u=0;
        for(char ch:s){
            int c=ch-'a';
            if(!tree[u][c]){
                idx++;
                tree[u][c]=idx;
                max_idx=max(max_idx,idx); // 实时更新历史最大的节点编号
            }
            u=tree[u][c];
            cnt[u]++;
        }
        have[u]=true;
        endcnt[u]++;
    }

    // 2.查询s的前缀包含了多少已经插入的字符串 
    // 即：沿着s的路径走，累加沿途所有的endcnt[u]
    int query_prefix(const string& s){
        int u=0;
        int sum_endcnt=0;
        for(char ch:s){
            int c=ch-'a';
            if(!tree[u][c]) break;
            u=tree[u][c];
            sum_endcnt += endcnt[u];
        }
        return sum_endcnt;
    }

    // 3.查询以s为前缀的字符串有多少个
    int query_pre(const string& s){
        int u=0;
        for(char ch:s){
            int c=ch-'a';
            if(!tree[u][c]) return 0;
            u=tree[u][c];
        }
        return cnt[u];
    }

    // 4.查询字典树里面有多少个完全相同的s
    int query_cnt(const string& s){
        int u=0;
        for(char ch:s){
            int c=ch-'a';
            if(!tree[u][c]) return 0;
            u=tree[u][c];
        }
        return endcnt[u];
    }

    // 5.删除一个字符串
    void delet(const string& s){
        int u=0;
        if(query_cnt(s)==0) return ;
        for(char ch:s){
            int c=ch-'a';
            u=tree[u][c];
            cnt[u]--;
        }
        endcnt[u]--;
        if(endcnt[u]==0){
            have[u]=false;
        }
    }

    // 6.字典树上的dfs回溯搜索（按照字典序输出所有字符串）
    void dfs(int u,string& path){
        if(have[u]){
            cout<<"Found word:"<<path<<"(count:"<<endcnt[u]<<")\n";
        }
        for(int i=0;i<M;i++){
            if(tree[u][i]){
                path.push_back((char)('a'+i));
                dfs(tree[u][i],path);
                path.pop_back();
            }
        }
    }

    void print_all(){
        string path="";
        dfs(0,path);
    }
}trie;

void solve(){
    trie.init();

    trie.insert("apple");
    trie.insert("app");
    trie.insert("app");

    cout<<trie.query_cnt("app")<<endl;  // 输出 2 (完全匹配 app 的数量)
    cout<<trie.query_pre("app")<<endl;  // 输出 3 (以 app 为前缀的数量: apple*1 + app*2)

    trie.delet("app");
    cout<<trie.query_cnt("app")<<endl;  // 输出 1 (删掉一个后剩余的 app 数量)
    
}
```

##### 例题的节点容量

节点数至多为所有插入字符串的总长度加一，上面的 `N` 按 $5\times10^5$ 个字符预留。转移表用 32 位节点编号，避免在全局 64 位宏下把 $26N$ 的转移表也翻倍。下面两个例题都使用上面的 `Trie trie`，只替换 `solve()`。

##### 例题

###### P2580 于是他错误的点名开始了 {#example-lg-p2580}

[题目链接](https://www.luogu.com.cn/problem/P2580)

名字必须完整匹配，走到一个已有前缀还不够。先用 `query_cnt` 判断是否在名单中，再记录这个结尾节点是否被点过名，区分 `WRONG`、`OK`、`REPEAT`。总时间为全部名字长度之和。


```c++
void solve(){
    trie.init();
    int n,m;
    cin>>n;
    for(int i=0;i<n;i++){
        string s;
        cin>>s;
        trie.insert(s);
    }
    vector<int> vis(N,0);
    cin>>m;
    while(m--){
        string s;
        cin>>s;
        if(trie.query_cnt(s)==0){
            cout<<"WRONG"<<endl;
            continue;
        }
        int u=0;
        for(char c:s) u=trie.tree[u][c-'a'];
        if(vis[u]) cout<<"REPEAT"<<endl;
        else{
            vis[u]=1;
            cout<<"OK"<<endl;
        }
    }
}
```

###### ABC 287E Karuta {#example-abc-287e}

[题目链接](https://atcoder.jp/contests/abc287/tasks/abc287_e)

求每个字符串与其他字符串的最长公共前缀。沿字典树向下走时，`cnt[u]>=2` 表示除自己外，至少还有一个字符串经过这里。找到满足条件的最深位置即可，不能用只统计完整单词的 `endcnt`。

字符串允许重复，不同位置的相同串互相比较时，答案就是整个串长。总时间 $O(\sum|s_i|)$。


```c++
void solve(){
    trie.init();
    int n;
    cin>>n;
    vector<string> a(n);
    for(auto &s:a){
        cin>>s;
        trie.insert(s);
    }
    for(auto &s:a){
        int u=0,ans=0;
        for(char c:s){
            u=trie.tree[u][c-'a'];
            if(trie.cnt[u]<2) break;
            ans++;
        }
        cout<<ans<<endl;
    }
}
```

#### 01字典树

时间复杂度： 

- 单次插入 / 删除 / 查询：O(BITS)  
- 处理 N 个数：O(N * BITS)

```c++
const int MOD=998244353;
const int N=2e5+10; // 元素个数
const int BITS=30;  // 对应 0 ~ 2^30-1 的范围，即最高到第 29 位
const int M=N*BITS+10; // 静态数组总结点数上限

struct Trie01{
    int tree[M][2]; // 01 分支
    int cnt[M];     // 经过该节点的数值数量
    int endcnt[M];  // 恰好在该节点结尾的数值数量
    int idx;        // 当前分配的节点编号
    int max_idx;    // 历史分配过的最大节点编号（用于多组数据快速清空）

    void init(){
        for(int i=0;i<=max_idx;i++){
            cnt[i]=0;
            endcnt[i]=0;
            tree[i][0]=tree[i][1]=0;
        }
        idx=0;
        max_idx=0;
    }

    Trie01(){
        max_idx=0;
        idx=0;
        init();
    }

    // 1.插入数值 x
    void insert(int x){
        int u=0;
        cnt[u]++;
        for(int i=BITS-1;i>=0;i--){
            int bit=(x>>i)&1;
            if(!tree[u][bit]){
                idx++;
                tree[u][bit]=idx;
                max_idx=max(max_idx,idx); // 实时更新历史最大的节点编号
            }
            u=tree[u][bit];
            cnt[u]++;
        }
        endcnt[u]++;
    }

    // 2.删除数值 x（必须保证 x 已存在于 Trie 中）
    void delet(int x){
        int u=0;
        cnt[u]--;
        for(int i=BITS-1;i>=0;i--){
            int bit=(x>>i)&1;
            u=tree[u][bit];
            cnt[u]--;
        }
        endcnt[u]--;
    }

    // 3.查询与 x 异或【最大】所对应的数值本身
    int query_max(int x){
        int u=0,res=0;
        for(int i=BITS-1;i>=0;i--){
            int bit=(x>>i)&1;
            int wish=bit^1; // 优先走不同方向 (0->1, 1->0)
            if(tree[u][wish]&&cnt[tree[u][wish]]>0){
                u=tree[u][wish];
                res|=(wish<<i);
            }else{
                u=tree[u][bit];
                res|=(bit<<i);
            }
        }
        return res;
    }

    // 4.查询与 x 异或【最小】所对应的数值本身
    int query_min(int x){
        int u=0,res=0;
        for(int i=BITS-1;i>=0;i--){
            int bit=(x>>i)&1;
            int wish=bit; // 优先走相同方向 (0->0, 1->1)
            if(tree[u][wish]&&cnt[tree[u][wish]]>0){
                u=tree[u][wish];
                res|=(wish<<i);
            }else{
                u=tree[u][bit^1];
                res|=((bit^1)<<i);
            }
        }
        return res;
    }

    // 5.查询数字 x 出现的完整次数
    int query_cnt(int x){
        int u=0;
        for(int i=BITS-1;i>=0;i--){
            int bit=(x>>i)&1;
            if(!tree[u][bit]) return 0;
            u=tree[u][bit];
        }
        return endcnt[u];
    }

    // 6.字典树上的 dfs 遍历（按从小到大的顺序遍历树中存在的所有数值）
    void dfs(int u,int depth,int val){
        if(depth<0){
            if(endcnt[u]>0){
                cout<<"Found val:"<<val<<" (count:"<<endcnt[u]<<")\n";
            }
            return;
        }
        for(int bit=0;bit<=1;bit++){
            if(tree[u][bit]&&cnt[tree[u][bit]]>0){
                dfs(tree[u][bit],depth-1,val|(bit<<depth));
            }
        }
    }

    void print_all(){
        dfs(0,BITS-1,0);
    }
}trie;
```



### 字符串哈希

用于快速比较两个子串是否相等。把字符串看成以 `base` 为底的多项式，维护前缀哈希 `h[i]` 与幂 `pw[i]`。对子串 $[l,r]$，减去前面部分的贡献即可：

$$
H(l,r)=\bigl(h[r]-h[l-1]\cdot pw[r-l+1]\bigr)\bmod mod
$$

采用两组不同的 `base` 和模数降低碰撞概率，这里取 `base1=13331`、`base2=131313`，也可以换成 `131` 等其他值，取值需小于对应模数。比较时要求**子串长度相同、两组哈希值均相同**；哈希仍存在碰撞，不能保证绝对正确。不同字符串构造的 `StringHash` 使用相同参数，可以直接比较返回值。

**时间复杂度：** 预处理 $O(n)$，单次查询 $O(1)$。

```c++
const int mod1=1000000007,mod2=1000000009;
const int base1=13331,base2=131313;

struct StringHash{
    vector<int> h1,h2,pw1,pw2;

    StringHash(const string& s){
        int n=s.size();
        h1.assign(n+1,0);
        h2.assign(n+1,0);
        pw1.assign(n+1,1);
        pw2.assign(n+1,1);
        for(int i=1;i<=n;i++){
            int x=(unsigned char)s[i-1]+1;
            h1[i]=(h1[i-1]*base1+x)%mod1;
            h2[i]=(h2[i-1]*base2+x)%mod2;
            pw1[i]=pw1[i-1]*base1%mod1;
            pw2[i]=pw2[i-1]*base2%mod2;
        }
    }

    pair<int,int> get(int l,int r) const{
        int x=(h1[r]-h1[l-1]*pw1[r-l+1]%mod1+mod1)%mod1;
        int y=(h2[r]-h2[l-1]*pw2[r-l+1]%mod2+mod2)%mod2;
        return {x,y};
    }
};

// 查询要求1<=l<=r<=字符串长度
// StringHash hs(s),ht(t);
// 等长子串比较：hs.get(l1,r1)==ht.get(l2,r2)
// 乘法依赖全局的#define int long long，避免32位溢出
```

### KMP

用于在文本串 `s` 中查找模式串 `p` 的所有出现位置，允许重叠匹配。传入原字符串即可，模式串内部转为 **1-based**，返回的匹配起点也是 **1-based**；模式串需非空。

- `ne[i]`：`p[1..i]` 的最长相等真前缀与真后缀的长度，不能包含整个 `p[1..i]`，所以 `ne[1]=0`。
- `j`：当前已经匹配的模式串前缀长度。失配时令 `j=ne[j]`，保留已匹配部分中仍可能作为前缀的最长后缀，再尝试匹配当前字符。
- 完整匹配后也要令 `j=ne[j]`，继续寻找可能重叠的匹配。例如 `s="ababa"`、`p="aba"`，起点为 `1,3`。

**时间复杂度：** 构造 $O(m)$，单次匹配 $O(n)$，其中 $n=|s|$、$m=|p|$。

```c++
struct KMP{
    int m;
    string p;
    vector<int> ne;

    KMP(const string& t):m(t.size()),p(" "+t),ne(m+1,0){
        for(int i=2,j=0;i<=m;i++){
            while(j && p[i]!=p[j+1]) j=ne[j];
            if(p[i]==p[j+1]) j++;
            ne[i]=j;
        }
    }

    vector<int> match(const string& s) const{
        int n=s.size();
        vector<int> ans;
        for(int i=1,j=0;i<=n;i++){
            // s保持原字符串，s[i-1]对应文本串的第i个字符
            while(j && s[i-1]!=p[j+1]) j=ne[j];
            if(s[i-1]==p[j+1]) j++;
            if(j==m){
                ans.push_back(i-m+1);
                j=ne[j];// 保留公共前后缀，允许重叠匹配
            }
        }
        return ans;
    }
};

void solve(){
    string s,p;
    cin>>s>>p;// 先文本串，后模式串，均不含空白字符
    KMP kmp(p);
    auto ans=kmp.match(s);
    for(int x:ans) cout<<x<<'\n';
    // 前缀数组可通过kmp.ne[1..kmp.m]访问
}
```

#### 公共前后缀与循环节

对长度为 $n$ 的非空串构造 `KMP kmp(s)`。从 `kmp.ne[n]` 开始，不断令 `j=kmp.ne[j]`，直到 `j=0`，就能按长度递减枚举所有非空、且不等于原串的公共前后缀。

令 $p=n-\mathrm{ne}[n]$，则 $p$ 是最短周期：将字符串向右移动 $p$ 位后，重叠部分仍然相等。若还要求原串由某个短串**完整重复**得到，则需满足 $n\bmod p=0$，否则最短循环节长度为 $n$。例如 `ababa` 的最短周期为 $2$，但不能由 `ab` 完整重复得到。

**时间复杂度：** 前缀数组求出后，枚举公共前后缀 $O(n)$，求最短周期与循环节 $O(1)$。

### Z 函数与扩展 KMP

`z[i]` 表示字符串从第 $i$ 位开始的后缀与整个字符串的最长公共前缀长度，约定 `z[1]=n`。它比较的是“前缀和某个后缀”；KMP 的 `ne[i]` 则比较 `s[1..i]` 的真前缀与真后缀，二者含义不同。

例如 `s="ababa"` 时，`z[1..5]={5,0,3,0,1}`：从第 $3$ 位开始的 `aba` 与原串前 $3$ 个字符相同，所以 `z[3]=3`。

维护与前缀相同、且右端点最远的区间 $[l,r]$。若 $i\le r$，`s[i]` 对应前缀的第 `i-l+1` 位，可以复用 `z[i-l+1]`，但已知相等的部分不能超过右边界，因此先取 `min(r-i+1,z[i-l+1])`，再向右比较尚未确定的部分。每个位置至多多做一次失配比较，成功扩展只会推进右边界，因此总比较次数为线性。

扩展 KMP 将比较对象换成两个字符串：`ex[i]` 表示文本串 `s` 从第 $i$ 位开始的后缀与模式串 `p` 的最长公共前缀长度。先求 `p` 的 Z 数组，再用同样的区间复用过程扫描 `s`；`ex[i]==p.size()` 就表示该处完整匹配。模式串需非空。

**时间复杂度：** Z 函数 $O(n)$；扩展 KMP $O(n+m)$，其中 $n=|s|$、$m=|p|$。

```c++
vector<int> get_z(const string& s){
    int n=s.size();
    string t=" "+s;
    vector<int> z(n+1,0);
    if(n==0) return z;
    z[1]=n;
    for(int i=2,l=0,r=0;i<=n;i++){
        if(i<=r) z[i]=min(r-i+1,z[i-l+1]);
        while(i+z[i]<=n && t[z[i]+1]==t[i+z[i]]) z[i]++;
        if(i+z[i]-1>r){
            l=i;
            r=i+z[i]-1;
        }
    }
    return z;
}

vector<int> exkmp(const string& s,const string& p){
    int n=s.size(),m=p.size();
    auto z=get_z(p);
    vector<int> ex(n+1,0);
    for(int i=1,l=0,r=0;i<=n;i++){
        if(i<=r) ex[i]=min(r-i+1,z[i-l+1]);
        while(ex[i]<m && i+ex[i]<=n && s[i+ex[i]-1]==p[ex[i]]){
            ex[i]++;
        }
        if(i+ex[i]-1>r){
            l=i;
            r=i+ex[i]-1;
        }
    }
    return ex;
}
```

### Manacher（最长回文子串）

用于求最长回文**子串**，也能在预处理后判断任意子串是否为回文。在相邻字符之间以及首尾插入分隔符，将奇数长度和偶数长度的回文统一处理。代码用整数 `-1` 作为分隔符，原字符转换为非负整数，避免与输入字符冲突。

`d[i]` 是处理后字符串以第 $i$ 位为中心、**包含中心**的最大回文半径，故对应原串的回文长度为 `d[i]-1`。维护右端点最远的回文区间 $[l,r]$；区间内的位置先利用镜像中心 `l+r-i` 的半径，再向外扩展尚未确定的部分。

例如 `aba` 处理后为 `#a#b#a#`，这里用 `#` 表示分隔符。以第 $4$ 位的 `b` 为中心，半径为 $4$，对应原串长度为 $3$ 的回文 `aba`。因为 $[l,r]$ 本身是回文，对称位置的匹配结果可以复用；超过右边界的部分仍需实际比较。

`pos,len` 保存最长回文子串的起点与长度，长度相同时保留最先找到的一个；空串时二者均为 `0`。原串子串 $[l,r]$ 的中心映射到处理后的第 $l+r$ 位，半径至少为 $r-l+2$ 时，该子串就是回文。

**时间复杂度：** 预处理及求最长回文 $O(n)$，单次回文判断 $O(1)$。

```c++
struct Manacher{
    vector<int> d;
    int pos=0,len=0;

    Manacher(const string& s){
        int n=s.size(),m=2*n+1;
        vector<int> t(m+1,-1);
        for(int i=1;i<=n;i++) t[2*i]=(unsigned char)s[i-1];
        d.assign(m+1,1);
        for(int i=1,l=0,r=0;i<=m;i++){
            if(i<=r) d[i]=min(r-i+1,d[l+r-i]);
            while(i-d[i]>=1 && i+d[i]<=m && t[i-d[i]]==t[i+d[i]]){
                d[i]++;
            }
            if(i+d[i]-1>r){
                l=i-d[i]+1;
                r=i+d[i]-1;
            }
            if(d[i]-1>len){
                len=d[i]-1;
                pos=(i-d[i]+2)/2;
            }
        }
    }

    bool is_palindrome(int l,int r) const{
        return d[l+r]>=r-l+2;// 要求1<=l<=r<=原串长度
    }
};

// Manacher man(s);
// 最长回文子串：s.substr(man.pos-1,man.len)，原串需非空
// 判断区间：man.is_palindrome(l,r)
```

### 最小表示法

用于求字符串所有循环移位中字典序最小的一个。例如 `baca` 的最小表示为 `abac`，起点是原串第 $4$ 位。将字符串复制一遍接在末尾，每种循环移位就对应一个长度为 $n$ 的连续子串。

维护两个候选起点 `i,j`，用 `k` 记录相等的前缀长度。首个不同字符确定哪一个候选更大，同时可以排除这个候选之后的 `k` 个起点：这些起点也能与另一侧相应偏移的起点比较，在同一处失配并判为更大。因此较大的一侧直接前进 `k+1` 位；若两个指针相遇，再跳过相同起点。

函数返回最小表示的 **1-based 起点**，多个起点产生相同结果时返回最小起点；空串返回 `0`。

**时间复杂度：** $O(n)$。

```c++
int min_rotation(const string& s){
    int n=s.size();
    if(n==0) return 0;
    string t=" "+s+s;
    int i=1,j=2,k=0;
    while(i<=n && j<=n && k<n){
        if(t[i+k]==t[j+k]){
            k++;
            continue;
        }
        if((unsigned char)t[i+k]>(unsigned char)t[j+k]){
            i+=k+1;
            if(i==j) i++;
        }
        else{
            j+=k+1;
            if(i==j) j++;
        }
        k=0;
    }
    return min(i,j);
}

// int pos=min_rotation(s);
// string ans=(s+s).substr(pos-1,s.size());// 原串需非空
```

### AC 自动机（多模式匹配）

用于统计多个模式串在一个文本串中的出现次数，允许重叠。先将所有模式串插入 Trie，再按 BFS 顺序建立 `fail`：`fail[u]` 指向当前节点对应字符串的最长真后缀，且这个后缀也是 Trie 中的某个前缀。失配时沿 `fail` 跳转，继续利用已经匹配的后缀。

建图时将缺失转移补成 `tr[fail[u]][c]`，扫描文本时每个字符便只需走一次转移。扫描到节点 `u` 时给 `cnt[u]` 加一；最后按 BFS 的逆序把 `cnt[u]` 累加到 `cnt[fail[u]]`，因为一次较长串的匹配也包含它的这些后缀。模式串终止节点的计数就是答案。

例如模式串有 `she` 和 `he`，扫描文本 `she` 后停在 `she` 的终止节点。它的 `fail` 指向 `he` 的终止节点，倒序累加后两者的出现次数都为 $1$，不必在扫描每个字符时反复枚举所有后缀。

模板仅处理小写英文字母，模式串需非空。**先完成所有 `insert()`，再调用一次 `build()`**，之后可以多次 `count()` 查询不同文本。`insert()` 返回终止节点，重复模式串会返回相同节点，查询时各自得到相同次数。

**时间复杂度：** 插入总长为 $L$ 的模式串 $O(L)$；建图 $O(26V)$；单次统计 $O(n+V)$，其中 $V$ 为节点数，$n$ 为文本串长度。

```c++
struct AC{
    vector<array<int,26>> tr;
    vector<int> fail,ord;

    AC(){
        tr.push_back({});// 根节点编号为0
        fail.push_back(0);
    }

    int insert(const string& s){
        int u=0;
        for(char ch:s){
            int c=ch-'a';
            if(!tr[u][c]){
                tr[u][c]=tr.size();
                tr.push_back({});
                fail.push_back(0);
            }
            u=tr[u][c];
        }
        return u;
    }

    void build(){
        queue<int> q;
        for(int c=0;c<26;c++){
            if(tr[0][c]) q.push(tr[0][c]);
        }
        while(!q.empty()){
            int u=q.front();
            q.pop();
            ord.push_back(u);
            for(int c=0;c<26;c++){
                int v=tr[u][c];
                if(v){
                    fail[v]=tr[fail[u]][c];
                    q.push(v);
                }
                else tr[u][c]=tr[fail[u]][c];
            }
        }
    }

    vector<int> count(const string& s) const{
        vector<int> cnt(tr.size(),0);
        int u=0;
        for(char ch:s){
            u=tr[u][ch-'a'];
            cnt[u]++;
        }
        for(int i=(int)ord.size()-1;i>=0;i--){
            int v=ord[i];
            cnt[fail[v]]+=cnt[v];
        }
        return cnt;
    }
};

void solve(){
    int n;
    cin>>n;// 模式串个数，接着读入n个模式串和一个文本串
    AC ac;
    vector<int> ed(n+1);
    for(int i=1;i<=n;i++){
        string p;
        cin>>p;
        ed[i]=ac.insert(p);
    }
    ac.build();
    string s;
    cin>>s;
    auto cnt=ac.count(s);
    for(int i=1;i<=n;i++) cout<<cnt[ed[i]]<<'\n';
}
```

## 数学

### 等差数列

相邻两项的差固定为 $d$。第 $n$ 项、前 $n$ 项和分别为

$$
a_n=a_1+(n-1)d,
$$

$$
S_n=\frac{n(a_1+a_n)}{2}
=na_1+\frac{n(n-1)}{2}d.
$$

区间 $[l,r]$ 有 $r-l+1$ 项，和为 $(r-l+1)(a_l+a_r)/2$，也可以算 $S_r-S_{l-1}$。

碰到“每次比上次多固定数量”，先把第几次和实际数值对应起来。第一项是 $a_1$，走到第 $n$ 项只增加了 $n-1$ 次；如果从第 $0$ 次开始编号，公式也要跟着改。

常用的求和式：

$$
\sum_{i=1}^{n}i=\frac{n(n+1)}2,\qquad
\sum_{i=1}^{n}i^2=\frac{n(n+1)(2n+1)}6,
$$

$$
\sum_{i=1}^{n}i^3=\left(\frac{n(n+1)}2\right)^2.
$$

整数求和时先约掉分母，或用 `__int128` 算中间乘积，避免答案没溢出、乘法先溢出。取模时不能直接把模后的数除以 $2$，要先在整数中约分，或在逆元存在时乘逆元。

### 等比数列

满足 $a_{i+1}=qa_i$，其中 $q$ 为固定公比。

$$
a_n=a_1q^{n-1},\qquad
S_n=
\begin{cases}
na_1,&q=1,\\
a_1\dfrac{q^n-1}{q-1},&q\ne1.
\end{cases}
$$

把 $S_n$ 乘上 $q$ 再与原式相减，中间各项抵消，就得到求和式。这个式子也适用于 $q=0$、负公比；用到无限项求和时则必须有 $|q|<1$：

$$
\sum_{i=0}^{\infty}q^i=\frac1{1-q}.
$$

等比增长的序列不一定要求精确求和。有时只需要证明“小的数全部加起来，仍然影响不了当前的大数”，就能确定贪心顺序，见[增长序列上的贪心](#增长序列上的贪心)。

**取模求等比和时，$q\ne1$ 不代表 $q-1$ 一定有逆元。** 可以用下面的倍增，返回 $q^n$ 和 $1+q+\cdots+q^{n-1}$，不需要除法。要求 $n\ge0$、$1\le mod\le10^{18}$。

```c++
pii power_sum(int q,int n,int mod){
    q=(q%mod+mod)%mod;
    if(n==0) return {1%mod,0};
    auto [p,s]=power_sum(q,n/2,mod);
    int pp=(__int128)p*p%mod;
    int ss=(__int128)s*(1+p)%mod;
    if(n&1){
        ss=(ss+pp)%mod;
        pp=(__int128)pp*q%mod;
    }
    return {pp,ss};
}
```

偶数项时，后半段是前半段乘 $q^{n/2}$；奇数项再补上最后一项。原数列前 $n$ 项和为 `a1*power_sum(q,n,mod).second` 再取模，乘法同样注意溢出。时间复杂度 $O(\log n)$。

### 整除、上取整与下取整

对非负整数 $a$ 和正整数 $b$：

$$
\left\lfloor\frac ab\right\rfloor=a/b,\qquad
\left\lceil\frac ab\right\rceil=a/b+[a\bmod b\ne0].
$$

上取整也常写 `(a+b-1)/b`，但前一种写法不会在加法时溢出。比如每组最多装 $b$ 个，装完 $a$ 个至少需要向上取整；完整装满了多少组则向下取整。

C++ 的整数除法向零截断，负数不能直接套上面的写法。例如 `-5/2` 是 $-2$，数学上的下取整是 $-3$。下面要求 $b>0$：

```c++
int floor_div(int a,int b){
    return a/b-(a%b<0);
}
int ceil_div(int a,int b){
    return a/b+(a%b>0);
}
```

### 整除分块

对固定非负整数 $d$，$\lfloor d/i\rfloor$ 只有 $O(\sqrt d)$ 个不同值。若当前左端点是 $l$，商为 $q=\lfloor d/l\rfloor>0$，商保持为 $q$ 的最远右端点为

$$
r=\left\lfloor\frac dq\right\rfloor.
$$

把这整段的贡献一次算完，再令 $l=r+1$。$q=0$ 时不能再算 $d/q$，需要单独处理剩余部分。

#### 例题

##### CF 2260B Monocarp and Projects {#example-cf-2260b}

[题目链接](https://codeforces.com/contest/2260/problem/B)

求 $\sum_{i=0}^{k-1}(y+i)\bmod(x+i)$，原题保证 $1\le x\le y\le10^6$、$k\le10^{12}$。两者同步增加，差值 $d=y-x$ 不变，因此每项等于

$$
d-\left\lfloor\frac d{x+i}\right\rfloor(x+i).
$$

当 $x+i>d$，剩余每项都等于 $d$，直接乘剩余月份。原题只需模拟到这里，时间复杂度 $O(\min(k,d+1))$：


```c++
void solve(){
    int x,y,k;
    cin>>x>>y>>k;
    int ans=0;
    int pos=-1;
    int diff=y-x;

    for(int i=0;i<k;i++){
        if((y+i)/(x+i)==1){
            ans+=(y+i)%(x+i);
            pos=i;
            break;
        }else{
            ans+=(y+i)%(x+i);
        }
    }

    if(pos!=-1){
        ans+=diff*(k-pos-1);
    }

    cout<<ans<<endl;
}
```

如果差值更大，还可以对商相同的区间分块。块内的余数是一段公差为负商的等差数列，用首尾和公式整段累加，复杂度为 $O(\sqrt d)$。下面代码仍按原题的 64 位答案范围书写，扩大范围时要相应检查求和乘积。

```c++
void solve(){
    int x,y,k;
    cin>>x>>y>>k;
    int ans=0;
    int diff=y-x;

    while(k && x<=diff){
        int l=diff/x;
        int c=diff/l;
        int cnt=min(k,c-x+1);

        int ft=diff-l*x;
        int ed=diff-l*(x+cnt-1);

        ans += (ft+ed)*cnt/2;

        k -= cnt;
        x += cnt;
    }

    if(k){
        ans += k*diff;
    }
    cout<<ans<<endl;
}
```

### 位运算

#### 不进位加法

对非负整数 $a,b$，有：

$$
a+b=(a\oplus b)+2(a\&b)
$$

当且仅当 $a\&b=0$ 时，两数没有重叠的 $1$，相加不进位，此时：

$$
a+b=a\oplus b
$$

#### 不退位减法

对非负整数 $a\ge b$，有以下恒等式，其中 $\sim a$ 表示按位取反：

$$
a-b=(a\oplus b)-2\bigl((\sim a)\&b\bigr)
$$

当且仅当 $a\&b=b$ 时，$b$ 为 $1$ 的位置上 $a$ 也为 $1$，相减不退位，即不需要向高位借位，此时：

$$
a-b=a\oplus b
$$

条件 $a\&b=b$ 也表示 $b$ 是 $a$ 的子掩码。

### 最大公约数

时间复杂度为 $O(log(\min{(a,b)}))$

```c++
int gcd(int a,int b){
    if(b==0) return a;
    return gcd(b,a%b);
}
```

```c++
int gcd(int a,int b){
	while(b){
        int temp=b;
        b=a%b;
        a=temp;
    }
    return a;
}
```

### 最小公倍数

```c++
int lcm(int a,int b){
    return a/gcd(a,b)*b;
}
```

#### gcd、lcm 与连续分段

##### 例题

###### CF 1798C Candy Store {#example-cf-1798c}

[题目链接](https://codeforces.com/contest/1798/problem/C)

第 $i$ 种糖果有 $a_i$ 个，单价为 $b_i$，可以选因子 $d_i\mid a_i$ 个糖果包装，包价为 $b_i d_i$。把序列分成尽量少的连续段，每段统一包价。

统一价格 $k$ 必须满足 $b_i\mid k\mid a_i b_i$。设 $l=\operatorname{lcm}(b_i)$、$g=\gcd(a_i b_i)$，存在统一价格当且仅当 $l\mid g$，满足时直接选 $k=l$。

一段已经不合法，再加入元素只会增加限制，不可能重新合法。因此从左到右尽量延长，失败时从当前元素另开一段。时间复杂度 $O(n\log A)$。原题范围下，中间的 lcm 乘积不超过 $10^{17}$；更大范围要在求 lcm 前检查溢出。


```c++
int gcd(int a,int b){
    if(b==0) return a;
    return gcd(b,a%b);
}
int lcm(int a,int b){
    return a/gcd(a,b)*b;
}

void solve(){
    int n;
    cin>>n;
    vector<int> a(n),b(n);// 数量 价格
    for(int i=0;i<n;i++){
        cin>>a[i]>>b[i];
    }

    int g=0,l=1;
    int cnt=1;
    for(int i=0;i<n;i++){
        g=gcd(g,a[i]*b[i]);
        l=lcm(l,b[i]);
        if(g%l!=0){
            g=a[i]*b[i];
            l=b[i];
            cnt++;
        }
    }
    cout<<cnt<<endl;

}
```

### 快速幂与乘法逆元

计算  $a^b mod MOD$

```c++
int qpow(int a,int b){
    int ret=1;
    while(b){
        if(b&1) ret = ret*a%MOD;
        a=a*a%MOD;
        b >>= 1;
    }
    return ret;
}
int inv(int x){
    return qpow(x,MOD-2);
}
```

$\frac{a}{b} \bmod m \equiv a \cdot b^{m-2} \pmod{m}$

调用：`a*inv(b)%MOD`

### 埃氏筛法

时间复杂度为 $O(n \log \log n)$ 

```c++
// 筛出 [1,n] 的所有质数
vector<int> primes;
vector<int> is_prime;// 1表示质数，0表示合数

void sieve(int n){
    is_prime.assign(n+1,1);
    primes.clear();
    is_prime[0]=is_prime[1]=0;
    for(int i=2;i<=n;i++){
        if(is_prime[i]){
            primes.push_back(i);
            if(i*i<=n){
                for(int j=i*i;j<=n;j+=i){
                    is_prime[j]=0;
                }
            }
        }
    }
}
```

这个合法上界不要开太大



### 质因数分解

试除时不断除尽当前因子，最后若剩余数大于 $1$，它就是一个质因子。单次分解最坏 $O(\sqrt{x})$。

例题：[P2043 质因子分解](https://www.luogu.com.cn/problem/P2043)，输出 $n!$ 的质因子及指数，$n\le10^4$。逐个分解 $2\sim n$ 并累计即可，时间复杂度上界 $O(n\sqrt n)$。

若已筛出质数，也可以直接用勒让德公式计算 $n!$ 中质数 $p$ 的指数：

$$
\sum_{j\ge1}\left\lfloor\frac{n}{p^j}\right\rfloor.
$$

实现时反复执行 `x/=p` 并累加商，避免计算 $p^j$ 溢出。

```c++
const int N=2e5+10;
int n;
int cnt[N];

void divide(int x){
    // 试除法分解
    for(int i=2;i*i<=x;i++){
        while(x%i==0){
            cnt[i]++;
            x /= i;
        }
    }
    // 最后剩的大质数
    if(x>1) cnt[x]++;
}

void solve(){
    cin>>n;
    for(int i=2;i<=n;i++){
        divide(i);
    }

    for(int i=2;i<=n;i++){
        if(cnt[i]!=0) cout<<i<<" "<<cnt[i]<<endl;
    }
}
```

### 取模运算

```c++
const int MOD = 1e9 + 7;
// (a + b) % MOD
int add(int a, int b) {
  int ret = a + b;
  if (ret >= MOD) ret -= MOD;
  return ret;
}
// (a - b) % MOD
int sub(int a, int b) {
  int ret = a - b;
  if (ret < 0) ret += MOD;
  return ret;
}
// (a * b) % MOD
int mul(int a, int b) {
  return 1LL * a * b % MOD;
}
// (a / b) % MOD = a * inv(b) % MOD
int div_mod(int a, int b) {
  return mul(a, inv(b));
}
// 将任意整数 x 转为 [0, MOD-1] 范围
int norm(int x) {
  return (x % MOD + MOD) % MOD;
}
```



### 浮点数二分

```c++
// 浮点数二分求平方根
// 公式：x 的平方根满足 mid^2 <= x < (mid+eps)^2
double sqrt_binary(double x) {
  double l = 0, r = x;
  for (int i = 0; i < 100; i++) { // 固定迭代次数，保证精度
    double mid = (l + r) / 2;
    if (mid * mid < x) l = mid;  // mid^2 < x，答案在 [mid, r]
    else r = mid;         // mid^2 >= x，答案在 [l, mid]
  }
  return l;
}
```

### 三分

#### 浮点三分

（实数域单峰函数求极值）

假设函数 `f(x)` 在区间 `[l, r]` 上是单峰的，求极小值点（极大值只需改比较符号）。

```c++
// 浮点数三分
// 单谷函数（先减后增，求谷底）
double f(double x){
    return (x-3.14159)*(x-3.14159)+10.0;
}
double ternary_search_float(double l,double r){
    for(int i=0;i<100;i++){
        double m1=l+(r-l)/3.0;
        double m2=r-(r-l)/3.0;
        if(f(m1)<f(m2)){
            r=m2;
        }
        else l=m1;
    }
    return l;
}
void solve(){
    double ans=ternary_search_float(-1.0,100.0);
}
```

#### 整数三分

（离散域严格单峰函数求最值）

适用于定义在整数区间上的凸/凹函数。以**求最小值**为例（求最大值改符号）。

```c++
// 整数三分 
// 单谷函数（先减后增，求谷底）
double f(int x){
    return (x-5)*(x-5)+10;
}

int ternary_search_int(int l,int r){

    while(r-l>2){
        int m1=l+(r-l)/3;
        int m2=r-(r-l)/3;
        if(f(m1)<f(m2)){
            r=m2;
        }
        else l=m1;
    }
    int res=l;
    for(int i=l+1;i<=r;i++){
        if(f(i)<f(res)) res=i;
    }
    return res;
}
void solve(){
    int ans=ternary_search_int(0,100);
}
```



### 组合数

**一：小数据 / 无模数 / 精确值**

（$n \le 62$）

- **应用场景**：结果在 `unsigned long long` 范围内，不取模。
- **时间复杂度**：$O(m)$。
- **核心技巧**：利用 $C(n, m) = \frac{n \times (n-1) \times \dots \times (n-m+1)}{1 \times 2 \times \dots \times m}$，**边乘边除**防止溢出

```c++
#define ull unsigned long long

ull C1(ull n,ull m){
    if(m>n)return 0;
    if(m>n-m)m=n-m;
    ull res=1;
    for(ull i=1;i<=m;i++){
        res=res*(n-i+1)/i;
    }
    return res;
}
```

**二：大数据 + 静态模质数**

（$n, m \le 10^6$，$P$ 为大质数如 $10^9+7$ 或 $998244353$）

- **应用场景**：竞赛中最常见的预处理场景，多组询问（$O(1)$ 回答）。
- **时间复杂度**：预处理 $O(N)$，单次查询 $O(1)$。
- **核心技巧**：根据费马小定理（$a^{P-2} \equiv a^{-1} \pmod P$），预处理阶乘 `fact` 和阶乘逆元 `invfact`

```c++
#define int long long

const int MOD=1e9+7;
const int N=1e6+5;
int fact[N],inv[N];

int qpow(int a,int b){
    int res=1;
    a%=MOD;
    while(b){
        if(b&1)res=res*a%MOD;
        a=a*a%MOD;
        b>>=1;
    }
    return res;
}

void init(){
    fact[0]=1;
    inv[0]=1;
    for(int i=1;i<N;i++)fact[i]=fact[i-1]*i%MOD;
    inv[N-1]=qpow(fact[N-1],MOD-2);
    for(int i=N-2;i>=1;i--)inv[i]=inv[i+1]*(i+1)%MOD;
}

int C(int n,int m){
    if(m<0||m>n)return 0;
    return fact[n]*inv[m]%MOD*inv[n-m]%MOD;
}
```

**三：超大数据 + 模小质数**

（$n, m \le 10^{18}$，$P \le 10^5$ 且 $P$ 为质数）

- **应用场景**：$n, m$ 极高但模数 $P$ 较小，需要用到 **卢卡斯定理（Lucas Theorem）**：

  $$\binom{n}{m} \equiv \binom{n \bmod P}{m \bmod P} \times \binom{\lfloor n/P \rfloor}{\lfloor m/P \rfloor} \pmod P$$

- **时间复杂度**：预处理 $O(P)$，单次查询 $O(\log_P n)$。

```c++
#define int long long

int qpow(int a,int b,int p){
    int res=1;
    a%=p;
    while(b){
        if(b&1)res=res*a%p;
        a=a*a%p;
        b>>=1;
    }
    return res;
}

int C(int n,int m,int p){
    if(m>n)return 0;
    int num=1,den=1;
    for(int i=0;i<m;i++){
        num=num*(n-i)%p;
        den=den*(i+1)%p;
    }
    return num*qpow(den,p-2,p)%p;
}

int lucas(int n,int m,int p){
    if(m==0)return 1;
    return C(n%p,m%p,p)*lucas(n/p,m/p,p)%p;
}
```

**四：中等数据 + 动态模数/非质数**

（$n, m \le 5000$）

- **应用场景**：模数不固定，或者模数不为质数（无法使用逆元）。
- **时间复杂度**：预处理 $O(N^2)$，单次查询 $O(1)$。
- **核心技巧**：杨辉三角递推 $\binom{n}{m} = \binom{n-1}{m-1} + \binom{n-1}{m}$。

```c++
#define int long long

const int N=5005;
int C[N][N];

void init(int mod){
    for(int i=0;i<N;i++){
        C[i][0]=1;
        for(int j=1;j<=i;j++){
            C[i][j]=(C[i-1][j-1]+C[i-1][j])%mod;
        }
    }
}
```

**总结**

- **$N \le 62$ 无模数** $\rightarrow$ **一**（直接计算 $O(M)$）
- **$N \le 10^6$ 模大质数** $\rightarrow$ **二**（阶乘逆元预处理 $O(N) + O(1)$，**最常用**）
- **$N \le 10^{18}$ 模小质数** $\rightarrow$ **三**（Lucas 定理 $O(\log_P N)$）
- **$N \le 5000$ 模任意数** $\rightarrow$ **四**（杨辉三角递推 $O(N^2)$）



### 总方案减去冲突方案

#### 例题

##### CF 1475C Ball in Berland {#example-cf-1475c}

[题目链接](https://codeforces.com/contest/1475/problem/C)

给定 $k$ 对不重复的男女组合，选两对且不能共用任何人。先算全部两对的选法，再减去共用男生或共用女生的情况：

$$
\binom{k}{2}-\sum_i\binom{cnta_i}{2}-\sum_j\binom{cntb_j}{2}.
$$

两条不同组合不可能同时共用两个人，所以没有重复减。若允许重复的男女组合，就要补回同时共用两端的部分，不能直接套这个式子。时间复杂度 $O(a+b+k)$。


```c++
void solve(){
    int a,b,k;
    cin>>a>>b>>k;

    vector<int> cnta(a+1);
    vector<int> cntb(b+1);

    for(int i=0;i<k;i++){
        int x;
        cin>>x;
        cnta[x]++;
    }
    for(int i=0;i<k;i++){
        int x;
        cin>>x;
        cntb[x]++;
    }

    int ans=k*(k-1)/2;
    for(int i=1;i<=a;i++){
        ans -= cnta[i]*(cnta[i]-1)/2;
    }
    for(int i=1;i<=b;i++){
        ans -= cntb[i]*(cntb[i]-1)/2;
    }

    cout<<ans<<endl;
}
```

## 计算几何

### 精度与使用约定

平面直角坐标系中，$x$ 轴向右、$y$ 轴向上，逆时针为正方向。点集、多边形使用 **0-based** 的 `vector<Point>`，不在末尾重复存放第一个点；访问下一点时写 `p[(i+1)%n]`。

坐标使用 `long double`。

```c++
using ld=long double;
const ld eps=1e-10L;
const ld PI=acosl(-1.0L);

int sgn(ld x){
    if(x>eps) return 1;
    if(x<-eps) return -1;
    return 0;
}

// 浮点数相等：sgn(a-b)==0
// 输出：cout<<fixed<<setprecision(10)<<ans<<'\n';
```

`eps` 用于浮点数判零，按坐标范围和题目精度调整。整数坐标的共线、方向和相交判断用整数计算，乘法可能溢出时用 `__int128`。

**排序比较器不要用 `eps` 判断大小**，否则可能破坏严格弱序。排序直接按坐标比较，几何判断再使用 `sgn()`。

### 点与向量

点表示位置，向量表示方向和位移。二者共用 `Point` 存储：`b-a` 是从点 $A$ 指向点 $B$ 的向量，`a+v` 是将点 $A$ 沿向量 $v$ 平移。

```c++
struct Point{
    ld x=0,y=0;
    Point()=default;
    Point(ld x,ld y):x(x),y(y){}

    Point operator+(const Point& b) const{
        return {x+b.x,y+b.y};
    }
    Point operator-(const Point& b) const{
        return {x-b.x,y-b.y};
    }
    Point operator*(ld k) const{
        return {x*k,y*k};
    }
    Point operator/(ld k) const{
        return {x/k,y/k};// 要求k非零
    }
    bool operator<(const Point& b) const{
        if(x!=b.x) return x<b.x;
        return y<b.y;
    }
    bool operator==(const Point& b) const{
        return x==b.x && y==b.y;// 精确去重，不用于近似相等判断
    }
};

bool same(Point a,Point b){
    return sgn(a.x-b.x)==0 && sgn(a.y-b.y)==0;
}

ld dot(Point a,Point b){
    return a.x*b.x+a.y*b.y;
}

ld cross(Point a,Point b){
    return a.x*b.y-a.y*b.x;
}

ld norm2(Point a){
    return dot(a,a);// 长度的平方
}

ld len(Point a){
    return sqrtl(norm2(a));
}

ld dist(Point a,Point b){
    return len(a-b);
}
```

比较两点距离大小时可比较 `norm2(a-b)`，避免开根号；中点为 `(a+b)/2`。上述操作均为 $O(1)$。

### 点积与叉积

#### 点积：夹角与投影

设两个向量为 $a=(x_1,y_1)$、$b=(x_2,y_2)$，夹角为 $\theta\in[0,\pi]$：

$$
a\cdot b=x_1x_2+y_1y_2=|a||b|\cos\theta
$$

对于两个非零向量，点积大于 $0$ 表示夹锐角，等于 $0$ 表示垂直，小于 $0$ 表示夹钝角。向量 $a$ 在非零向量 $b$ 方向上的投影向量为：

$$
\operatorname{proj}_b(a)=b\frac{a\cdot b}{|b|^2}
$$

#### 叉积：方向与面积

二维叉积是一个有符号的数：

$$
a\times b=x_1y_2-y_1x_2
$$

对有向直线 $A\to B$，令 $v=B-A$、$w=P-A$：

| `sgn(cross(v,w))` | 点 $P$ 的位置 |
| --- | --- |
| $1$ | 直线左侧，即 $A\to B\to P$ 逆时针转向 |
| $-1$ | 直线右侧，即顺时针转向 |
| $0$ | 三点共线；仍需另外判断 $P$ 是否在线段上 |

两个非零向量叉积为 $0$ 表示平行，点积为 $0$ 表示垂直。三角形面积为：

$$
S_{ABC}=\frac{|(B-A)\times(C-A)|}{2}
$$

```c++
ld area(Point a,Point b,Point c){
    return fabsl(cross(b-a,c-a))/2;
}
```

#### 整数坐标的方向判断

整数点用 `long long` 存坐标，计算叉积时**先转 `__int128` 再减、乘**。坐标绝对值不超过 $10^{18}$ 时，叉积可放入有符号 `__int128`；更大范围需重新核算。

```c++
struct IPoint{
    long long x,y;
};

__int128 icross(IPoint a,IPoint b,IPoint c){
    __int128 x1=(__int128)b.x-a.x;
    __int128 y1=(__int128)b.y-a.y;
    __int128 x2=(__int128)c.x-a.x;
    __int128 y2=(__int128)c.y-a.y;
    return x1*y2-y1*x2;
}

int iturn(IPoint a,IPoint b,IPoint c){
    __int128 v=icross(a,b,c);
    if(v>0) return 1;
    if(v<0) return -1;
    return 0;// 1逆时针，-1顺时针，0共线
}

bool ionseg(IPoint p,IPoint a,IPoint b){
    return iturn(a,b,p)==0 &&
           min(a.x,b.x)<=p.x && p.x<=max(a.x,b.x) &&
           min(a.y,b.y)<=p.y && p.y<=max(a.y,b.y);
}

bool isegcross(IPoint a,IPoint b,IPoint c,IPoint d){
    // 包含端点接触、共线重叠，允许线段退化为点
    if(ionseg(a,c,d) || ionseg(b,c,d) ||
       ionseg(c,a,b) || ionseg(d,a,b)) return true;
    return iturn(a,b,c)*iturn(a,b,d)<0 &&
           iturn(c,d,a)*iturn(c,d,b)<0;
}
```

`ionseg()` 用叉积判共线，再检查横纵坐标是否均在两个端点的闭区间内；`isegcross()` 的跨立判断与后面的浮点版本相同。这些判断均为 $O(1)$，不需要 `eps`。

### 整点与 gcd

#### 整数方向约分

两个整点的坐标差为 $(dx,dy)$，且两点不同。令：

$$
g=\gcd(|dx|,|dy|),\qquad v=\left(\frac{dx}{g},\frac{dy}{g}\right)
$$

约分后的整数向量可以作为方向的键。例如 $(6,4)$ 和 $(3,2)$ 都变成 $(3,2)$，竖直方向也能直接表示，不需要计算浮点斜率。

统计同一条直线的方向时，还要统一正负：让 $dx>0$，或者 $dx=0$ 且 $dy>0$。统计从某个点出发的同一条射线时，正反方向不同，不能翻转符号。

```c++
pair<long long,long long> dir(long long dx,long long dy){
    // 要求(dx,dy)!=(0,0)，返回同一直线的方向
    long long g=std::gcd(abs(dx),abs(dy));
    dx/=g;
    dy/=g;
    if(dx<0 || (dx==0 && dy<0)){
        dx=-dx;
        dy=-dy;
    }
    return {dx,dy};
}
```

横纵坐标差及其绝对值需能放进 `long long`。枚举点 $A$，用 `map<pair<long long,long long>,int>` 统计其他点与 $A$ 的方向，可以统计经过 $A$ 的共线点；重复点单独计数。若区分射线，去掉翻转符号的 `if`。

**时间复杂度：** 单次约分 $O(\log M)$，其中 $M=\max(|dx|,|dy|)$。

#### 线段上的格点数

端点为整点，令 $g=\gcd(|x_2-x_1|,|y_2-y_1|)$。从起点每次走约分后的方向向量，走 $g$ 步到终点，因此线段上的格点数为：

$$
\text{含两个端点：}g+1
$$

两个端点不同时，内部格点数为：

$$
\text{不含端点：}g-1
$$

例如 $(0,0)$ 到 $(6,4)$，$g=2$，格点为 $(0,0),(3,2),(6,4)$。两个端点相同时，只有一个格点，内部格点数为 $0$。

```c++
long long lattice(IPoint a,IPoint b){
    // 含端点，要求坐标差、绝对值和答案不溢出long long
    long long dx=abs(b.x-a.x),dy=abs(b.y-a.y);
    return std::gcd(dx,dy)+1;
}
```

#### Pick 定理

对于顶点均为整点、不自交且没有孔洞的多边形，设面积为 $S$，内部格点数为 $I$，边界格点数为 $B$：

$$
S=I+\frac{B}{2}-1
$$

每条边含端点的格点数为 $g+1$，所有边相加会将每个顶点算两遍，所以边界格点数为：

$$
B=\sum_{i=0}^{n-1}\gcd(|x_{i+1}-x_i|,|y_{i+1}-y_i|)
$$

下标按 $n$ 取模。若已经用叉积求得两倍面积 $S_2$，则内部格点数为：

$$
I=\frac{S_2-B+2}{2}
$$

例如顶点为 $(0,0),(4,0),(0,3)$ 的三角形，$S_2=12$，$B=4+1+3=8$，所以 $I=3$。

### 夹角与旋转

#### 弧度与三角函数

$$
180^\circ=\pi,\qquad \text{弧度}=\text{角度}\times\frac{\pi}{180}
$$

设非零向量为 $(x,y)$，长度为 $r$，与 $x$ 轴正方向的有向角为 $\theta$：

$$
\cos\theta=\frac{x}{r},\qquad \sin\theta=\frac{y}{r}
$$

当 $x\ne0$ 时：

$$
\tan\theta=\frac{y}{x}
$$

| 角度 | 弧度 | $\sin$ | $\cos$ |
| --- | --- | --- | --- |
| $0^\circ$ | $0$ | $0$ | $1$ |
| $30^\circ$ | $\pi/6$ | $1/2$ | $\sqrt3/2$ |
| $45^\circ$ | $\pi/4$ | $\sqrt2/2$ | $\sqrt2/2$ |
| $60^\circ$ | $\pi/3$ | $\sqrt3/2$ | $1/2$ |
| $90^\circ$ | $\pi/2$ | $1$ | $0$ |

`atan2l(y,x)` 同时考虑两个坐标的符号，返回 $[-\pi,\pi]$ 内的方向角；`atanl(y/x)` 会丢失象限信息，也不能处理竖直方向。

#### 向量夹角与旋转

两个非零向量的夹角 $\theta\in[0,\pi]$ 满足：

$$
\theta=\arccos\frac{a\cdot b}{|a||b|}
$$

浮点误差可能使余弦值略微超出 $[-1,1]$，传入 `acosl()` 前要截断。

```c++
ld angle(Point a,Point b){
    // 要求a、b均为非零向量，返回[0,PI]
    ld c=dot(a,b)/len(a)/len(b);
    c=max(-1.0L,min(1.0L,c));
    return acosl(c);
}

Point rot(Point a,ld rad){
    // 绕原点逆时针旋转rad弧度，负数表示顺时针
    ld c=cosl(rad),s=sinl(rad);
    return {a.x*c-a.y*s,a.x*s+a.y*c};
}

Point rot90(Point a){
    return {-a.y,a.x};// 逆时针90度
}

// 点p绕点o旋转：o+rot(p-o,rad)
// 从非零向量a转到非零向量b的有向角，范围[-PI,PI]
// atan2l(cross(a,b),dot(a,b))，逆时针为正
```

#### 三角形常用公式

设三角形三边为 $a,b,c$，对应的内角为 $A,B,C$。

**内角和：**

$$
A+B+C=\pi
$$

**余弦定理：** 已知两边和夹角可求第三边，已知三边可求角。

$$
c^2=a^2+b^2-2ab\cos C
$$

**正弦定理：** $R$ 为外接圆半径。

$$
\frac{a}{\sin A}=\frac{b}{\sin B}=\frac{c}{\sin C}=2R
$$

**两边和夹角求面积：**

$$
S=\frac12 ab\sin C
$$

**海伦公式：** 已知三边，令半周长 $s=(a+b+c)/2$。

$$
S=\sqrt{s(s-a)(s-b)(s-c)}
$$

三边需满足三角形不等式。开根号前可用 `max(0.0L,v)` 消除微小负误差；若有三个顶点坐标，直接用叉积求面积即可。

### 斜率与直线方程

#### 斜率

经过两个不同点 $A(x_1,y_1)$、$B(x_2,y_2)$，且 $x_1\ne x_2$ 时，直线斜率为：

$$
k=\frac{y_2-y_1}{x_2-x_1}
$$

水平线的斜率为 $0$，竖直线没有斜率。若直线的倾斜角为 $\alpha\in[0,\pi)$，且 $\alpha\ne\pi/2$，则 $k=\tan\alpha$。

两条都有斜率的直线，斜率相同表示平行或重合；斜率乘积为 $-1$ 表示垂直。水平线与竖直线也垂直，需单独处理。

#### 直线方程

**点斜式：** 已知一点 $(x_0,y_0)$ 与斜率 $k$。

$$
y-y_0=k(x-x_0)
$$

**斜截式：** $b$ 是纵截距。

$$
y=kx+b
$$

**一般式：** $A,B$ 不同时为 $0$，向量 $(A,B)$ 是直线的法向量，$(B,-A)$ 是方向向量。

$$
Ax+By+C=0
$$

经过两点 $(x_1,y_1),(x_2,y_2)$ 时可取：

$$
A=y_1-y_2,\qquad B=x_2-x_1,\qquad C=x_1y_2-x_2y_1
$$

点 $(x_0,y_0)$ 到该直线的距离为：

$$
d=\frac{|Ax_0+By_0+C|}{\sqrt{A^2+B^2}}
$$

一般式和方向向量写法都能表示竖直线。判断平行、垂直和共线时，使用叉积、点积或整数方向约分，可以省去斜率中的除法。

##### 例题

###### ABC 467D Concentric Circles {#example-abc-467d}

[题目链接](https://atcoder.jp/contests/abc467/tasks/abc467_d)

两对不同的点，判断能否找到同一个圆心，分别画圆经过这两对点，允许两圆重合。圆心到每对点的距离相等，所以问题是两条中垂线有没有公共点。

设一对点为 $P,Q$，中垂线可以写成

$$
2(Q_x-P_x)x+2(Q_y-P_y)y=Q_x^2-P_x^2+Q_y^2-P_y^2.
$$

记录系数 $(a,b,c)$，方程为 $2ax+2by=c$。同除 gcd 并统一第一个非零方向系数为正，得到直线的唯一整数表示。方向叉积非零时相交；为零时只有规范化系数完全相同才重合。

**只判断存不存在交点，不必真的求坐标。** 坐标在 $[-10^9,10^9]$ 时，这里的平方差和方向乘积能放进 64 位；更大范围改用 128 位中间量。单组时间复杂度 $O(\log C)$。


```c++
void get(int x1,int y1,int x2,int y2,int &a,int &b,int &c){
    a=x2-x1;
    b=y2-y1;
    c=x2*x2-x1*x1+y2*y2-y1*y1;

    int g=gcd(a,gcd(b,c));
    a/=g,b/=g,c/=g;
    if(a<0 || (a==0 && b<0)){
        a=-a;
        b=-b;
        c=-c;
    }
}
void solve(){
    int px,py,qx,qy,rx,ry,sx,sy;
    cin>>px>>py>>qx>>qy>>rx>>ry>>sx>>sy;
    int a1,b1,c1;
    int a2,b2,c2;

    get(px,py,qx,qy,a1,b1,c1);
    get(rx,ry,sx,sy,a2,b2,c2);

    int k1=a1*b2;
    int k2=a2*b1;

    // 平行但不重合就no
    if(k1==k2){
        if(a1==a2 && b1==b2 && c1==c2){
            cout<<"Yes"<<endl;
        }
        else cout<<"No"<<endl;
    }
    else cout<<"Yes"<<endl;
}
```

### 直线交点、投影与距离

直线用一个点和一个非零方向向量表示：$P+t\,v$，其中 $t$ 可以取任意实数。相比斜率形式，这种写法能直接处理竖直线。

两条直线分别为 $P+t\,v$、$Q+s\,w$。当 $v\times w\ne0$ 时，联立后对 $w$ 取叉积，得到：

$$
t=\frac{(Q-P)\times w}{v\times w}
$$

```c++
// 两条直线各用两个不同的点表示
// 返回0：平行且不重合；1：唯一交点；2：重合
// 只有返回1时，交点ans才有效
int linecross(Point a,Point b,Point c,Point d,Point& ans){
    Point v=b-a,w=d-c;
    ld den=cross(v,w);
    if(sgn(den)==0){
        if(sgn(cross(c-a,v))==0) return 2;
        return 0;
    }
    ans=a+v*(cross(c-a,w)/den);
    return 1;
}

Point proj(Point p,Point a,Point b){
    // p在直线AB上的垂足，要求a!=b
    Point v=b-a;
    return a+v*(dot(p-a,v)/norm2(v));
}

ld disline(Point p,Point a,Point b){
    // 要求a!=b
    return fabsl(cross(b-a,p-a))/len(b-a);
}

Point reflect(Point p,Point a,Point b){
    // p关于直线AB的对称点，要求a!=b
    return proj(p,a,b)*2-p;
}
```

### 线段上的点、线段相交与距离

点 $P$ 在线段 $AB$ 上，需要同时满足共线和位于两端点之间，**包含端点**：

$$
(B-A)\times(P-A)=0,\qquad (P-A)\cdot(P-B)\le0
$$

两条线段相交，先处理端点落在另一条线段上的情况，再检查两条线段是否严格跨过彼此所在直线。这样能覆盖共线重叠、端点接触以及退化为点的线段。

```c++
bool onseg(Point p,Point a,Point b){
    if(same(a,b)) return same(p,a);
    return sgn(cross(b-a,p-a))==0 && sgn(dot(p-a,p-b))<=0;
}

bool segcross(Point a,Point b,Point c,Point d){
    // 闭线段相交：端点接触、共线重叠也返回true
    if(onseg(a,c,d) || onseg(b,c,d) ||
       onseg(c,a,b) || onseg(d,a,b)) return true;
    int c1=sgn(cross(b-a,c-a));
    int c2=sgn(cross(b-a,d-a));
    int c3=sgn(cross(d-c,a-c));
    int c4=sgn(cross(d-c,b-c));
    return c1*c2<0 && c3*c4<0;
}

ld disseg(Point p,Point a,Point b){
    if(same(a,b)) return dist(p,a);
    Point v=b-a;
    ld t=dot(p-a,v)/norm2(v);
    t=max(0.0L,min(1.0L,t));// 垂足超出线段时，取对应端点
    return dist(p,a+v*t);
}

ld segdist(Point a,Point b,Point c,Point d){
    if(segcross(a,b,c,d)) return 0;
    return min({disseg(a,c,d),disseg(b,c,d),
                disseg(c,a,b),disseg(d,a,b)});
}
```

上述操作均为 $O(1)$。若只允许两条线段的**内部严格交叉**，直接使用四个叉积的 `c1*c2<0 && c3*c4<0`，去掉前面的端点判断；这种定义也不包含共线重叠。

### 多边形面积与周长

顶点必须已经按边界顺时针或逆时针排列，适用于不自交的简单多边形，凹多边形也可以。不能将任意点集直接代入，也不能用按横坐标排序代替边界顺序。

设顶点依次为 $P_0,P_1,\ldots,P_{n-1}$，并令 $P_n=P_0$，鞋带公式为：

$$
S=\frac12\left|\sum_{i=0}^{n-1}P_i\times P_{i+1}\right|
$$

```c++
ld area2(const vector<Point>& p){
    // 有向面积的两倍：逆时针为正，顺时针为负
    int n=p.size();
    if(n<3) return 0;
    ld s=0;
    for(int i=1;i+1<n;i++){
        s+=cross(p[i]-p[0],p[i+1]-p[0]);
    }
    return s;// 与鞋带公式等价，平移到p[0]可减少大坐标相消
}

ld area(const vector<Point>& p){
    return fabsl(area2(p))/2;
}

ld perim(const vector<Point>& p){
    int n=p.size();
    ld ans=0;
    for(int i=0;i<n;i++) ans+=dist(p[i],p[(i+1)%n]);
    return ans;
}
```

**时间复杂度：** 均为 $O(n)$。整数坐标的面积可先用 `__int128` 累加两倍有向面积，再取绝对值；还需检查 $n$ 次累加后的范围。面积可能是半整数，不能直接整数除以 $2$。

### 点在多边形内

适用于简单多边形，允许凹多边形，顶点按边界顺序给出，顺逆时针均可。先判断边界，再统计边相对查询点的绕行次数；用半开区间处理纵坐标，避免射线经过顶点时重复计数。

```c++
// 返回0：外部；1：边界；2：内部
int inpoly(Point q,const vector<Point>& p){
    int n=p.size(),cnt=0;
    for(int i=0;i<n;i++){
        Point a=p[i],b=p[(i+1)%n];
        if(onseg(q,a,b)) return 1;
        int k=sgn(cross(b-a,q-a));
        int d1=sgn(a.y-q.y),d2=sgn(b.y-q.y);
        if(d1<=0 && d2>0 && k>0) cnt++;// 向上跨过查询点高度
        if(d2<=0 && d1>0 && k<0) cnt--;// 向下跨过查询点高度
    }
    if(cnt==0) return 0;
    return 2;
}
```

**时间复杂度：** 单次查询 $O(n)$。

### 圆的基础运算

圆心为 $O$、半径为 $r$ 的圆，面积为 $\pi r^2$，周长为 $2\pi r$。圆心到点的距离与半径比较，可判断点在圆内、圆上还是圆外。

```c++
struct Circle{
    Point o;
    ld r;
};

int pos(Point p,Circle c){
    // -1圆内，0圆上，1圆外；要求r>=0
    return sgn(dist(p,c.o)-c.r);
}

int pos(Point a,Point b,Circle c){
    // -1相交，0相切，1相离；要求a!=b、r>0
    return sgn(disline(c.o,a,b)-c.r);
}

// 要求两个圆的半径均大于0
// -1重合，0内含且不相切，1内切，2相交，3外切，4外离
int pos(Circle a,Circle b){
    ld d=dist(a.o,b.o);
    if(same(a.o,b.o) && sgn(a.r-b.r)==0) return -1;
    int outer=sgn(d-a.r-b.r);
    int inner=sgn(d-fabsl(a.r-b.r));
    if(outer>0) return 4;
    if(outer==0) return 3;
    if(inner<0) return 0;
    if(inner==0) return 1;
    return 2;
}

vector<Point> linecircle(Point a,Point b,Circle c){
    // 直线与圆的交点，要求a!=b、r>0
    Point h=proj(c.o,a,b);// 圆心在直线上的垂足
    ld d=dist(c.o,h);
    int k=sgn(d-c.r);
    if(k>0) return {};
    if(k==0) return {h};
    Point v=(b-a)/len(b-a);
    ld t=sqrtl(max(0.0L,(c.r-d)*(c.r+d)));
    return {h+v*t,h-v*t};
}
```

直线与圆相交时，垂足是两个交点的中点，由直角三角形得到交点到垂足的距离 $\sqrt{r^2-d^2}$。如果求**线段**与圆的交点，将结果用 `onseg()` 过滤；退化为点的线段单独判断该点是否在圆上。上述操作均为 $O(1)$。

### 轴对齐矩形相交面积

矩形的边平行于坐标轴。两个矩形分别用左下角和右上角表示，允许退化；交集的宽、高分别由两个坐标区间的交集得到。

```c++
ld rectarea(Point a1,Point a2,Point b1,Point b2){
    // 要求a1.x<=a2.x、a1.y<=a2.y，b同理
    ld w=max(0.0L,min(a2.x,b2.x)-max(a1.x,b1.x));
    ld h=max(0.0L,min(a2.y,b2.y)-max(a1.y,b1.y));
    return w*h;
}
```

**时间复杂度：** $O(1)$。边或角接触时面积为 $0$；若题目把接触也视为相交，需要另外检查横、纵两个闭区间是否均有交集。整数坐标可直接用整数计算，并检查面积乘法是否溢出。

### 凸包（Andrew）

凸包可以理解为用橡皮筋围住所有点后形成的边界。先按 $x$、再按 $y$ 排序，分别从左到右、从右到左维护下凸壳与上凸壳。每加入一个点，若末尾两点与新点没有形成左转，就弹出末尾点，直到恢复凸性。

返回的顶点按**逆时针**排列，起点为字典序最小的点，末尾不重复起点，**不保留同一直边上的中间点**。重复输入点会精确去重；全部共线时只返回两个端点，全相同时只返回一个点，空集返回空集。

```c++
vector<Point> hull(vector<Point> p){
    sort(p.begin(),p.end());
    p.erase(unique(p.begin(),p.end()),p.end());
    int n=p.size();
    if(n<=1) return p;
    vector<Point> lower,upper;
    for(int i=0;i<n;i++){
        while(lower.size()>=2){
            int m=lower.size();
            if(sgn(cross(lower[m-1]-lower[m-2],p[i]-lower[m-1]))>0) break;
            lower.pop_back();
        }
        lower.push_back(p[i]);
    }
    for(int i=n-1;i>=0;i--){
        while(upper.size()>=2){
            int m=upper.size();
            if(sgn(cross(upper[m-1]-upper[m-2],p[i]-upper[m-1]))>0) break;
            upper.pop_back();
        }
        upper.push_back(p[i]);
    }
    lower.pop_back();
    upper.pop_back();
    lower.insert(lower.end(),upper.begin(),upper.end());
    return lower;
}

// auto h=hull(p);
// ld area=area(h);
// ld perimeter=perim(h);
// 凸包退化成线段时，上述周长按来回计算，等于两端点距离的2倍
```

**时间复杂度：** 排序 $O(n\log n)$，扫描 $O(n)$；**空间复杂度：** $O(n)$。求出凸包后可以直接计算面积、周长，或判断点是否在凸包内。

整数坐标需要精确凸包时，将存储类型换为 `IPoint`，补上同样的字典序比较、精确相等比较，并将转向条件换成 `iturn(倒数第二点,最后一点,新点)>0`，不要先转浮点再判断。浮点输入接近共线时，是否弹点取决于误差阈值。

## 基础算法

### 排序与双指针

如果一组选数是否合法只取决于最大值和最小值，先考虑排序。固定右端点后，若左端点只会向右移动，就可以用双指针维护合法区间。

#### 例题

##### CF 580B Kefa and Company {#例题cf-580b-kefa-and-company}

[题目链接](https://codeforces.com/contest/580/problem/B)

每个人有金钱 $m_i$ 和友谊值 $s_i\ge0$，选出若干人，要求任意两人的金钱差**严格小于** $d$，求友谊值总和的最大值。$n\le10^5$。

按金钱从小到大排序。选定最穷和最富的人后，中间所有人的金钱都合法，而且友谊值非负，加入他们不会让答案变小，所以只需要找连续区间。

枚举右端点 `r`，只要 `a[r].m-a[l].m>=d` 就右移 `l`，维护区间友谊值总和 `sum`，随时更新答案。固定 `r` 时留下的是最长合法区间；由非负性，它的和也是这一右端点下的最大值。

原来二分答案的 `check` 已经在计算最大区间和，直接保留这个最大值即可。也要注意，若权值允许为负，“把合法区间全选上”就不一定最优。

```c++
struct p{
    int m,s;
};

void solve(){
    int n,d;
    cin>>n>>d;
    vector<p> a(n+1);
    for(int i=1;i<=n;i++) cin>>a[i].m>>a[i].s;
    sort(a.begin()+1,a.end(),[](p a,p b){
        return a.m<b.m;
    });

    int l=1,sum=0,ans=0;
    for(int r=1;r<=n;r++){
        sum += a[r].s;
        while(a[r].m-a[l].m>=d){
            sum -= a[l].s;
            l++;
        }
        ans=max(ans,sum);
    }
    cout<<ans<<endl;
}
```

**时间复杂度：** 排序 $O(n\log n)$，双指针扫描 $O(n)$。左端点需要一直移到合法为止，因此用 `while`。

### 滑动窗口与有序集合

若区间合法时删除左端点仍然合法，就可以尝试双指针。新元素与集合中所有元素都有关时，先看是否只检查前驱、后继就够了。

#### 例题

##### ABC 444E Sparse Range {#example-abc-444e}

[题目链接](https://atcoder.jp/contests/abc444/tasks/abc444_e)

统计有多少个子数组，满足任意两个元素的差的绝对值至少为 $D$。$n\le4\times10^5$，$D\ge1$。

维护已经合法的窗口 $[l,r)$。插入 $a_r$ 时，只有数值上最近的前驱、后继可能最先违反限制；两边距离都够，其他元素自然也够。固定 $l$ 后可以贡献 $r-l$ 个区间，再删除 $a_l$。

$D\ge1$ 保证合法窗口里没有重复值，可以使用 `set`。单元素区间没有需要检查的数对，自然合法。时间复杂度 $O(n\log n)$。

```c++
void solve(){
    int n,d;
    cin>>n>>d;
    vector<int> a(n);
    for(int &x:a) cin>>x;
    set<int> s;
    int r=0,ans=0;
    for(int l=0;l<n;l++){
        while(r<n){
            auto it=s.lower_bound(a[r]);
            if(it!=s.end() && *it-a[r]<d) break;
            if(it!=s.begin() && a[r]-*prev(it)<d) break;
            s.insert(a[r++]);
        }
        ans+=r-l;
        s.erase(a[l]);
    }
    cout<<ans<<endl;
}
```

### 二分答案

先明确 `check(mid)` 判断什么，以及增大 `mid` 后是更容易还是更难满足。下面给出“时间越长越容易”和“阈值越大统计值越小”两种例子。

#### 例题

##### 2024 山东省赛 A Printer {#example-2024shandong-a}

[题目链接](https://codeforces.com/gym/105385/problem/A)

第 $i$ 台打印机每 $t_i$ 秒打出一份，连续打 $l_i$ 份后冷却 $w_i$ 秒。求所有机器同时工作，至少打印 $k$ 份需要的最少时间。

一个周期为 $c_i=t_i l_i+w_i$，时间 $T$ 内的产量为

$$
\left\lfloor\frac{T}{c_i}\right\rfloor l_i+
\min\left(l_i,\left\lfloor\frac{T\bmod c_i}{t_i}\right\rfloor\right).
$$

余下时间可能落在冷却阶段，产量不能超过 $l_i$。把产量相加判断是否至少为 $k$，二分第一个可行时间。上界用任意一台机器独自完成 $k$ 份的时间：最后一批完成后不需要再冷却，所以是 $kt_i+\lfloor(k-1)/l_i\rfloor w_i$，取所有机器的最小值。

时间复杂度 $O(n\log U)$，$U$ 为上述上界。题目 $t_i,l_i,w_i,k\le10^9$，上界和周期可以放进 64 位；累加产量时用 128 位。


```c++
struct p{
    int t,l,w;
};
int n,k;
vector<p> e;

bool check(int mid){
    __int128 cnt=0;
    for(auto x:e){
        int cyc=x.t*x.l+x.w;
        cnt += (__int128)(mid/cyc)*x.l+min(x.l,mid%cyc/x.t);
        if(cnt>=k) return true;
    }
    return false;
}

void solve(){
    cin>>n>>k;
    e.resize(n);
    int l=0,r=LLONG_MAX;
    for(auto &x:e){
        cin>>x.t>>x.l>>x.w;
        r=min(r,k*x.t+(k-1)/x.l*x.w);
    }
    while(l<r){
        int mid=l+(r-l)/2;
        if(check(mid)) r=mid;
        else l=mid+1;
    }
    cout<<l<<endl;
}
```

##### P1314 聪明的质监员 {#example-lg-p1314}

[题目链接](https://www.luogu.com.cn/problem/P1314)

给定矿石重量、价值和若干查询区间。选择重量阈值 $W$，每段的检验值为“重量至少为 $W$ 的矿石个数”乘“这些矿石的价值和”，求总检验值 $Y(W)$ 与标准值 $S$ 的最小差。

价值为正，所以提高阈值后，每段的个数和价值和都不增，$Y(W)$ 单调不增。二分第一个满足 $Y(W)\le S$ 的阈值，只需要比较它和前一个阈值；两侧更远的位置不会更接近 $S$。

检查时重建个数、价值两组前缀和，每个区间 $O(1)$ 求值。二分到 $\max w_i+1$，包含所有矿石都不选的情况。**总检验值可能超过 64 位，累加和乘法使用 `__int128`。** 答案不超过 $S$，因为全部不选得到的差就是 $S$。

时间复杂度 $O((n+m)\log(\max w_i+1))$。


```c++
int n,m,S;
vector<int> w,v,l,r;

__int128 get(int W){
    vector<int> cnt(n+1,0),sum(n+1,0);
    for(int i=1;i<=n;i++){
        cnt[i]=cnt[i-1]+(w[i]>=W);
        sum[i]=sum[i-1]+(w[i]>=W?v[i]:0);
    }
    __int128 y=0;
    for(int i=1;i<=m;i++){
        y += (__int128)(cnt[r[i]]-cnt[l[i]-1])*(sum[r[i]]-sum[l[i]-1]);
    }
    return y;
}

void solve(){
    cin>>n>>m>>S;
    w.resize(n+1);
    v.resize(n+1);
    l.resize(m+1);
    r.resize(m+1);
    int mx=0;
    for(int i=1;i<=n;i++){
        cin>>w[i]>>v[i];
        mx=max(mx,w[i]);
    }
    for(int i=1;i<=m;i++) cin>>l[i]>>r[i];
    int L=0,R=mx+1;
    while(L<R){
        int mid=L+(R-L)/2;
        if(get(mid)<=S) R=mid;
        else L=mid+1;
    }
    __int128 ans=(__int128)S-get(L);
    if(L>0) ans=min(ans,get(L-1)-S);
    cout<<(int)ans<<endl;
}
```

### 倒推位置

#### 例题

##### CF 1705C Mark and His Unfinished Essay {#example-cf-1705c}

[题目链接](https://codeforces.com/contest/1705/problem/C)

每次把当前字符串的一段复制到末尾，最后查询若干位置的字符。字符串可能很长，但复制次数不超过 $40$，只需要记录每次复制的来源和操作后的长度。

倒序检查复制操作。若 $k>len_{i-1}$，它来自本次追加段，原位置为

$$
k\gets l_i+k-len_{i-1}-1.
$$

映射后一定回到操作前的串，继续倒推，最后在初始串中查询。遇到“不断复制、展开，但只问少数位置”，可以先考虑追踪来源，不实际构造。时间复杂度 $O(n+c+qc)$。


```c++
void solve(){
    int n,c,q;
    cin>>n>>c>>q;
    string s;
    cin>>s;
    vector<int> l(c+1),r(c+1),len(c+1);
    len[0]=n;
    for(int i=1;i<=c;i++){
        cin>>l[i]>>r[i];
        len[i]=len[i-1]+r[i]-l[i]+1;
    }

    while(q--){
        int k;
        cin>>k;
        for(int i=c;i>=1;i--){
            if(k>len[i-1]){
                k=l[i]+k-len[i-1]-1;
            }
        }
        cout<<s[k-1]<<endl;
    }
}
```

### 按字典序枚举方案

#### 例题

##### ABC 473D Coefficient Stair {#example-abc-473d}

[题目链接](https://atcoder.jp/contests/abc473/tasks/abc473_d)

按字典序输出所有非负整数序列，满足 $a_1+2a_2+\cdots+na_n=k$。从左到右确定系数，每层从小到大枚举，先输出同一前缀下的所有方案，输出顺序自然就是字典序。

状态只需要记录位置 `u` 和剩余值 `rem`，当前最多选 `rem/u`。最后一项不用枚举，检查余数能否被 $n$ 整除即可。这里需要输出全部方案，不能把到达相同状态的不同前缀直接记忆化跳过。

若搜索访问 $S$ 个状态、输出 $K$ 个方案，时间复杂度为 $O(S+nK)$。


```c++
int n,k;
vector<int> a;

void dfs(int u,int rem){
    if(u==n){
        if(rem%u==0){
            a[u]=rem/u;
            for(int i=1;i<=n;i++){
                cout<<a[i]<<" ";
            }
            cout<<endl;
        }
        return;
    }

    int mx=rem/u;
    for(int i=0;i<=mx;i++){
        a[u]=i;
        dfs(u+1,rem-i*u);
    }
}

void solve(){
    cin>>n>>k;
    a.resize(n+1);
    dfs(1,k);
}
```

## 贪心

### 相邻交换确定排序

题目要求安排顺序时，先设前面已经累积了某个量，只交换相邻两项，比较交换前后目标值。若其他位置不受影响，且能推出一个统一的比较关键字，就可以按这个关键字排序。

#### 例题

##### P1842 奶牛玩杂技 {#example-lg-p1842}

[题目链接](https://www.luogu.com.cn/problem/P1842)

每头牛有体重 $w$、力量 $s$，摞成一列后，风险为上方总重减去自身力量。求所有牛的最大风险的最小值，$n\le5\times10^4$，风险允许为负数。

从上到下按 $w+s$ 升序排列。设相邻的 $i,j$ 上方已有重量 $P$，且 $w_i+s_i\le w_j+s_j$。按 $i,j$ 排时，两项风险为 $P-s_i$、$P+w_i-s_j$；反过来有一项是 $P+w_j-s_i$。

前者第一项不超过它；由排序条件，第二项也不超过它。因此把关键字小的放前面不会增大这两头牛的最大风险，其他牛不受影响。排序后扫一遍前缀重量即可，时间复杂度 $O(n\log n)$。

```c++
struct cow{
    int w,s;
};
void solve(){
    int n;
    cin>>n;
    vector<cow> a(n);
    for(auto &c:a) cin>>c.w>>c.s;
    sort(a.begin(),a.end(),[](cow a,cow b){
        return a.w+a.s<b.w+b.s;
    });
    int pre=0,ans=-1e18;
    for(auto c:a){
        ans=max(ans,pre-c.s);
        pre+=c.w;
    }
    cout<<ans<<endl;
}
```

### 分段权重转成切点贡献

每一段的权重由它前面有多少个切点决定时，可以反过来算“增加一个切点会给哪些元素多算一次”。若各切点贡献独立，分段问题就可能变成选前若干大的贡献。

#### 例题

##### 2024 山东省赛 F Divide the Sequence {#example-2024shandong-f}

[题目链接](https://codeforces.com/gym/105385/problem/F)

把数组分成 $k$ 个连续非空段，第 $i$ 段和为 $s_i$，最大化 $\sum_{i=1}^k i s_i$，对所有 $1\le k\le n$ 输出答案。多组测试，$n\le5\times10^5$，数组允许负数。

先让所有元素权重为 $1$，贡献为整个数组和。在位置 $p$ 前切一刀，后面所有元素的段号都增加 $1$，因此这一刀贡献后缀和 $suf_p$。合法位置是 $2\sim n$，任意不同切点都能组成一种划分。

所以 $k$ 段的答案是总和加上最大的 $k-1$ 个合法后缀和。必须恰好分成 $k$ 段，后缀和为负也要选够。排序后依次累加，时间复杂度 $O(n\log n)$。

```c++
void solve(){
    int n;
    cin>>n;
    vector<int> a(n+1),suf;
    int ans=0,sum=0;
    for(int i=1;i<=n;i++){
        cin>>a[i];
        ans+=a[i];
    }
    for(int i=n;i>=2;i--){
        sum+=a[i];
        suf.push_back(sum);
    }
    sort(suf.begin(),suf.end(),greater<int>());
    cout<<ans;
    for(int x:suf){
        ans+=x;
        cout<<" "<<ans;
    }
    cout<<endl;
}
```

### 反悔贪心

按顺序做选择，当前能选就先选；遇到限制被破坏时，允许撤销前面的一次选择，换成对后续更有利的方案。

看到“选的数量最多”“所有前缀都必须合法”，而当前选一个比较差的东西又不一定马上出问题，可以想一下：**先收下，真出问题了，再从已经选过的里面撤回最差的那个。**

这里要先确定三件事：

1. 什么情况说明必须反悔，例如血量为负、覆盖数超限。
2. 撤销哪个选择，能在同样的操作次数下给后面留下最多余量。
3. 这次撤销是否会破坏已经满足的限制，能不能用交换说明它不比其他撤销方式差。

堆或有序集合只是用来找这个“最差的选择”。只有能解释交换为什么成立，才可以这样贪心；每个东西价值不同、撤销代价不同时，也不能直接按同一规则删。

#### 例题

##### CF 1526C2 药水与前缀和 {#example-cf-1526c2}

[原题](https://codeforces.com/contest/1526/problem/C2)

血量从 $0$ 开始，按原顺序喝或跳过药水，要求血量始终非负，求最多能喝几瓶。

先喝下当前药水，用小根堆记录所有已选药水。血量为负时，撤销数值最小的一瓶，让血量回升最多。撤销负数不会降低此前的血量，后面的可用血量也比撤销其他药水更多。

比如前面选过 $4,-4$，再遇到 $-1$，直接跳过 $-1$ 只能喝两瓶；撤销之前的 $-4$，就能保留 $4,-1$，给后面留下更多血量。

```c++
void solve(){
    int n;
    cin>>n;
    priority_queue<int,vector<int>,greater<int>> q;
    int cur=0;
    for(int i=1;i<=n;i++){
        int x;
        cin>>x;
        q.push(x);
        cur += x;
        if(cur<0){
            cur -= q.top();
            q.pop();
        }
    }
    cout<<q.size()<<endl;
}
```

加入前血量非负，撤销的最小值不大于当前药水，所以一次撤销一定能恢复合法。时间复杂度 $O(n\log n)$。



##### CF 1249D2 删除覆盖超限的区间 {#example-cf-1249d2}

[原题](https://codeforces.com/contest/1249/problem/D2)

删尽量少的闭区间，让每个整数点至多被 $k$ 条区间覆盖。

按左端点扫描，用 `set<pair<int,int>>` 存仍覆盖当前位置的区间，二元组为 `(右端点,编号)`。先移走已经结束的区间，再加入当前区间。数量超过 $k$ 时，删除右端点最大的一条。

此时至少要删一条；这些区间都覆盖当前位置，往后只有右端点影响覆盖范围，删掉延伸最远的一条，给后面留下的覆盖压力最小。**已经结束**是 `r<当前左端点`，闭区间在端点相等时仍有重叠。


```c++
struct p{
    int l,r,id;
};

void solve(){
    int n,k;
    cin>>n>>k;
    vector<p> a(n);
    for(int i=0;i<n;i++){
        cin>>a[i].l>>a[i].r;
        a[i].id=i+1;
    }

    sort(a.begin(),a.end(),[](p a,p b){
        return a.l<b.l;
    });

    set<pii> s;// 右端点 编号
    vector<int> ans;
    for(auto x:a){
        while(!s.empty() && s.begin()->first<x.l){
            s.erase(s.begin());
        }

        s.insert({x.r,x.id});

        // 删除右端点最大的
        if(s.size()>k){
            auto it=s.end();
            it--;
            ans.push_back(it->second);
            s.erase(it);
        }
    }
    cout<<ans.size()<<endl;
    for(int id:ans){
        cout<<id<<" ";
    }
    cout<<endl;
}
```

时间复杂度 $O(n\log n)$。

##### CF 1779C 翻转符号调整前缀和 {#example-cf-1779c}

[原题](https://codeforces.com/contest/1779/problem/C)

翻转尽量少的数的符号，让第 $m$ 个非空前缀和最小，允许并列。先把 $pre_m\le pre_k$ 移项：

- $k<m$：要求 $a_{k+1}+\cdots+a_m\le0$，从 $m$ 往左扫到 $2$，和为正时，翻转大根堆中最大的正数。
- $k>m$：要求 $a_{m+1}+\cdots+a_k\ge0$，从 $m+1$ 往右扫，和为负时，翻转小根堆中最小的负数。

翻转 $x$ 后，区间和减少 $2x$。每次取改善最多的数，已满足的区间限制也不会变坏。左右涉及的数互不相交，分别计算；因为不比较空前缀，左边不用处理 $a_1$。


```c++
void solve(){
    int n,m;
    cin>>n>>m;
    vector<int> a(n+1);
    for(int i=1;i<=n;i++) cin>>a[i];

    int cur=0;
    int ans=0;
    priority_queue<int> q;

    for(int i=m;i>=2;i--){
        cur += a[i];
        q.push(a[i]);
        while(cur>0){
            int t=q.top();
            q.pop();
            cur -= 2*t;
            ans++;
        }
    }

    cur=0;
    priority_queue<int,vector<int>,greater<int>> p;
    for(int i=m+1;i<=n;i++){
        cur += a[i];
        p.push(a[i]);
        while(cur<0){
            int t=p.top();
            p.pop();
            cur -= 2*t;
            ans++;
        }
    }
    cout<<ans<<endl;
}
```

时间复杂度 $O(n\log n)$。

### 扫描线统计区间染色

#### 例题

##### 2024 山东省赛 C 区间染色 {#example-2024shandong-c}

[题目链接](https://codeforces.com/gym/105385/problem/C)

给每条闭区间选一种颜色，同色区间不能有公共点，求使用 $k$ 种有区别颜色的方案数。

按左端点扫描，移除已经结束的区间。当前仍活动的所有区间都覆盖当前左端点，两两冲突，必然占据不同颜色；若有 $c$ 条，当前区间就有 $k-c$ 种选法。无论前面具体怎样染色，可选数量都一样，直接用乘法原理相乘。

端点相等仍冲突，所以移除条件是 `r<l`。若 $c\ge k$，答案为零。时间复杂度 $O(n\log n)$。


```c++
const int MOD=998244353;
void solve(){
    int n,k;
    cin>>n>>k;
    vector<pii> a(n);
    for(auto &[l,r]:a) cin>>l>>r;
    sort(a.begin(),a.end());
    multiset<int> re;
    int ans=1;
    for(auto [l,r]:a){
        while(!re.empty() && *re.begin()<l) re.erase(re.begin());
        int cnt=k-(int)re.size();
        if(cnt<=0){
            cout<<0<<endl;
            return;
        }
        ans=ans*cnt%MOD;
        re.insert(r);
    }
    cout<<ans<<endl;
}
```

### 删除单调段的中间元素

#### 例题

##### CF 1832C Contrast Value {#example-cf-1832c}

[题目链接](https://codeforces.com/contest/1832/problem/C)

删除若干元素，保持相邻差绝对值之和不变，求剩余非空子序列最短长度。

对于连续三项，$|x-y|+|y-z|\ge|x-z|$，等号恰好在 $y$ 位于 $x,z$ 之间时成立。因此单调段的中间项可以删除，严格的峰谷不能跨过。先合并相邻相同值，再保留首尾和所有转折点。

先去重能让转折方向明确，也单独处理了全相等时只留一个数的情况。时间复杂度 $O(n)$。


```c++
void solve(){
    int n;
    cin>>n;
    vector<int> a;
    for(int i=0;i<n;i++){
        int x;
        cin>>x;
        if(a.empty() || a.back()!=x) a.push_back(x);
    }

    int m=a.size();
    if(m==1){
        cout<<1<<endl;
        return ;
    }

    int ans=2;
    // 保留转折点
    for(int i=1;i<m-1;i++){
        if(a[i]>a[i-1] && a[i]>a[i+1]) ans++;
        if(a[i]<a[i-1] && a[i]<a[i+1]) ans++;
    }

    cout<<ans<<endl;
}
```

### 增长序列上的贪心

碰到相邻元素至少扩大若干倍，先估计前面所有数的和。若较小的数凑不出足以抵消当前数的贡献，大数的选择就可能被目标值直接确定。

#### 例题

##### 成都女赛 E 可带负权的背包问题 {#example-qoj-23635}

[原题](https://qoj.ac/problem/23635)

已知 $a_i\ge3a_{i-1}$，每个数的系数只能取 $-1,0,1$，判断能否凑出 $v$。

看起来像背包，但 $a_i$ 很大，不能按目标值开状态；增长条件反而给出了

$$
\sum_{j<i}a_j\le\frac{a_i}{2}\left(1-\frac1{3^{i-1}}\right)<\frac{a_i}{2}.
$$

从大到小处理，设扣掉大数后还要凑出 $v$。若存在解，当前系数必须是：

$$
c_i=
\begin{cases}
1,&2v>a_i,\\
-1,&2v<-a_i,\\
0,&-a_i\le2v\le a_i.
\end{cases}
$$

选完后令 $v\gets v-c_i a_i$，最后检查是否归零。等号处实际上无解，因为小数的总贡献严格不到 $a_i/2$，最后的余数检查会排除它。

更一般地，令 $S=\sum_{j<i}a_j$，三个系数能产生的值分别落在 $[-a_i-S,-a_i+S]$、$[-S,S]$、$[a_i-S,a_i+S]$。当 $2S<a_i$ 时，三个区间互不相交，当前系数至多有一种可能。**先看剩余元素能影响多大范围，再决定当前这一项**，这个判断比直接记“三倍就贪心”更好用。

下面保留询问的构造过程，输出系数按输入顺序排列。时间复杂度 $O(n\log n+nq)$。

```c++
void solve(){
    int n,q;
    cin>>n;
    vector<int> a(n);
    for(int i=0;i<n;i++) cin>>a[i];
    sort(a.begin(),a.end());

    cin>>q;
    while(q--){
        int v;
        cin>>v;
        vector<int> ans(n,0);
        for(int i=n-1;i>=0;i--){
            if(a[i]<2*v){
                ans[i]=1;
                v -= a[i];
            }
            if(-a[i]>2*v){
                ans[i]=-1;
                v += a[i];
            }
        }
        if(v) cout<<"NO"<<endl;
        else{
            cout<<"YES"<<endl;
            for(int i=0;i<n;i++){
                cout<<ans[i]<<" ";
            }
            cout<<endl;
        }
    }
}
```

## 动态规划

### 按结尾分类计数

先区分子串和子序列。子串必须接在前一个位置后面，状态可以只留“以上一个位置结尾”的数量；子序列允许跳过位置，要保留之前所有结尾的方案。再找决定能否继续接上的最少信息。

#### 例题

##### ABC 418D XNOR Operation {#example-abc-418d}

[题目链接](https://atcoder.jp/contests/abc418/tasks/abc418_d)

二进制字符串可以把相邻相同字符替换为 `1`，不同字符替换为 `0`。求多少个非空子串能缩成单个 `1`，$n\le2\times10^5$。

操作只会让零的个数减少 $0$ 或 $2$，奇偶性不变。最终只剩一位，零的个数为偶数就只能剩 `1`，条件充分且必要。

`dp[0/1]` 统计以上一位置结尾、零的个数为偶数或奇数的子串数。读到 `0` 时奇偶互换，另加单字符 `0`；读到 `1` 时奇偶不变，另加单字符 `1`。每轮把偶数状态累加进答案。时间复杂度 $O(n)$。

```c++
void solve(){
    int n;
    string s;
    cin>>n>>s;
    int even=0,odd=0,ans=0;
    for(char ch:s){
        if(ch=='0'){
            int old=even;
            even=odd;
            odd=old+1;
        }
        else even++;
        ans+=even;
    }
    cout<<ans<<endl;
}
```

##### ABC 456D Not Adjacent 2 {#example-abc-456d}

[题目链接](https://atcoder.jp/contests/abc456/tasks/abc456_d)

给定只含 `a/b/c` 的字符串，求相邻字符不同的非空子序列数量，按选取位置区分方案，答案模 $998244353$，长度不超过 $3\times10^5$。

`dp[c]` 表示此前以字符 $c$ 结尾的合法子序列数，`sum` 为总数，包含一个空子序列。当前字符为 $c$，新增方案就是 `sum-dp[c]`，同时加到 `dp[c]` 和 `sum` 中。旧方案仍可通过不选当前字符保留，不能覆盖掉。最后减去空序列。时间复杂度 $O(n)$。

```c++
void solve(){
    const int MOD=998244353;
    string s;
    cin>>s;
    int dp[3]={},sum=1;
    for(char ch:s){
        int c=ch-'a';
        int add=(sum-dp[c]+MOD)%MOD;
        dp[c]=(dp[c]+add)%MOD;
        sum=(sum+add)%MOD;
    }
    cout<<(sum-1+MOD)%MOD<<endl;
}
```

### 按修改值分组的最大子段和

一次区间修改后最大化“满足条件的位置数”，可以先固定修改参数，把每个位置看成收益、损失或无影响，再找最大子段和。若每个参数只在少量位置产生正收益，可以按这些位置分组，跳过中间的零贡献。

#### 例题

##### P16238 理想温度 {#example-lg-p16238}

[题目链接](https://www.luogu.com.cn/problem/P16238)

给定当前温度 $a_i$ 和理想温度 $b_i$，给某个非空区间统一加任意整数 $k$，求最多有多少个位置满足 $a_i=b_i$，$n\le2\times10^5$。

令 $diff_i=b_i-a_i$，原本为零的位置有 `cnt0` 个。固定非零 $k$ 后，区间中 `diff=k` 的位置收益为 $+1$，`diff=0` 的位置损失为 $-1$，其余位置贡献为零。

把相同非零差值的位置放在一组。最优区间的两端可以缩到本组位置，相邻两个位置之间只需扣掉零差值的数量。令 `cur` 为以当前组内位置结尾的最大收益，转移为

$$cur=\max(1,cur+1-\text{两位置之间零差值的个数}).$$

用前缀和查询损失。保留 $k=0$ 的原答案，时间复杂度 $O(n\log n)$，不需要为每种 $k$ 都扫描整个数组。

```c++
void solve(){
    int n;
    cin>>n;
    vector<int> a(n+1),pre(n+1);
    for(int i=1;i<=n;i++) cin>>a[i];
    map<int,vector<int>> pos;
    for(int i=1;i<=n;i++){
        int b;
        cin>>b;
        int diff=b-a[i];
        pre[i]=pre[i-1]+(diff==0);
        if(diff) pos[diff].push_back(i);
    }
    int best=0;
    for(auto &[val,vec]:pos){
        int cur=0;
        for(int i=0;i<vec.size();i++){
            if(!i) cur=1;
            else cur=max(1ll,cur+1-pre[vec[i]-1]+pre[vec[i-1]]);
            best=max(best,cur);
        }
    }
    cout<<pre[n]+best<<endl;
}
```

### 树形 DP：保留边与切断边

合并子树时，如果父子连通块的要求可能冲突，就把“保留边”和“切断边”分别算。状态只描述当前根所在的连通块，已经切出去的部分只留下最优代价。

#### 例题

##### CF 1926G Vlad and Trouble at MIT {#example-cf-1926g}

[题目链接](https://codeforces.com/contest/1926/problem/G)

树上的点标记为 `P/S/C`，求最少切掉多少条边，使每个连通块不能同时包含 `P` 和 `S`。多组测试，总点数不超过 $10^5$，输入保证父亲编号小于儿子编号。

`f[u][0]` 表示 $u$ 所在连通块不含 `S` 的最小代价，`f[u][1]` 表示不含 `P`。`C` 两种都可选；`S` 不能处于状态 $0$，`P` 不能处于状态 $1$。

处理儿子 $v$ 时，保留边就接相同状态；切断后可以选儿子的较小状态再加 $1$。例如

$$f[u][0]\mathrel{+}=\min(f[v][0],1+\min(f[v][0],f[v][1])).$$

另一状态同理。按编号倒序就能先算完子树，也避开链形树的递归深度问题。时间复杂度 $O(n)$。

```c++
void solve(){
    int n;
    cin>>n;
    vector<int> fa(n+1);
    for(int i=2;i<=n;i++) cin>>fa[i];
    string s;
    cin>>s;
    s=" "+s;
    const int inf=1e18;
    vector<array<int,2>> f(n+1);
    for(int i=1;i<=n;i++){
        f[i][0]=(s[i]=='S'?inf:0);
        f[i][1]=(s[i]=='P'?inf:0);
    }
    for(int u=n;u>=2;u--){
        int p=fa[u],cut=min(f[u][0],f[u][1])+1;
        for(int t=0;t<2;t++) f[p][t]=min(inf,f[p][t]+min(f[u][t],cut));
    }
    cout<<min(f[1][0],f[1][1])<<endl;
}
```

### 数位 DP

求区间内满足数字限制的整数个数，先转成 $F(b)-F(a-1)$。从高位向低位填，记录当前位置、影响下一位的历史信息、是否仍贴着上界，以及是否已经开始填数。

前导零通常不参与数字限制。只有不受上界限制的状态才能直接复用；若记忆化表不记录上界信息，换上界时就清空。全程没有开始填数对应整数零，是否计入要看题意。

#### 例题

##### P2657 windy 数 {#example-lg-p2657}

[题目链接](https://www.luogu.com.cn/problem/P2657)

求 $[a,b]$ 中相邻两位数字之差至少为 $2$ 的正整数个数，$1\le a\le b\le2\times10^9$。

用 `last=10` 表示还没有开始填数，省去单独的 `started`。填前导零时仍保持该状态；开始后，零也是普通数字，必须检查与上一位的差。`same` 表示此前是否与上界前缀相同，只有它为假时才缓存。设十进制位数为 $L$，时间复杂度 $O(L\cdot10^2)$。

```c++
int dp[20][11];
string digit;
int dfs(int pos,int last,bool same){
    if(pos==digit.size()) return last!=10;
    if(!same && dp[pos][last]!=-1) return dp[pos][last];
    int up=(same?digit[pos]-'0':9),res=0;
    for(int d=0;d<=up;d++){
        bool limit=same && d==up;
        if(last==10 && d==0) res+=dfs(pos+1,10,limit);
        else if(last==10 || abs(d-last)>=2) res+=dfs(pos+1,d,limit);
    }
    if(!same) dp[pos][last]=res;
    return res;
}
int count_windy(int x){
    if(x<=0) return 0;
    digit=to_string(x);
    memset(dp,-1,sizeof dp);
    return dfs(0,10,true);
}
void solve(){
    int a,b;
    cin>>a>>b;
    cout<<count_windy(b)-count_windy(a-1)<<endl;
}
```

### 记忆化搜索与状态设计

先说明状态表示的子问题，再列出可以做的选择。边界要在访问数组之前判断；“尚未计算”和“不可能到达”也要区分。记忆化省去的是重复求解同一子问题，状态里仍须保存所有会影响后续选择的信息。

#### 例题

##### CF 698A Vacations {#example-cf-698a}

[题目链接](https://codeforces.com/contest/698/problem/A)

每天可以休息、比赛或健身，比赛和健身不能连续两天重复，求最少休息天数。前面的安排只通过昨天的活动影响今天，所以状态是 `(i,last)`，表示从第 $i$ 天往后、昨天为 `last` 时的最少休息天数。

休息转移到 `(i+1,0)` 并加一；今天有比赛且昨天未比赛，转移到 `(i+1,1)`；健身同理。三者取最小，初始 `dfs(1,0)`，`i>n` 返回零。可以连续休息。时间复杂度 $O(n)$。


```c++
const int N=110;
int dp[N][3];
int a[N];
int n;

// 第i天到第n天，上一天状态为last时，最少休息多少天
int dfs(int i,int last){
    if(i>n) return 0;
    if(dp[i][last]!=-1) return dp[i][last];

    int res=dfs(i+1,0)+1;
    if((a[i]==1 || a[i]==3) && last!=1){
        res=min(res,dfs(i+1,1));
    }
    if((a[i]==2 || a[i]==3) && last!=2){
        res=min(res,dfs(i+1,2));
    }
    return dp[i][last]=res;
}

void solve(){
    cin>>n;
    memset(dp,-1,sizeof dp);
    for(int i=1;i<=n;i++) cin>>a[i];
    cout<<dfs(1,0)<<endl;
}
```

### 相同数量只保留最优资源

#### 例题

##### CF 1526C1 Potions (Easy Version) {#example-cf-1526c1}

[题目链接](https://codeforces.com/contest/1526/problem/C1)

按顺序选药水，血量始终非负，求最多喝几瓶。血量数值大，不能把它直接当作数组下标。换成 `dp[j]` 表示恰好喝 $j$ 瓶后，最多能剩多少血量。

瓶数相同时，血量越多，后面能做的选择越多，因此其他血量都可以丢掉。每瓶只用一次，倒序枚举 $j$，只有原状态可达且喝完血量非负才能转移。

时间复杂度 $O(n^2)$，适合 $n\le2000$。规模变大时用[反悔贪心](#example-cf-1526c2)，这个 DP 也能帮助理解为什么要给后面留下更多血量。


```c++
void solve(){
    int n;
    cin>>n;
    vector<int> dp(n+1,-1);
    dp[0]=0;
    for(int i=1;i<=n;i++){
        int x;
        cin>>x;
        for(int j=i;j>=1;j--){
            if(dp[j-1]>=0 && dp[j-1]+x>=0){
                dp[j]=max(dp[j],dp[j-1]+x);
            }
        }
    }
    for(int j=n;j>=0;j--){
        if(dp[j]>=0){
            cout<<j<<endl;
            return;
        }
    }
}
```

### DAG 上的依赖 DP

无环依赖中，先求完前置状态，再求依赖它的状态。可以记忆化，也可以把边从前置状态连向后继，按拓扑序递推。依赖链可能很长时，拓扑序能避免递归过深。

#### 例题

##### CF 1851E Nastya and Potions {#example-cf-1851e}

[题目链接](https://codeforces.com/contest/1851/problem/E)

药水可以直接购买，或消耗配方中的材料合成，还有一些药水无限免费。求每种药水的最低成本。

$$
dp_u=\min\left(c_u,\sum_{v\text{ 是材料}}dp_v\right).
$$

免费药水的购买成本直接置零。没有配方时只能购买，不能把空材料集合误当成免费合成。下面从材料向成品连边，等所有材料处理完才计算成品，时间复杂度 $O(n+M)$，$M$ 为材料总数。


```c++
void solve(){
    int n,k;
    cin>>n>>k;
    vector<int> c(n+1),d(n+1,0),sum(n+1,0),dp(n+1),have(n+1,0);
    for(int i=1;i<=n;i++) cin>>c[i];
    for(int i=0;i<k;i++){
        int x;
        cin>>x;
        c[x]=0;
    }
    vector<vector<int>> g(n+1);
    for(int u=1;u<=n;u++){
        int m;
        cin>>m;
        d[u]=m;
        have[u]=(m>0);
        while(m--){
            int v;
            cin>>v;
            g[v].push_back(u);
        }
    }
    queue<int> q;
    for(int u=1;u<=n;u++) if(d[u]==0) q.push(u);
    while(!q.empty()){
        int u=q.front();
        q.pop();
        dp[u]=c[u];
        if(have[u]) dp[u]=min(dp[u],sum[u]);
        for(int v:g[u]){
            sum[v] += dp[u];
            if(--d[v]==0) q.push(v);
        }
    }
    for(int u=1;u<=n;u++) cout<<dp[u]<<" ";
    cout<<endl;
}
```

### 多人同步走与状态压缩

#### 例题

##### P1004 方格取数 {#example-lg-p1004}

[题目链接](https://www.luogu.com.cn/problem/P1004)

从左上角走到右下角两次，只能向右或向下，同一格的分数只能取一次。两条路线可以看成两个人同步走：如果经过同一个格子，两人到达它时的步数相同，所以在同步状态中去重就够了。

原来的四个坐标满足 $x_1+y_1=x_2+y_2$。令共同坐标和为 $k$，只记录 `dp[k][x1][x2]`，两列由 $y_1=k-x_1,y_2=k-x_2$ 确定。枚举两人各自从左边或上边过来的四种组合，重合时只加一次分数。

时间复杂度从四维状态的上界 $O(n^4)$ 降到 $O(n^3)$。不可达状态设为负无穷，起点为 `dp[2][1][1]=g[1][1]`。


```c++
void solve(){
    int n;
    cin>>n;
    vector<vector<int>> g(n+1,vector<int>(n+1,0));
    int x,y,v;
    while(cin>>x && x!=0){
        cin>>y>>v;
        g[x][y]=v;
    }
    const int neg=-1e18;
    vector dp(2*n+1,vector(n+1,vector<int>(n+1,neg)));
    dp[2][1][1]=g[1][1];
    for(int k=3;k<=2*n;k++){
        for(int x1=1;x1<=n;x1++){
            int y1=k-x1;
            if(y1<1 || y1>n) continue;
            for(int x2=1;x2<=n;x2++){
                int y2=k-x2;
                if(y2<1 || y2>n) continue;
                int best=max({dp[k-1][x1][x2],dp[k-1][x1-1][x2],
                              dp[k-1][x1][x2-1],dp[k-1][x1-1][x2-1]});
                if(best==neg) continue;
                int cur=g[x1][y1];
                if(x1!=x2) cur += g[x2][y2];
                dp[k][x1][x2]=best+cur;
            }
        }
    }
    cout<<dp[2*n][n][n]<<endl;
}
```

### 状压 DP：已选集合与最后一项

#### 例题

##### P1278 单词游戏 {#example-lg-p1278}

[题目链接](https://www.luogu.com.cn/problem/P1278)

每个单词最多用一次，后一个首字母等于前一个尾字母，求单词链最大长度。只记末尾单词不够，还必须知道哪些单词已经用过。

`memo(mask,last)` 表示已使用集合为 `mask`、末尾是 `last` 时，还能接出的最大额外长度。枚举没选且能接上的单词，加上长度后转移。每个单词都试作起点，时间复杂度 $O(n^2 2^n)$，适用于单词数很小的情况。


```c++
const int N=17;
int dp[1<<N][N];
vector<char> sl;
vector<char> sr;
vector<int> len;
int n;

// 已使用mask中的单词，最后一个是last，后续还能得到的最大长度
int memo(int mask,int last){
    if(dp[mask][last]!=-1) return dp[mask][last];

    int res=0;
    for(int i=0;i<n;i++){
        if(!(mask&(1<<i)) && sr[last]==sl[i]){
            int nm=mask|(1<<i);
            int cur=len[i]+memo(nm,i);
            res=max(cur,res);
        }
    }
    return dp[mask][last]=res;
}

void solve(){
    cin>>n;
    sl.resize(n);
    sr.resize(n);
    len.resize(n);
    for(int i=0;i<n;i++){
        string s;
        cin>>s;
        sl[i]=s.front();
        sr[i]=s.back();
        len[i]=s.size();
    }

    memset(dp,-1,sizeof dp);
    int ans=0;
    for(int i=0;i<n;i++){
        int mask=1<<i;
        int res=len[i]+memo(mask,i);
        ans=max(ans,res);
    }
    cout<<ans<<endl;
}
```

### 单调队列优化 DP

#### 例题

##### P1725 琪露诺 {#example-lg-p1725}

[题目链接](https://www.luogu.com.cn/problem/P1725)

从位置 $0$ 向前跳，每步长度在 $[l,r]$，落点得分可以为负，必须跳到 $n$ 以外才能结束。

$$
dp_i=a_i+\max_{j\in[i-r,i-l]}dp_j.
$$

转移区间的左右端点都单调右移，用单调队列维护窗口内的最大 `dp`。每轮加入 $i-l$，移除小于 $i-r$ 的下标，不可达状态保持负无穷。

最后答案取 $[n-r+1,n]$ 中可达状态的最大值，这些位置下一步能跳出边界。不能直接对所有 `dp` 取最大，因为不能提前停下。时间复杂度 $O(n)$。


```c++
vector<int> a;
int n,l,r;

void solve(){
    cin>>n>>l>>r;
    a.resize(n+1);
    for(int i=0;i<=n;i++) cin>>a[i];

    deque<int> q;
    vector<int> dp(n+1,-1e18);// 到i号格子能获得的最大冰冻指数
    dp[0]=0;
    for(int i=l;i<=n;i++){
        int in=i-l;
        // 当前可转移的起点范围为[i-r,i-l]
        while(!q.empty() && q.front()<i-r){
            q.pop_front();
        }
        while(!q.empty() && dp[q.back()]<dp[in]){
            q.pop_back();
        }
        q.push_back(in);
        if(dp[q.front()]!=-1e18){
            dp[i]=dp[q.front()]+a[i];
        }
    }

    int ans=-1e18;
    for(int i=max(0ll,n-r+1);i<=n;i++){
        ans=max(ans,dp[i]);
    }
    cout<<ans<<endl;
}
```

### 按值域合并相同元素

如果原数组的顺序不影响选择，冲突又发生在数值之间，可以先统计每个数的出现次数，把相同元素合成一个状态。

#### 例题

##### CF 455A Boredom {#例题cf-455a-boredom}

[题目链接](https://codeforces.com/contest/455/problem/A)

每次选择一个数 $x$，获得 $x$ 分，并删除它以及当前所有值为 $x-1,x+1$ 的数，求最大得分。$n,a_i\le10^5$。

选了 $x$ 以后，其余的 $x$ 还在，且不会再与已经删除的邻值冲突，因此可以把所有 $x$ 一起选完，收益为 $x\cdot cnt_x$。问题就变成：在值域上选若干互不相邻的数，让总收益最大。

设 `dp[x]` 表示只考虑数值 $1\sim x$ 的最大收益。最后一个数只有选或不选两种情况：

$$
dp_x=\max\left(dp_{x-1},dp_{x-2}+x\cdot cnt_x\right).
$$

初值 `dp[0]=0`、`dp[1]=cnt[1]`，答案为 `dp[mx]`。下标是**数值**，不是原数组位置。

```c++
void solve(){
    int n;
    cin>>n;
    vector<int> a(n+1);
    int mx=0;
    for(int i=1;i<=n;i++){
        cin>>a[i];
        mx=max(mx,a[i]);
    }
    vector<int> cnt(mx+1,0),dp(mx+1,0);
    for(int i=1;i<=n;i++) cnt[a[i]]++;
    dp[1]=cnt[1];
    for(int x=2;x<=mx;x++){
        dp[x]=max(dp[x-1],dp[x-2]+x*cnt[x]);
    }
    cout<<dp[mx]<<endl;
}
```

**时间复杂度：**$O(n+\max a_i)$。递推可以避开沿值域递归产生的长调用链。写记忆化时，必须先判断 `x<=0`，再访问 `dp[x]`，否则会在 `dfs(-1)` 时越界。

若数值很大但不同的值很少，可以排序去重后做 DP；是否冲突仍看原数值相差是否为 $1$，不能把离散化后相邻的位置都当作冲突。

### 背包

```c++
// 01背包二维
int w[N],v[N];
int dp[N][N];
void solve(){
  cin>>n>>m;
  for(int i=1;i<=n;i++) cin>>v[i]>>w[i];
  for(int i=1;i<=n;i++){
    for(int j=0;j<=m;j++){
      if(v[i]<=j){
        dp[i][j]=max(dp[i-1][j],dp[i-1][j-v[i]]+w[i]);
      }
      else dp[i][j]=dp[i-1][j];
    }
  }
  cout<<dp[n][m]<<endl;
}
// 01背包一维
int dp[N];
int v[N],w[N];
void solve(){
  cin>>n>>m;
  for(int i=1;i<=n;i++) cin>>v[i]>>w[i];
  for(int i=1;i<=n;i++){
    for(int j=m;j>=v[i];j--){
      dp[j]=max(dp[j],dp[j-v[i]]+w[i]);
    }
  }
  cout<<dp[m]<<endl;
}
// 完全背包二维
void solve(){
  cin>>n>>m;
  for(int i=1;i<=n;i++) cin>>v[i]>>w[i];
  for(int i=1;i<=n;i++){
    for(int j=0;j<=m;j++){
      if(v[i]>j){
        dp[i][j]=dp[i-1][j];
      }
      else{
        dp[i][j]=max(dp[i-1][j],dp[i][j-v[i]]+w[i]);
      }
    }
  }
  cout<<dp[n][m]<<endl;
}
// 完全背包一维
int dp[N],v[N],w[N];
void solve(){
  cin>>n>>m;
  for(int i=1;i<=n;i++) cin>>v[i]>>w[i];
  for(int i=1;i<=n;i++){
    for(int j=v[i];j<=m;j++){
      dp[j]=max(dp[j],dp[j-v[i]]+w[i]);
    }
  }
  cout<<dp[m]<<endl;
}
```

#### 背包计数与初始化

最大值背包和计数背包的初始化不同：计数时“什么都不选、总和为零”有一种方案，其余和初始为零。01 背包要倒序枚举容量，完全背包正序枚举；若问恰好凑出的最小数量，不可达状态初始化为无穷大。

#### 例题

##### P1164 小 A 点菜 {#example-lg-p1164}

[题目链接](https://www.luogu.com.cn/problem/P1164)

每道菜最多点一次，求总价恰好为 $m$ 的方案数。沿用记忆化写法，`memo(u,sum)` 表示从第 $u$ 道菜开始、已花 `sum` 时的方案数，分别考虑选与不选。

价格为正，`sum==m` 时后面只能全部不选，返回一。也可以令 `dp[0]=1`，每道菜倒序执行 `dp[j]+=dp[j-a[i]]`。时间复杂度 $O(nm)$。


```c++
const int N=110;
int a[N];
int n,m;
vector<vector<int>> dp;

int memo(int u,int sum){// 从第u道菜开始选，已经花了sum时的方案数
    if(sum==m) return 1;
    if(sum>m || u>n) return 0;

    if(dp[u][sum]!=-1) return dp[u][sum];

    int res=memo(u+1,sum);
    if(sum+a[u]<=m){
        res+=memo(u+1,sum+a[u]);
    }
    return dp[u][sum]=res;
}

void solve(){
    cin>>n>>m;
    dp.assign(n+1,vector<int>(m+1,-1));
    for(int i=1;i<=n;i++) cin>>a[i];

    int ans=memo(1,0);
    cout<<ans<<endl;
}
```

##### P1466 集合 Subset Sums {#example-lg-p1466}

[题目链接](https://www.luogu.com.cn/problem/P1466)

把 $1\sim n$ 分为两个和相等的无序集合。总和为奇数时无解，否则转成从 $1\sim n$ 中选出总和为一半的子集。

每个子集和它的补集对应同一种划分，最后除二。这里算的是整数方案数；若题目要求取模，不能把取模后的结果直接除二，可以乘二的逆元，或固定某个元素在哪一边避免重复计数。

`memo(i,rem)` 表示用 $1\sim i$ 凑出 `rem` 的方案数，转移为不选和选 $i$。时间复杂度 $O(n\cdot tar)$。


```c++
const int N=40;
const int M=N*N;
int dp[N][M];
int n,tar;

// 当前考虑到第i个数，还需要凑齐rem的方案数
int memo(int i,int rem){
    if(rem==0) return 1;
    if(i<=0 || rem<0) return 0;
    if(dp[i][rem]!=-1) return dp[i][rem];

    int res=memo(i-1,rem);// 不选i
    if(rem-i>=0) res+=memo(i-1,rem-i);// 选择i

    return dp[i][rem]=res;
}

void solve(){
    cin>>n;
    memset(dp,-1,sizeof dp);
    int sum=(1+n)*n/2;
    if(sum&1){
        cout<<0<<endl;
        return;
    }
    tar=sum/2;
    int ans=memo(n,tar);
    cout<<ans/2<<endl;
}
```

##### P11246 小杨和整数拆分 {#example-lg-p11246}

[题目链接](https://www.luogu.com.cn/problem/P11246)

把 $n$ 拆成最少数量的完全平方数，每种平方数可重复使用，是完全背包。设 `dp[x]` 为恰好凑出 $x$ 的最少个数，枚举最后一个平方数：

$$
dp_x=\min_{i^2\le x}(dp_{x-i^2}+1),\qquad dp_0=0.
$$

原来的记忆化会沿着每次减一的分支产生 $O(n)$ 深度，$n\le10^5$ 时改为递推更稳。时间复杂度 $O(n\sqrt n)$。


```c++
void solve(){
    int n;
    cin>>n;
    vector<int> dp(n+1,n+1);
    dp[0]=0;
    for(int x=1;x<=n;x++){
        for(int i=1;i*i<=x;i++){
            dp[x]=min(dp[x],dp[x-i*i]+1);
        }
    }
    cout<<dp[n]<<endl;
}
```

### 最长上升子序列

维护 `q[len-1]` 为长度为 `len` 的子序列能达到的最优末尾。它不是原数组中的一条实际答案序列；替换末尾只为给后面的元素留出更容易接上的状态。

| 要求 | 维护方向 | 替换位置 |
| --- | --- | --- |
| 严格上升 | 升序 | `lower_bound`，第一个大于等于当前值 |
| 不下降 | 升序 | `upper_bound`，第一个大于当前值 |
| 严格下降 | 降序 | `lower_bound(...,greater<int>())`，第一个小于等于当前值 |
| 不上升 | 降序 | `upper_bound(...,greater<int>())`，第一个小于当前值 |

```c++
// 二分优化
signed main(){
  int n;
  cin>>n;
  vector<int> a(n+1);
  vector<int> q;
  for(int i=1;i<=n;i++) cin>>a[i];
  q.push_back(a[1]);
  for(int i=2;i<=n;i++){
    if(a[i]>q.back()) q.push_back(a[i]);
    else{
      int pos=lower_bound(q.begin(),q.end(),a[i])-q.begin();
      q[pos]=a[i];
    }
  }
  cout<<q.size()<<endl;
}
// 朴素做法
int dp[N];// 以i结尾的上升子序列长度的最大值
signed main(){
  cin>>n;
  for(int i=1;i<=n;i++) cin>>a[i];
  // 枚举每一个可能的结尾，看一下前面能够与他组成上升序列的长度的最大值是多少
  // 看一下例子 7 8 9 3 4 5 6 7 10
  // 上面例子就可以看出首先要初始化为1，然后枚举前面的每一个位置，取最长
  for(int i=1;i<=n;i++){
    dp[i]=1;
    for(int j=1;j<=i-1;j++){
      if(a[i]>a[j]) dp[i]=max(dp[i],dp[j]+1);
    }
  }
  int ans=0;
  // 最后一个位置不一定是最大的，显然的例子是前面所有数都比最后一个数字大，需要枚举
  for(int i=1;i<=n;i++) ans=max(ans,dp[i]);
  cout<<ans<<endl;
  return 0;
}
```

#### 例题

##### P1020 导弹拦截 {#example-lg-p1020}

[题目链接](https://www.luogu.com.cn/problem/P1020)

依次输入导弹高度直到文件结束，一套系统拦截的高度不能上升。求一套系统最多拦截多少枚，以及拦截全部导弹最少需要多少套系统，$n\le10^5$。

第一问是最长不上升子序列，允许相等，降序数组配 `upper_bound`。第二问是把序列分成最少条不上升子序列，答案等于严格 LIS 长度，这是 Dilworth 定理在序列上的形式：严格上升子序列里的导弹必须分给不同系统，而最少链覆盖恰好达到这个下界。

两问的等号边界不同，不能都写 `lower_bound`。时间复杂度 $O(n\log n)$。

```c++
void solve(){
    vector<int> q,d;
    int x;
    while(cin>>x){
        auto it=upper_bound(q.begin(),q.end(),x,greater<int>());
        if(it==q.end()) q.push_back(x);
        else *it=x;
        auto p=lower_bound(d.begin(),d.end(),x);
        if(p==d.end()) d.push_back(x);
        else *p=x;
    }
    cout<<q.size()<<endl<<d.size()<<endl;
}
```

### 最长公共子序列

```c++
int dp[N][N];// 表示在a中的第i个位置和b中的第j个位置的最长公共子序列长度
signed main(){
  int n,m;
  cin>>n>>m;
  string a,b;
  cin>>a>>b;
  a=" "+a;
  b=" "+b;
  for(int i=1;i<=n;i++){
    for(int j=1;j<=m;j++){
      // 相等就取的是前一个状态+1
      if(a[i]==b[j]) dp[i][j]=dp[i-1][j-1]+1;
      // 不相等就要看是继承上方单元格还是左边的单元格，取最大的，也就是分别对应最长上升子序列包含ai不包含bj和包含bj不包含ai
      else dp[i][j]=max(dp[i-1][j],dp[i][j-1]);
    }
  }
  cout<<dp[n][m]<<endl;
}
```

#### 例题

##### P1439 两个排列的最长公共子序列 {#example-lg-p1439}

[题目链接](https://www.luogu.com.cn/problem/P1439)

给定 $1\sim n$ 的两个排列，求 LCS 长度，$n\le10^5$。

普通 LCS 是 $O(n^2)$。注意每个值只出现一次，记录它在第一个排列里的位置，再把第二个排列映射成这些位置。映射后严格上升，就表示它们在两个排列里的先后顺序一致。因此只需求一次 LIS，时间复杂度 $O(n\log n)$。

这种直接一一映射依赖元素不重复，不能原样套到一般 LCS。

```c++
void solve(){
    int n;
    cin>>n;
    vector<int> pos(n+1),q;
    for(int i=1;i<=n;i++){
        int x;
        cin>>x;
        pos[x]=i;
    }
    for(int i=1;i<=n;i++){
        int x;
        cin>>x;
        x=pos[x];
        auto it=lower_bound(q.begin(),q.end(),x);
        if(it==q.end()) q.push_back(x);
        else *it=x;
    }
    cout<<q.size()<<endl;
}
```

## 杂项

### 随机数生成

```c++
// 随机数生成器（使用当前时间作为种子）
// 原理：mt19937 是梅森旋转算法，周期长达 2^19937-1，比 rand() 更均匀
mt19937 rng(chrono::steady_clock::now().time_since_epoch().count());
// 生成 [l, r] 范围内的随机整数
// 公式：uniform_int_distribution<int>(l, r)(rng)
int randint(int l, int r) {
  return uniform_int_distribution<int>(l, r)(rng);
}
// 生成 [l, r] 范围内的随机浮点数（double）
// 公式：uniform_real_distribution<double>(l, r)(rng)
double randdouble(double l, double r) {
  return uniform_real_distribution<double>(l, r)(rng);
}
// 生成 0 或 1 的随机布尔值
bool randbool() {
  return randint(0, 1);
}
// 随机打乱数组（使用 shuffle，比 random_shuffle 更安全）
// 原理：Fisher-Yates 洗牌算法
template<typename T>
void shuffle(vector<T>& a) {
  shuffle(a.begin(), a.end(), rng);
}
// 从数组中随机选择一个元素
template<typename T>
T randchoice(const vector<T>& a) {
  return a[randint(0, a.size() - 1)];
}
// 生成随机排列（1~n 的排列）
vector<int> randperm(int n) {
  vector<int> res(n);
  for (int i = 0; i < n; i++) res[i] = i + 1;
  shuffle(res);
  return res;
}
```



### STL

**基础容器：queue/priority_queue/stack/deque**

1. `queue` 队列
    - `size()`
    - `empty()`
    - `push()` 向队尾插入一个元素
    - `front()` 返回队头元素
    - `back()` 返回队尾元素
    - `pop()` 弹出队头元素
2. `priority_queue` 优先队列（默认是大根堆）
    - `size()`
    - `empty()`
    - `push()` 插入一个元素
    - `top()` 返回堆顶元素
    - `pop()` 弹出堆顶元素
    - 定义成小根堆的方式：`priority_queue<int, vector<int>, greater<int>> q;`
3. `stack` 栈
    - `size()`
    - `empty()`
    - `push()` 向栈顶插入一个元素
    - `top()` 返回栈顶元素
    - `pop()` 弹出栈顶元素
4. `deque` 双端队列
    - `size()`
    - `empty()`
    - `clear()`
    - `front()/back()`
    - `push_back()/pop_back()`
    - `push_front()/pop_front()`
    - `begin()/end()`
    - `[]`

------

**有序关联容器：set/map/multiset/multimap**

基于平衡二叉树（红黑树），动态维护有序序列

- `size()`
- `empty()`
- `clear()`
- `begin()/end()`
- `++, --` 返回前驱和后继，时间复杂度 O (logn)

1. `set/multiset`

    - `insert()` 插入一个数

    - `find()` 查找一个数

    - `count()` 返回某一个数的个数

    - `erase()`

        1. 输入是一个数 x，删除所有 x，复杂度 `O(k + logn)`

        2. 输入一个迭代器，删除这个迭代器

          

    - `lower_bound(x)` 返回大于等于 x 的最小的数的迭代器

    - `upper_bound(x)` 返回大于 x 的最小的数的迭代器

2. `map/multimap`

    - `insert()` 插入的数是一个 pair

    - `erase()` 输入键或迭代器；按键删除返回删除数量，按迭代器删除返回后继迭代器

    - `find()`

    - `[]` 注意 multimap 不支持此操作，时间复杂度是 O (logn)

    - `lower_bound()/upper_bound()`

3. 无序关联容器：`unordered_set, unordered_map, unordered_multiset, unordered_multimap`

    - 和上面类似，增删改查的时间复杂度是 O (1)

    - 不支持 `lower_bound()/upper_bound()`，迭代器的 `++`、`--`

------

#### map 边遍历边修改

`map` 可以边遍历边修改，但要区分修改值、插入和删除。常见实现使用红黑树，每个元素单独存放在一个节点中；插入时调整节点之间的连接，不会搬走已有元素，所以已有迭代器仍然有效。删除只会使指向被删元素的迭代器和引用失效，这是[标准对关联容器的保证](https://eel.is/c++draft/associative.reqmts#general-175)。

**修改值：** 用引用遍历，修改 `second` 即可。`first` 是只读的键，直接修改会破坏有序性；要改键应先删除再插入。以下片段省略公共头文件和 `main()`。

```c++
map<int,int> mp={{1,2},{3,4}};
for(auto &[x,y]:mp){ // C++17，x、y 引用原元素
    y++;            // 修改 mp 中的值
}
// 若写 auto [x,y]，得到的是副本，修改 y 不影响 mp
```

**插入元素：** `mp[x]` 在键不存在时也会插入元素，`map<int,int>` 的新值初始为 `0`；只想查询是否存在时用 `find()`。默认按键升序遍历，若循环中插入的新键大于当前键，且之后没有被删除，就会在后续被访问；小于当前键则不会回头访问。

```c++
map<int,int> mp={{1,1},{3,1}};
for(auto [x,y]:mp){
    cout<<x<<' ';
    if(x==1){
        mp[0]++; // 位于当前键之前，本轮不会访问
        mp[2]++; // 位于当前键之后，接下来会访问
    }
}
// 输出：1 2 3
```

范围 `for` 底层仍通过迭代器不断 `++`，不是先复制整个容器；即使写 `auto [x,y]`，也只复制当前元素。因此，若每次访问 `x` 都插入 `x+1`，循环就可能不断延长，不能按初始 `mp.size()` 估计遍历次数。只想根据修改前的数据转移时，可以先写 `auto old=mp;`，遍历 `old` 并修改 `mp`，复制的时间和额外空间均为 $O(n)$。参见[范围 for 的等价展开](https://eel.is/c++draft/stmt.ranged)和[下标访问规则](https://eel.is/c++draft/map.access)。

**删除当前元素：** 用显式迭代器接住 `erase` 返回的后继，删除分支不再额外 `++`。

```c++
for(auto it=mp.begin();it!=mp.end();){
    if(it->second==0) it=mp.erase(it);
    else ++it;
}
```

不能先 `mp.erase(it)` 再 `++it`，因为 `it` 已经失效。范围 `for` 中即使 `x,y` 是副本，删除当前键后继续下一轮也会递增失效的隐藏迭代器。`unordered_map` 的插入还可能触发 rehash，使所有迭代器失效，不能直接套用 `map` 的插入结论，参见[无序关联容器规则](https://eel.is/c++draft/unord.req#general-9)。

------

**bitset 位集**

```cpp
bitset<100005> s;
```

- `count()` 返回有多少个 1
- `any()` 判断是否至少有一个 1
- `none()` 判断是否全为 0
- `set()` 把所有位置成 1
- `set(k, v)` 将第 k 位变成 v
- `reset()` 把所有位置成 0
- `flip()` 等价于 `~`
- `flip(k)` 把第 k 位取反
- 支持位运算：`-, &, |, ^, ~, >>, <<, ==, !=`

------

**其他 STL 库：vector/pair/string**

1. `vector` 变长数组（倍增的思想）

    - `size()` 返回元素个数
    - `empty()` 返回是否为空
    - `clear()` 清空
    - `front()/back()`
    - `push_back()/pop_back()`
    - `begin()/end()`
    - `[]` 下标访问   

2. `pair<int, int>`

    - `first` 第一个元素
    - `second` 第二个元素
    - 支持比较运算，以`first`为第一关键字，以`second`为第二关键字（字典序）

3. `string` 字符串

    - `size()/length()` 返回字符串长度
    - `empty()`
    - `clear()`
    - `substr(起始下标, 子串长度)` 返回子串
    - `c_str()` 返回字符串所在字符数组的起始地址

**array/tuple**

**array**

所有元素都是一个类型，支持下标访问

```cpp
// 初始化和赋值
array<int, 3> arr1 = {1, 2, 3};
array<int, 3> arr2 = {1};
arr2 = arr1;
// 元素访问
arr[0] = 10;
// 迭代器
// 这里auto写全是 vector<int>::iterator
for(auto it = arr.begin(); it != arr.end(); ++it)
for(int& x : arr)  
// 大小
size_t sz = arr.size();
// 排序
sort(arr.begin(), arr.end());
// 所有元素设置为同一个值
fill(arr.begin(), arr.end(), 0);
arr.fill(42);
```

**tuple**

三个变量类型可以不同

```cpp
// 创建和初始化
tuple<int, double, string> t1(1, 2.3, "hello");
auto t2 = make_tuple(4, 5.6, "world");
auto t3 = tuple(7, 8.9, "!");
// 元素访问
int i = get<0>(t1);
double d = get<1>(t1);
string s = get<2>(t1);
// 结构化绑定
auto [a,b,c] = t1;
```



### 内置函数

```c++
#define all(x) (x).begin(), (x).end()
```

| **函数**             | **标准写法**                                    | **核心用途 / 注意事项**                                      |
| -------------------- | ----------------------------------------------- | ------------------------------------------------------------ |
| `unique`             | `a.erase(unique(all(a)), a.end());`             | 离散化去重，使用前必须先 `sort`                              |
| `accumulate`         | `accumulate(all(a), 0LL);`                      | 区间求和，算 `long long` 务必写 `0LL`                        |
| `nth_element`        | `nth_element(a.begin(), a.begin()+k, a.end());` | 求区间第 $k$ 大，完毕后 `a[k]` 为正确值，复杂度 $O(N)$       |
| `iota`               | `iota(all(a), 1);`                              | 递增填充，常用于并查集初始化 `fa[i]=i`                       |
| `fill`               | `fill(all(a), val);`                            | 区间赋任意值                                                 |
| `reverse`            | `reverse(all(a));`                              | 翻转容器/字符串                                              |
| `__builtin_popcount` | `__builtin_popcount(x)`                         | 求二进制中 `1` 的个数（`long long` 用 `__builtin_popcountll`） |
| `__builtin_clz`      | `31 - __builtin_clz(x)`                         | 求 $\lfloor\log_2 x\rfloor$                                  |
| `to_string` / `stoi` | `to_string(num)` / `stoi(s)`                    | 数字与字符串双向极速转换                                     |
| `string::find`       | `if (s.find(sub) != string::npos)`      (-1)    | 判断 `s` 是否包含子串 `sub`                                  |
| `clamp`              | `val = clamp(val, low, high);`                  | 限幅函数，防坐标越界                                         |
| `hypot`              | `hypot(dx, dy);`                                | 计算 $\sqrt{dx^2 + dy^2}$，防中间平方溢出                    |
| `next_permutation`   | `next_permutation(all(a))`                      | 生成下一个字典序排列，用前需先升序排序                       |
|                      |                                                 |                                                              |

- **自然对数 $\ln(x)$（以 $e$ 为底）：**

  使用 `std::log(x)`

- **常用对数 $\log_{10}(x)$（以 $10$ 为底）：**

  使用 `std::log10(x)`

- **二进制对数 $\log_2(x)$（以 $2$ 为底）：**

  使用 `std::log2(x)` （C++11 及以上支持）



 **$\lfloor \log_2(x) \rfloor$ 的三种常用求法**

```c++
// 1
inline int get_log2_safe(int x){
    int k=0;
    while((1<<(k+1))<=x)k++;
    return k;
}

// 2（需 x >= 1）
inline int get_log2_clz(int x){
    return 31-__builtin_clz(x);
}

// 3
inline int get_log2_lg(int x){
    return __lg(x);
}
```

**常用内置函数适用情况与依赖说明**

- **`__builtin_clz(x)`**：仅限 GCC/Clang，计算 32 位整数前导零个数。用 `31 - __builtin_clz(x)` 在 $O(1)$ 时间内求 $\lfloor \log_2(x) \rfloor$。传入 $x = 0$ 会触发未定义行为（程序崩溃/异常）。
- **`__lg(x)`**：仅限 GCC，直接返回 $\lfloor \log_2(x) \rfloor$（MSVC 或部分 Clang 环境不支持）。
- **`__gcd(a, b)` 与 `gcd(a, b)`**：`__gcd` 仅限 GCC/Clang（属于 GNU 拓展，非标准库）；`gcd` 需要 **C++17** 标准（位于 `<numeric>`）。

### 快速读入

下面的 `read()` 只读非负整数，调用时需保证还有数字可读。关闭同步后，不要混用 `cin` 与 `getchar()` / `scanf()` 读取同一份输入，输出也不要混用 `cout` 与 `printf()`。

```c++
int read(){
    int ret=0;
    char c=getchar();
    while(c<'0' || c>'9') c=getchar();
    while(c>='0' && c<='9'){
        ret=ret*10+(c-'0');
        c=getchar();
    }
    return ret;
}
```

```c++
#include<bits/stdc++.h>
using namespace std;
#define int long long 
#define endl '\n' // 交互题注释掉这一行，使用标准 endl 刷新输出
#define pii pair<int,int>

const int MOD=998244353;
const int N=2e5+10;
int a[N];

void solve(){
    
}

signed main(){
    ios::sync_with_stdio(false),cin.tie(nullptr);
    int T=1;
    // cin>>T;
    while(T--) solve();
    return 0;
}
```

* 外面开 里面分配
* `resize` 只能调整大小，不能清空原来数据 

```c++
diff.assign(n + 2, vector<int>(m + 2, 0));
pre.assign(n + 2, vector<int>(m + 2, 0));
```

### 换行与交互题

`'\n'` 是换行字符，`"\n"` 是含换行的字符串，都不主动刷新输出缓冲区。`"/n"` 写反了斜杠，`"\\n"` 会输出字面上的 `\n`，都不会换行。

标准 `endl` 会换行并刷新；模板把 `endl` 宏替换成了 `'\n'`，所以普通题中写 `cout<<ans<<endl;` 只换行，避免每行都强制刷新。

**交互题先注释掉公共外壳中的 `endl` 宏。** 每次完整输出询问后刷新，再读回答。`cin.tie(nullptr)` 取消了读入前自动刷新 `cout` 的绑定，不能靠后面的 `cin` 刷新询问。

```c++
// 已注释掉 endl 宏；询问格式和返回值按题面修改
int ask(int l,int r){
    cout<<"? "<<l<<" "<<r<<endl;
    int res;
    if(!(cin>>res)) exit(0);
    if(res==-1) exit(0); // 仅适用于题面用 -1 表示交互失败的情况
    return res;
}
```

也可以保留宏，询问写成 `cout<<"? "<<l<<" "<<r<<'\n'<<flush;`，或换行后调用 `cout.flush();`。`flush` 只刷新，不补换行。最终答案也按题面格式输出并刷新，不向标准输出打印调试信息。

宏还在时，`std::endl` 中的 `endl` 也会被替换，不能靠加 `std::` 绕过。

### 小数输出与浮点精度

保留小数点后 $k$ 位，用 `fixed<<setprecision(k)`，需要 `<iomanip>`，公共头文件 `<bits/stdc++.h>` 已包含。

```c++
double ans=1.0/6;
cout<<fixed<<setprecision(2)<<ans<<endl; // 0.17
cout<<fixed<<setprecision(6)<<ans<<endl; // 0.166667
```

输出会按实际存储的浮点值舍入，不是截断；不要依赖十进制恰好处于中点时一定向上舍入。只写 `setprecision(k)`，在默认格式下表示 $k$ 位有效数字，可能使用科学计数法。

`fixed` 和精度设置会影响后续浮点输出，跨 `solve()` 也会保留。需要恢复默认格式时写 `cout<<defaultfloat<<setprecision(6);`。格式设置不会把整数表达式自动变成小数。

#### 整数除法与类型转换

```c++
int a=1,b=3; // b!=0
double x=a/b;                 // 0，先做了整数除法
double y=1.0*a/b;             // 先转成 double 再除
long double z=(long double)a/b;
cout<<fixed<<setprecision(10)<<z<<endl;
```

`(double)(a/b)` 也来不及保留小数，必须在除法前转换。`double` 通常只有约 $15\sim16$ 位十进制有效数字，多输出几位不能提高计算精度；需要时用 `long double`，常量写成 `1.0L`，但其精度取决于编译环境。金额等要求十进制精确计算的问题可按题意转成整数单位。

#### 判等、取整与负零

```c++
double a=0.1+0.2,b=0.3;
const double eps=1e-9;
bool same=fabs(a-b)<eps; // eps 按数据范围和题目误差要求选取

cout<<floor(-1.8)<<endl; // -2，向下取整
cout<<ceil(-1.8)<<endl;  // -1，向上取整
cout<<(int)(-1.8)<<endl; // -1，向零截断
cout<<round(-1.5)<<endl; // -2，中点向远离 0 的方向取整
```

上面的 `eps` 比较用于绝对误差；题目若给出相对误差要求，还要结合数值大小判断。`fixed<<setprecision(k)` 只控制显示，不会改变变量中的值，也不能修复前面的整数除法或计算误差。

输出接近 $0$ 的负数可能得到 `-0.000000`。若题目要求消除负零，例如保留 $6$ 位时，可在最终输出前将 `fabs(ans)<0.5e-6` 的 `ans` 置为 `0`；不要把这个显示阈值用于中间计算。

### 读入与类型易错点

| 写法 | 注意事项 |
| --- | --- |
| `cin>>s` | 跳过前导空白，读到下一个空白为止；含空格的整行用 `getline` |
| `cin>>c` | `c` 为 `char` 时默认跳过空格、换行；要保留空白用 `cin.get(c)` |
| `while(cin>>x)` | 用本次读入结果控制循环；预先判断 `eof()` 不能保证下次读入成功 |
| `s[i]-'0'` | 数字字符转数值，需保证字符在 `'0'` 到 `'9'` 之间 |
| `stoll(s)` | 转成 `long long`；`stoi(s)` 返回库接口的 `int`，常见评测环境中为 32 位，不会因宏而变成 64 位 |
| `1LL<<k` | 用 64 位整数移位；`1<<k` 的左侧仍是普通 `int` 字面量，常用非负掩码需保证 $0\le k<63$ |

`#define int long long` 只替换代码中的 `int` 标记，不会改变字面量和库函数返回类型。若单独使用 C 风格 IO，`long long` 用 `%lld`；`scanf` 读 `double` 用 `%lf`，读 `long double` 用 `%Lf`，`printf` 输出时分别用 `%.6f`、`%.6Lf`。格式串不会被宏修改。

### int128

| **类型**    | **位数** | **范围（近似值）**       | **范围（精确值）**      |
| ----------- | -------- | ------------------------ | ----------------------- |
| `int`       | 32-bit   | $\pm 2 \times 10^9$      | $[-2^{31}, 2^{31}-1]$   |
| `long long` | 64-bit   | $\pm 9 \times 10^{18}$   | $[-2^{63}, 2^{63}-1]$   |
| `__int128`  | 128-bit  | $\pm 1.7 \times 10^{38}$ | $[-2^{127}, 2^{127}-1]$ |

```c++
#include <iostream>
#include <string>
#include <algorithm>
#include <functional>

using namespace std;

namespace my128 {
    using int128 = __int128_t;

    int128 abs(const int128 &x) {
        return x > 0 ? x : -x;
    }

    // 修复后的输入重载
    istream &operator>>(istream &it, int128 &j) {
        string s;
        if (!(it >> s)) return it; // 读取字符串
        
        int128 ans = 0;
        bool f = false;
        int i = 0;
        
        if (s[0] == '-') {
            f = true;
            i = 1;
        } else if (s[0] == '+') {
            i = 1;
        }
        
        for (; i < s.size(); ++i) {
            if (s[i] >= '0' && s[i] <= '9') {
                ans = ans * 10 + (s[i] - '0');
            } else {
                break; // 遇到非数字字符停止
            }
        }
        
        j = f ? -ans : ans;
        return it;
    }

    // 输出重载（保持原样，这个递归写法是对的）
    ostream &operator<<(ostream &os, const int128 &j) {
        if (j == 0) return os << "0";
        string ans;
        function<void(int128)> write = [&](int128 x) {
            if (x < 0) ans += '-', x = -x;
            if (x > 9) write(x / 10);
            ans += (char)(x % 10 + '0');
        };
        int128 temp = j;
        if (temp < 0) {
            ans += '-';
            temp = -temp;
        }
        write(temp);
        return os << ans;
    }
}
using namespace my128;
```

**函数支持**：`abs()` 这种标准库函数可能不支持 `__int128`，建议自己写：`auto my_abs = [](int128 x) { return x < 0 ? -x : x; };`。

**速度测试**：`__int128` 的乘法和加减法很快，但**除法和取模**相对较慢（比 `long long` 慢数倍），在有严格时限且大量取模的题目中要小心，并且不能直接cin/cout，需要转换成字符串（但一般只有中间过程会爆 long long，所以最后答案转成 long long 输出即可）。

### getline

`getline(cin,line)` 读取一整行，保留行内空格，读走行末的 `'\n'`，但不把换行放进 `line`。空行会读成空字符串，也算成功读到一行。

#### cin 后接 getline

`cin>>n` 读完数字后，行末换行还在。此时直接 `getline`，如果后面紧接换行，就会得到空字符串。题目保证正文从下一行开始时，先丢弃当前行剩余内容，再逐行读取：

```c++
void solve(){
    int n;
    cin>>n;
    cin.ignore(numeric_limits<streamsize>::max(),'\n');
    string line;
    for(int i=1;i<=n;i++){
        if(!getline(cin,line)) return;
        cout<<line<<endl;
    }
}
```

`cin.ignore()` 不带参数只丢弃一个字符，只有确定下一个字符就是换行时才够用。上面的写法会丢弃直到换行的所有内容，**同一行还有有效数据时不能这样跳过**。也可以额外 `getline(cin,line)` 一次读走当前行剩余部分，原有 CF 52C 例题采用的就是这种写法。

只有从 `>>` 切换到逐行读入时需要处理残留内容，连续调用 `getline` 不要每次都额外吸收换行，否则会跳过有效行。

不需要保留空行和行首空白时，可以写：

```c++
string line;
getline(cin>>ws,line);
```

`ws` 会跳过所有连续空白，包括多个换行和下一行开头的空格。空行有意义、需要保留缩进时，用前面的 `ignore` 加 `getline`。

#### 读到文件结束与自定义分隔符

```c++
string line;
while(getline(cin,line)){
    cout<<line<<endl;
}
```

即使文件最后一行没有换行，只要读到了字符，这一行仍会被处理。`getline(cin,line,',')` 则读到逗号为止，读走逗号但不保存，逗号前的换行也会作为普通字符读入。

#### stringstream 拆分一行

`stringstream ss(line)` 将这一行当成输入流，`ss>>x` 和 `cin>>x` 一样默认跳过前导空白。每行重新创建 `ss`，避免上一行的内容和失败状态影响后续读入。

```c++
string line;
while(getline(cin,line)){
    stringstream ss(line);
    int l,r,v;
    if(!(ss>>l>>r)) continue;
    if(ss>>v){
        // 读到第三个数，按修改处理
    }
    else{
        // 只有两个数，按查询处理
    }
}
```

这里假设每行只有 $2$ 个或 $3$ 个整数。`if(ss>>v)` 是尝试读入第三个数，能直接处理行末多余空格，不要只凭 `ss.eof()` 判断是否还有参数。

完整的读入和区间拆分见[CF 52C 环形区间例题](#example-cf-52c)。



### 重载比较运算符

1. **sort**
   * **排序规则**：`sort` 默认使用 `operator<`（或你提供的自定义比较器）来决定顺序。
     当 `a < b` 返回 `true` 时，表示 **`a` 应排在 `b` 的前面**（即按升序排列）。
   * **重载 `operator<` 的语义**：
     `*this` 对应左侧元素 `a`，`o` 对应右侧元素 `b`。
   * 例如，若想让解题多（`cnt` 大），罚时少（`p` 小）的队伍排在最前面（`a[0]`）：

```c++
bool operator<(const Node& o) const {
    if (cnt != o.cnt) return cnt > o.cnt; // 题多 排前面 返回true
    return p < o.p;                       // 罚时少 排前面 返回true
}
```

如果比较两个结构体元素，需要使用对应的重载符号，重载大于号就用大于号比较，反之用小于号比较

2. **priority_queue**

   `priority_queue<T>` 底层使用 `less<T>` 作为比较器（即 `operator<`），其行为与 `sort` **相反**：

   * 在优先队列中，比较器用于判断 **优先级**。
     若 `a < b` 返回 `true`，则队列认为 **`a` 的优先级低于 `b`**（即 `a` 更“小”），于是把 `a` 沉到堆底，而 `b` 浮到堆顶（`top()`）。
   * 因此，默认情况下，**堆顶是 `operator<` 意义下的“最大”元素**（因为较大的元素会被认为优先级更高，被推到顶部）。
