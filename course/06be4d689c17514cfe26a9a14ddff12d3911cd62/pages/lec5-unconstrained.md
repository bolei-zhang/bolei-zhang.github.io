<section data-state="no-toc-progress">
<div class="bottom20"></div>

<h1 class="no-toc-progress"> 最优化方法</h1>

<hr class="width50 center">

### 无约束问题的梯度下降法

<div class="bottom6"></div>

<h4 class="no-toc-progress">张伯雷</h4>

#### 南京邮电大学 计算机学院 &nbsp;&nbsp; 

#### _bolei.zhang@njupt.edu.cn_

#### [http://bolei-zhang.github.io/course/opt.html](http://bolei-zhang.github.io/course/opt.html)
</section>



##### 目录
---

- <p class="content"><h4>无约束优化问题</h4></p>

- <p class="content"><h2>线搜索算法</h2></p>

- <p class="content"><h2>梯度下降法</h2></p>



##### 上节课内容回顾
---
泰勒展开

<div style="font-size: 28px; margin: -10px  -10px 0;">

$$
f(x) = f\left( a\right) + \frac{{f}^{\prime }\left( a\right) }{1!}\left( {x - a}\right) + \frac{{f}^{\prime \prime }\left( a\right) }{2!}{\left( x - a\right) }^{2} + \cdots + \frac{{f}^{(n) }\left( a\right) }{n!}{\left( x - a\right) }^{n} + o[(x-a)^n].
$$
</div>

<span class="fragment">
   
凸函数的一阶条件

<div style="font-size: 28px; margin: -10px  -10px 0;">

$$ f(y) \geq f(x) + \nabla f(x)^T (y-x) $$
</div>
</span>

<span class="fragment">
   
KKT条件

<div style="font-size: 28px; margin: -10px  -10px 0;">

`$$\begin{aligned}
 {f}_{i}\left( {x}^{ \star }\right) & \leq 0,\;i = 1,\ldots, m \\
 {h}_{i}\left( {x}^{ \star }\right) & = 0,\;i = 1,\ldots, p \\
{\lambda }_{i}^{ \star } & \geq 0,~i = 1,\ldots, m \\
{\lambda }_{i}^{ \star }{f}_{i}\left( {x}^{ \star }\right) \; &= 0,\;i = 1,\ldots, m\\
\nabla {f}_{0}\left( {x}^{ \star }\right) + \mathop{\sum }\limits_{{i = 1}}^{m}{\lambda }_{i}^{ \star }\nabla {f}_{i}\left( {x}^{ \star }\right) + \mathop{\sum }\limits_{{i = 1}}^{p}{\nu }_{i}^{ \star }\nabla {h}_{i}\left( {x}^{ \star }\right) & = 0, 
\end{aligned}$$`
</div>
</span>



#####  无约束优化问题
---


本章中，我们关注求解无约束的优化问题

<div style="font-size: 32px; margin: -10px  -10px 0;">

$$\min \quad f(x)$$
</div>

- 其中，$f:\mathbb{R}^n \rightarrow \mathbb{R}$为二阶连续可微的凸函数

<span class="fragment">

根据无约束凸优化问题的最优性条件，$x^*$为最优解当且仅当满足以下条件（最优解不一定存在）

<div style="font-size: 28px; margin: -10px  -10px 0;">

$$\nabla f(x^*) = 0$$
</div>
</span>



#####  优化算法
---
例1:

<div style="font-size: 32px; margin: -10px  -10px 0;">

$$\min \quad (1/2)x^TPx + q^T x +r $$
</div>

其中`$P \in S_+^n$`.

<span class="fragment">
    
例2:

<div style="font-size: 32px; margin: -10px  -10px 0;">

$$\min \quad f(x) = \log (\sum_{i=1}^n \exp (a_i^T x + b_i))$$
</div>
</span>



#####  下降方法
---
迭代算法：从一个初始值$x^{(0)}$ 出发，计算出一个序列的$x$的值$x^{(0)}, x^{(1)}, ... \in \text{dom} f$，使得当$k \rightarrow \infty$时, $f(x^{(k)}) \rightarrow p^*$


<span class="fragment">

- 实际情况下，算法会在满足一定条件时终止，例如$|f(x^{(k)}) - p^*|\leq \epsilon, ~\epsilon >0$（仅在$p^*$已知时可直接检验）
</span>

<span class="fragment">

算法：通用下降方法

<div style="font-size: 32px; margin: -10px  -10px 20px 0; color='SteelBlue'">
    
1. 输入：一个初始点$x^{(0)} \in \text{dom} f$ 
2. 重复：
3. &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;找到一个下降的<font color="SteelBlue">方向</font>$\Delta x^{(k)}$
4. &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;选择一个<font color="SteelBlue">步长</font> $\alpha^{(k)}$
5. &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;更新：$x^{(k+1)} = x^{(k)} + \alpha^{(k)} \Delta x^{(k)}$
6. Until：满足<font color="SteelBlue">停止条件</font>
</div>

</span>



#####  下降方向
---

为了找到合适的搜索方向，希望在每次迭代之后，都有

$$f_0(x^{(k+1)}) < f_0(x^{(k)})$$ 
</span>

<span class="fragment">

- 根据凸函数的一阶条件：$f_0(y) \geq f_0(x^{(k)}) + \nabla f_0(x^{(k)})^T (y-x^{(k)})$，取$y=x^{(k+1)}$且$\alpha^{(k)}>0$，由严格下降可推出
<div style="font-size: 32px; margin: -20px  -10px 0;">
    
$$\nabla f_0 (x^{(k)})^T \Delta x^{(k)} < 0$$
</div>

- 即下降方向需要和梯度方向成钝角



##### 目录
---

- <p class="content"><h2>无约束优化问题</h2></p>

- <p class="content"><h4>线搜索算法</h4></p>

- <p class="content"><h2>梯度下降法</h2></p>



#####  步长
---

例：考虑一个二次函数的优化问题$\min f(x) = x^2$。取初始点为$x=1$，此时的方向只有两种选择{$-1, +1$}。取$\Delta x^{(k)} = -sign(x^{(k)})$.

<span class="fragment">
    
考虑以下两种步长

$$\alpha_1^{(k)} = \frac{1}{3^{k+1}}, \alpha_2^{(k)} = 1+ \frac{2}{3^{k+1}}$$
</span>

<span class="fragment">

可以得到

$$x_1^{(k)} = \frac{1}{2}(1+\frac{1}{3^{k}}), x_2^{(k)} = \frac{(-1)^k}{2}(1+\frac{1}{3^{k}})$$
</span>



#####  精确线搜索算法 (Exact Line Search)
---

假设下降方向$\Delta x^{(k)}$给定，且沿此方向的最小值可取到，选择步长$\alpha^{(k)}$

$$\alpha^{(k)} = \arg \min_{\alpha > 0} f_0(x^{(k)} + \alpha \Delta x^{(k)})$$ 
</span>

<span class="fragment">

- 一维、凸优化问题
</span>

<span class="fragment">
    
- （$f$ 为凸函数当且仅当对所有的$x \in \text{dom} f$ 与$v$, 满足$x+ tv\in \text{dom} f$的函数$g(t) = f(x+ tv)$ 为凸函数. ）
</span>

<span class="fragment">
    
- 但是，由于需要在每一步的计算该步长，代价较高
</span>



##### 精确步长搜索
---

设二次函数$f(x, y) = x^2 +10y^2$, 初始点$(x^{(0)}, y^{(0)})$ 取为$(10, 1)$, 假设搜索方向为$(-20, -20)$, 精确步长应该是多少？

<div class="right5">
    <img src="../img/lec6/2.png" width=601px height=309px  style="float:right;position:absolute; top: 210px; left: 10px;">
</div>



#####  黄金分割法 (Golden-section Search)
---

<div class="right5">
    <img src="../img/lec6/7.png" width=461px height=239px  >
</div>

<span class="fragment">

算法：黄金分割法（优选法，华罗庚等）
    
<div style="font-size: 32px; margin: -10px  -10px 20px 0; color='SteelBlue'">
    
1. 输入：初始步长区间$[a,b]=[0,\alpha_{\max}]$包含沿搜索方向的一个最小点；令$\phi(\alpha)=f_0(x^{(k)}+\alpha\Delta x^{(k)})$，$\tau=(\sqrt{5}-1)/2$.
2. 重复：
3. &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;取$\alpha_1=a+(1-\tau)(b-a)$、$\alpha_2=a+\tau(b-a)$，分别计算$\phi(\alpha_1)$与$\phi(\alpha_2)$
4. &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;如果$\phi(\alpha_1) \leq \phi(\alpha_2)$，保留区间$[a,\alpha_2]$，令$b=\alpha_2$
5. &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;否则，保留区间$[\alpha_1,b]$，令$a=\alpha_1$
6. Until：满足停止条件
</div>
</span>



##### 目录
---

- <p class="content"><h2>无约束优化问题</h2></p>

- <p class="content"><h2>线搜索算法</h2></p>

- <p class="content"><h4>梯度下降法</h4></p>



#####  下降方向
---

为了找到合适的搜索方向，希望在每次迭代之后，都有

$$f_0(x^{(k+1)}) < f_0(x^{(k)})$$ 
</span>

<span class="fragment">

- 根据凸函数的一阶条件：$f_0(y) \geq f_0(x^{(k)}) + \nabla f_0(x^{(k)})^T (y-x^{(k)})$，取$y=x^{(k+1)}$且$\alpha^{(k)}>0$，由严格下降可推出
<div style="font-size: 32px; margin: -20px  -10px 0;">
    
$$\nabla f_0 (x^{(k)})^T \Delta x^{(k)} < 0$$
</div>

- 即下降方向需要和梯度方向成钝角



#####  梯度下降法
---
方向选择为当前点的负梯度方向；若$\nabla f_0(x^{(k)})=0$，则停止

$$\Delta x^{(k)} = -\nabla f_0(x^{(k)})$$

<div style="font-size: 32px; margin: -10px  -10px 40px 0; color='SteelBlue'">
    
1. 输入：一个初始点$x^{(0)} \in \text{dom} f$ 
2. 重复：
3. &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$\Delta x^{(k)} = -\nabla f_0(x^{(k)})$
4. &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;选择一个步长 $\alpha^{(k)} = \arg \min_{\alpha > 0} f_0(x^{(k)} + \alpha \Delta x^{(k)})$（假设最小值可取到）
5. &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;更新：$x^{(k+1)} = x^{(k)} + \alpha^{(k)} \Delta x^{(k)}$
6. Until：满足停止条件
</div>

<span class="fragment">
    
<div class="right5">
    <img src="../img/lec6/1.png" style="float:right;position:absolute; top: 150px; right: 10px;" width=301px height=309px  >
</div>
</span>



#####  梯度下降法动画展示
---
<div class="right5">
    <img src="../img/lec6/11.gif" width=601px height=501px>
</div>



##### 二次函数的梯度法
---

设二次函数$f(x, y) = x^2 +10y^2$, 初始点$(x^{(0)}, y^{(0)})$ 取为$(10, 1)$, 取固定步长$\alpha^{(k)}=0.085$. 我们使用梯度法$x^{(k+1)}=x^{(k)}-\alpha^{(k)}\nabla f(x^{(k)})$进行1次迭代，计算迭代一次之后的$(x, y)$的值

<div class="right5">
    <img src="../img/lec6/2.png" width=601px height=309px  style="float:right;position:absolute; top: 210px; left: 10px;">
</div>




#####  终止条件
---
- $|f_0(x^{(k)})-p^*| \leq \epsilon$
- $\Vert x^{(k)}-x^{(k+1)}\Vert_2 \leq \epsilon$
- $|f_0(x^{(k)})-f_0(x^{(k+1)})| \leq \epsilon$
- $\Vert \nabla f_0(x^{(k)})\Vert_2 \leq \epsilon$

<span class="fragment">
    
以上的条件都有一定的缺点
</span>




#####  收敛性分析-函数的强凸性
---

一个函数$f$是<font color="steelBlue">强凸</font>的，则$\exists m > 0$, 使得$\forall x \in \text{dom} f, \nabla^2 f(x) \succeq m I$

<span class="fragment">

- 性质： $f(y) \geq f(x) + \nabla f(x)^T (y-x) + \frac{m}{2}||y-x||_2^2$
</span>

<span class="fragment">

还可以得到以下性质

- $f(x) - p^* \leq \frac{1}{2m}||\nabla f(x)||_2^2$
- $||x^* - x ||_2 \leq \frac{2}{m} ||\nabla f(x)||_2$
</span>

<span class="fragment">
    
结论: 对于强凸的函数$f_0(x)$, 当$\nabla f_0(x) \rightarrow 0$时，$f_0(x)$趋近于最优值, $x$逼近最优解
</span>



#####  收敛性分析-函数的光滑性
---
对于本章二阶连续可微的凸函数$f$，<font color="steelBlue">光滑</font>等价于$\exists M > 0$, 使得$\forall x \in \text{dom} f, \nabla^2 f(x) \preceq M I$


<span class="fragment">
    
根据函数的光滑性，可以得到以下性质

- $f(y) \leq f(x) + \nabla f(x)^T (y-x) + \frac{M}{2}||y-x||_2^2$
- $f(x) - p^* \geq  \frac{1}{2M}||\nabla f(x)||_2^2$
</span>

<span class="fragment">

<div class="right5">
    <img src="../img/lec6/9.png" width=411px height=239px  >
</div>
</span>



#####  梯度下降法-收敛性分析
---
假设: $f$在$\mathbb{R}^n$上二阶连续可微，具有<font color="steelBlue">强凸</font>性和光滑性：$MI \succeq \nabla^2 f(x) \succeq mI$，$0<m\leq M$

函数值误差的Q-线性收敛：存在$c\in(0,1)$，对充分大的$k$有

$$
f(x^{(k+1)})-p^* \leq c\bigl(f(x^{(k)})-p^*\bigr), \qquad 0<c<1
$$



#####  收敛性证明 (精确线搜索)
---
1. 定义函数
<div style="font-size: 22px; margin: -10px  -10px 0;">
    
   $$\tilde{f}(\alpha) = f(x^{(k)}+ \alpha \Delta x^{(k)}) = f(x^{(k)} - \alpha \nabla f(x^{(k)}))$$
</div>

<span class="fragment">
    
2. 根据光滑性:
<div style="font-size: 24px; margin: -10px  -10px 0;">
    
   $$f(x^{(k)} - \alpha \nabla f(x^{(k)})) \leq f(x^{(k)}) + \nabla f(x^{(k)})^T (-\alpha \nabla f(x^{(k)})) + \frac{M}{2}||-\alpha \nabla f(x^{(k)})||_2^2$$

</div>
</span>

<span class="fragment">
    
3. 等价于:
<div style="font-size: 24px; margin: -10px  -10px 0;">
    
   $$\tilde{f}(\alpha) \leq f(x^{(k)}) -\alpha||\nabla f(x^{(k)})||_2^2 + \frac{M\alpha^2}{2}||\nabla f(x^{(k)})||_2^2 $$
</div>
</span>



#####  收敛性证明 (精确线搜索)
---
4. 若梯度为零则已达最优；否则，精确线搜索不差于候选步长$\alpha=1/M$，故$\tilde{f}(\alpha_{exact})\leq\tilde{f}(1/M)$，再由上界得到
<div style="font-size: 24px; margin: -10px  -10px 0;">
    
   $$f(x^{(k+1)}) = \tilde{f}(\alpha_{exact}) \leq f(x^{(k)}) -  \frac{1}{2M}||\nabla f(x^{(k)})||_2^2$$
</div>
</span>

<span class="fragment">
    
5. 联合不等式$p^* \geq  f(x) - \frac{1}{2m}||\nabla f(x)||_2^2$，可得
<div style="font-size: 24px; margin: -10px  -10px 0;">
    
   $$f(x^{(k+1)})-p^* \leq (1-\frac{m}{M})(f(x^{(k)})-p^*)$$
</div>
</span>

<span class="fragment">
    
6. 令$c = 1-m/M\in[0,1)$，递推得到（$c=0$时至多一步到达最优）
<div style="font-size: 24px; margin: -10px  -10px 0;">
    
   $$f(x^{(k)})-p^* \leq c^k (f(x^{(0)})-p^*)$$
</div>

即随着$k \rightarrow \infty$, $f(x^{(k)})\rightarrow p^*$，且由强凸性，$||x^{(k)}-x^*||_2^2\leq 2(f(x^{(k)})-p^*)/m\rightarrow0$
</span>



#####  总结
---
- 对于无约束可微的凸优化问题，通过迭代法求解最优解
- 迭代法中有三个因素：步长、方向、停止条件
- 步长搜索为线搜索方法，分为精确线搜索和不精确线搜索
- 方向可以采用负梯度的方向
- 在强凸、光滑假设下，采用精确线搜索的梯度下降法具有线性收敛保证



#####  作业
---
1. 对$𝑓(𝑥) = − \log 𝑥 + 𝑥$，初始点为$𝑥^{(0)} = 3$，经过一步的固定步长$0.1$的梯度下降法后的$𝑥^{(1)}$取值为多少？
2. 对于函数$f(x) = x_1^2 + x_2$, 取初始点为$𝑥^{(0)} = (2, 1)$，经过一步的精确步长的梯度下降法后的$𝑥^{(1)}$取值为多少？
3. (选做) 证明强凸性的两个性质：
    - $f(x) - p^* \leq \frac{1}{2m}||\nabla f(x)||_2^2$
    - $||x^* - x ||_2 \leq \frac{2}{m} ||\nabla f(x)||_2$
4. (选做) 证明例2（Page 5）中的log-sum-exp为凸函数




##### 目录
---
- <p class="content"><h4>梯度下降法</h4></p>

- <p class="content"><h2>牛顿法</h2></p>

- <p class="content"><h2>次梯度法</h2></p>




#####  梯度下降法的收敛性
---
结论：在上述假设下，精确线搜索梯度下降法线性收敛。当$0<c<1$且$f(x^{(0)})-p^*>\epsilon>0$时，至多$\left\lceil\frac{\log ((f(x^{(0)})-p^*)/\epsilon)}{\log (1/c)}\right\rceil$步达到$f(x^{(k)})-p^*\leq\epsilon$；初始已达精度需0步，$c=0$时至多1步

<span class="fragment">

- 根据分子可以看出，收敛速度取决于初始点的选择$x^{(0)}$，以及需求的精度$\epsilon$
</span>

<span class="fragment">

- 分母中$c=1-m/M$，当$m/M\ll1$时，$\log(1/c)=-\log(1-m/M)\approx m/M$；这个值越小，收敛上界越差
</span>



#####  强凸性与光滑性
---

条件数（Condition number）: 对于非奇异对称矩阵$A$，2-范数条件数$cond_2(A)$为<font color='red'>特征值绝对值的最大值与最小值之比</font>；对称正定时即$\lambda_{\max}(A)/\lambda_{\min}(A)$

- 条件数越小，矩阵越 “良态”，当$cond (A)$接近1时，矩阵为良态矩阵。
- 条件数越大，矩阵越 “病态”，当$cond (A)$ 大，矩阵为病态矩阵。

<span class="fragment">
    
`$$ mI \preceq \nabla^2 f(x) \preceq MI $$`

$\kappa = \frac{M}{m}$为Hessian矩阵$\nabla^2 f(x)$的条件数（$cond_2(\nabla^2 f(x))$）上界
</span>



#####  例
---
$$f(x, y) = \frac{1}{2}(x^2 + \gamma y^2), ~~ \gamma > 0$$

<span class="fragment">

- Hessian矩阵的特征值为$1, \gamma$.

</span>
<span class="fragment">

- 对于$m$和$M$，最紧（tightest）的选择为$m =\min \langle 1, \gamma \rangle$, $M=\max \langle 1, \gamma \rangle$

</span>
<span class="fragment">

- 假设初始点为$(x^{(0)},y^{(0)})=(\gamma,1)$，采用精确线搜索（非最优点处$\alpha^{(k)}=2/(1+\gamma)$），可以推出

<div style="font-size: 28px; margin: -0px  -10px 0;">

$$x^{(k)} = \gamma (\frac{\gamma-1}{\gamma +1})^k, y^{(k)} = (-\frac{\gamma-1}{\gamma +1})^k$$
</div>




#####  收敛速度
---
根据精确步长梯度下降法的收敛上界，当$m/M \rightarrow 1$时，收敛保证越好；$m=M$时至多一步到达最优

<div class="right5">
    <img src="../img/lec6/19.png" width=751px height=249px  >
</div>



#####  收敛速度
---
比较精确步长与不精确步长的收敛速度

<div class="right5">
    <img src="../img/lec6/converge.jpg" width=651px height=399px  >
</div>




##### 目录
---
- <p class="content"><h2>梯度下降法</h2></p>

- <p class="content"><h4>牛顿法</h4></p>

- <p class="content"><h2>次梯度法</h2></p>



##### 牛顿法 (Newton's Method)
---
牛顿步

`$$\Delta x_{nt} = -\nabla^2 f(x)^{-1} \nabla f(x)$$`

<span class="fragment">

当$\nabla^2 f(x)$为正定且$\nabla f(x)\ne0$时，可以推出：

`$$\nabla f(x)^T \Delta x_{nt} = -\nabla f(x)^T \nabla^2 f(x)^{-1} \nabla f(x) < 0$$`
</span>




##### 牛顿法 (Newton's Method)
---
考虑 `$f\left( x\right)$` 在 `${x}^{k}$` 的二阶泰勒展开

<div style="font-size: 30px; margin: -10px  -10px 0;">

$$
f\left( {{x}^{k} + \Delta x^{k}}\right) = f\left( {x}^{k}\right) + \nabla f{\left( {x}^{k}\right) }^{\mathrm{T}}\Delta x^{k} + \frac{1}{2}{\left( \Delta x^{k}\right) }^{\mathrm{T}}{\nabla }^{2}f\left( {x}^{k}\right) \Delta x^{k} + o\left( {\begin{Vmatrix}\Delta x^{k}\end{Vmatrix}}^{2}\right) .
$$
</div>

<span class="fragment">

- 忽略其中的高阶项, 求关于 `$\Delta x^{k}$` 的函数的稳定点

<div style="font-size: 30px; margin: -10px  -10px 0;">

$$
{\nabla }^{2}f\left( {x}^{k}\right) \Delta x^{k} = - \nabla f\left( {x}^{k}\right)
$$
</div>
</span>

<span class="fragment">

- 牛顿法更新公式

<div style="font-size: 30px; margin: -10px  -10px 0;">

$$
{x}^{k + 1} = {x}^{k} - \alpha {\nabla }^{2}f{\left( {x}^{k}\right) }^{-1}\nabla f\left( {x}^{k}\right) .
$$
</div>
</span>



##### 牛顿法的方向
---
对目标函数$f$的二阶近似

<div style="font-size: 30px; margin: -10px  -10px 0;">

`$$\hat{f}(x+v) = f(x) + \nabla f(x)^T v + \frac{1}{2}v^T \nabla^2 f(x)v $$`
</div>

<div class="right5">
    <img src="../img/lec6/newton.jpg" width=451px height=239px  >
</div>

<span class="fragment">

- 如果$f$为严格凸二次函数，则牛顿方向$\Delta x_{nt}$配合步长1可一步到达最优解
- 步长恒为 1 (经典牛顿法)
</span>



##### 经典牛顿法的收敛性
---
若$\nabla^2 f(x^{\star})\succ0$，Hessian在$x^{\star}$邻域内Lipschitz连续，且初始点充分接近$x^{\star}$，则步长为1的牛顿法局部二次收敛：

$$
\Vert x^{(k+1)}-x^{\star}\Vert_2 \leq C\Vert x^{(k)}-x^{\star}\Vert_2^2, \qquad C>0 \quad (k\text{充分大})
$$

<div class="right5">
    <img src="../img/lec6/3.png" width=651px height=259px  >
</div>




##### 目录
---
- <p class="content"><h2>梯度下降法</h2></p>

- <p class="content"><h2>牛顿法</h2></p>

- <p class="content"><h4>次梯度法</h4></p>




##### 光滑
---

光滑
- $\Vert \nabla f(x) - \nabla f(y) \Vert_2 \leq M \Vert x-y\Vert_2$
- $f(y) \leq f(x) + \nabla f(x)^T (y-x) + \frac{M}{2}||y-x||_2^2$


非光滑
- $f$不一定是可微的
- $f$的梯度，即使存在，不一定满足光滑性



##### 常见的损失函数
---
<div class="right5">
    <img src="../img/lec6/20.png" style="float:right;position:absolute; top: 250px; right: 50px;" width=351px height=259px  >
</div>

- s = $y\cdot y'$

<span class="fragment">

- 0-1 loss: 当$s<0$, $f(s) = 1$，否则$f(s)=0$
- Hinge loss: $f(s) = \max(0, 1-s)$
- Squared loss: $f(s) = (s-1)^2$
- Exponential Loss: $f(s) = e^{-s}$
- Logistic Loss: $f(s) = \log(1+e^{-s})$
</span>



##### 机器学习
---
机器学习中常见的非光滑应用

- 损失函数： Hinge loss, perceptron loss, l1-loss, etc.
- 正则化: l1-norm, total variation, elastic net, etc.
- 激活函数: ReLU, Leaky ReLU, etc.
- 似然函数: Laplacian noise.

<div class="right5">
    <img src="../img/lec6/21.png" width=391px height=309px  >
</div>



##### 例： LASSO
---
Least Absolute Shrinkage and Selection Operator (LASSO)

$$ \min_{w\in \mathbb{R}^d} \frac{1}{n} \sum_{i=1}^n (y_i - w^Tx_i)^2 + \lambda \Vert w \Vert_1$$

其中，$\lambda\geq0$，$\Vert w \Vert_1 = \sum_{j=1}^d |w_j|$为L1正则项



##### 次梯度
---
`${f}_{0}\left( x\right)$` 为连续凸函数，可以不可微

若向量$g$对所有$y\in\text{dom} f$满足下式，则称$g$为$f$在$x$处的次梯度

<div style="font-size: 28px; margin: -10px  -30px 0;">

$$
f\left( y\right) \geq f\left( x\right) + {g}^{T}\left( {y - x}\right)
$$

</div>

<div class="right5">
    <img src="../img/lec6/4.png" width=401px height=209px  >
</div>



##### 次梯度法
---
$$
{x}^{k + 1} = {x}^{k} - {\alpha }^{k}{g}^{k}, \qquad g^k\in\partial f(x^k)
$$

对于无约束凸问题，若最优解存在、迭代点处次梯度有界，且$\alpha^k>0$、$\sum_k\alpha^k=\infty$、$\sum_k(\alpha^k)^2<\infty$，则次梯度法收敛到最优解。仅要求步长递减并不足够；函数值不必逐步下降，收敛通常较慢。



<div class="bottom30"></div>

# 谢 谢 ! ! 

