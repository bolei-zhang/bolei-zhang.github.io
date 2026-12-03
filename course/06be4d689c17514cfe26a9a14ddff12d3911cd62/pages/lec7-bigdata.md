<section data-state="no-toc-progress">
<div class="bottom20"></div>

<h1 class="no-toc-progress"> 最优化方法</h1>

<hr class="width50 center">

### 大数据环境下的优化算法

<div class="bottom6"></div>

<h4 class="no-toc-progress">张伯雷</h4>

#### 南京邮电大学 计算机学院 &nbsp;&nbsp;

#### _bolei.zhang@njupt.edu.cn_

#### [http://bolei-zhang.github.io/course/opt.html](http://bolei-zhang.github.io/course/opt.html)

</section>




##### 目录
---
- <p class="content"><h4>随机梯度下降法</h4></p>

- <p class="content"><h2>SGD的收敛性分析</h2></p>

- <p class="content"><h2>SGD的改进方法</h2></p>




##### 点击率预测（CTR Prediction）
---

在推荐系统或在线广告平台（如淘宝、YouTube、Google Ads）中，我们常常希望预测用户是否会点击某个广告。
这通常是一个二分类问题：

`$$y_i \in \{0, 1\}, x_i \in \mathbb{R}^d$$`

- $x_i$用户与广告的特征（如用户年龄、广告类型、展示位置、时间段等）
- $y_i=1$表示用户点击, $y_i=0$表示未点击



##### 模型选择
---

使用最简单的逻辑回归（Logistic Regression）模型

`$$p(y_i=1∣x_i;\theta)=\sigma(\theta^T x_i)=\frac{1}{1+e^{−\theta^Tx_i}}$$`

<span class="fragment">
    
其对数似然损失函数为：

`$$\mathcal{L}(\theta) = -\frac{1}{N} \sum_{i=1}^N [y_i \log(\sigma(\theta^T x_i))+ (1-y_i)\log(1-\sigma(\theta^T x_i))]$$`
</span>




##### 大规模数据下的梯度计算瓶颈
---

在广告平台的实际应用中，数据规模非常大，例如：

- 每天展示上亿条广告样本；
- 有上千万的活跃用户；
- 特征维度高（数百万维稀疏特征，来自用户ID、广告ID、上下文等）。

<span class="fragment">
    
每次迭代使用全量数据计算梯度：

`$$\nabla_{\theta} \mathcal{L}(\theta) = -\frac{1}{N} \sum_{i=1}^N \nabla_{\theta} \mathcal{l}_i(\theta)$$`
</span>

<span class="fragment">
    
即使一次梯度更新，也需要遍历数十亿条样本 

💥 计算与内存开销极大，一次更新耗时过长。
</span>



#####  随机梯度下降法 (Stochastic Descent Method)
---
SGD 用一种“近似”的方式解决了这一问题：

不再每次都计算全量梯度，而是从数据中随机*抽取一个样本*或*一个小批次（mini-batch）*，计算该样本的梯度：

<div style="font-size: 28px; margin: -10px  -30px 0;">

`$$\nabla_{\theta} \tilde{\mathcal{L}}(\theta) = \mathbb{E}_{\xi} [g(\theta, \xi)] = \frac{1}{K} \sum_{i=1}^K \nabla_{\theta} \mathcal{l}_i(\theta)$$`
</div>

<span class="fragment">
    
然后进行参数更新

<div style="font-size: 28px; margin: -10px  -30px 0;">

`$$ \theta^{(t+1)} = \theta^{(t)} -\alpha_t g(\theta^{(t)}, \xi^{(t)})$$`
</div>

\-- Robbins and Monro (1951)
</span>



#####  随机梯度下降法 (Stochastic Descent Method)
---

- 每次更新只需处理一个样本或一个小批量；
- 虽然每次更新的梯度带有噪声，但在期望意义下仍然是正确的方向；
- 能够在数据到达时在线学习（online learning）；
- 能轻松扩展到分布式系统中（多个worker异步更新参数）。



#####  对比
---
<div class="right10">
    <img src="../img/sgd/compare.jpg" width=1041px height=199px  >
</div>

<div class="right10">
    <img src="../img/sgd/sgd.jpg" width=341px height=259px  >
</div>



#####  收敛速度对比
---
<div class="right10">
    <img src="../img/sgd/sgd_converge1.jpg" width=541px height=419px  >
</div>



##### 目录
---
- <p class="content"><h2>随机梯度下降法</h2></p>

- <p class="content"><h4>SGD的收敛性分析</h4></p>

- <p class="content"><h2>SGD的改进方法</h2></p>



##### 随机梯度下降的形式
---
我们考虑目标函数：

`$$ \min_{x \in \mathbb{R}^d} f(x),$$`

<span class="fragment">
    
SGD 的更新公式为：
`$$
x_{k+1} = x_k - \alpha_k g(x_k; \xi_k),
$$`
其中随机变量 $\xi$ 表示样本或噪声来源，$g(x_k; \xi_k)$ 是随机梯度估计，满足
`$$
\mathbb{E}_{\xi}[g(x; \xi)] = \nabla f(x).
$$`
</span>



##### 基本假设
---

假设随机梯度满足以下有界二阶矩条件：
`$$
\mathbb{E}_\xi[\|g(x; \xi)\|^2] \le L_g^2 \|x - x^\ast\|^2 + B^2, \quad \forall x.
$$`

- $L_g$ 反映梯度的“平滑性”
- $B$ 表示噪声方差上界

<span class="fragment">

左边是“关于随机变量 ξ 的二阶矩（平方范数）期望”

右边由两项组成：

- `$L_g^2 \|x - x^\ast\|^2$`：一个随点$x$与真实解$x^*$距离平方增长的项（“信号放大项”）。$L_g$控制随偏离解时梯度二阶矩增长的速率。
- $B^2$：一个与$x$无关的常数，表示最低水平的噪声或方差常数（即无论$x$在哪儿，期望的平方范数都有一个上界$B^2$）。
    

</span>



##### 基本假设
---
`$$
\mathbb{E}_\xi[\|g(x; \xi)\|^2] \le L_g^2 \|x - x^\ast\|^2 + B^2, \quad \forall x.
$$`

不同情形：

- 若$B$很小，说明梯度估计在解附近可变动很小（低噪声）; $B=0$：无噪声但梯度线性依赖
- 若$L_g$很小，说明从任一点的随机梯度的幅值并不随点远近剧增（即“稳定”）; $L_g=0$：梯度有界但噪声存在（如逻辑回归）


梯度估计的二阶矩（平均能量）不会无限制地随$x$增大，而是由两部分决定：一部分随$x$离解越远而增大（可控），另一部分是恒定的噪声下限。



##### 基本递推关系
---

从更新式出发：
`$$
x_{k+1} = x_k - \alpha_k g(x_k; \xi_k),
$$`

<span class="fragment">
    
展开误差平方：
`$$
\|x_{k+1} - x^\ast\|^2 = \|x_k - x^\ast\|^2 - 2\alpha_k \langle g(x_k; \xi_k), x_k - x^\ast \rangle + \alpha_k^2 \|g(x_k; \xi_k)\|^2.
$$`
</span>

<span class="fragment">
    
取期望并利用条件期望：
`$$
a_{k+1} = \mathbb{E}[\|x_{k+1} - x^\ast\|^2] \le (1+\alpha_k^2 L_g^2)a_k - 2\alpha_k \mathbb{E}\langle \nabla f(x_k), x_k - x^\ast\rangle + \alpha_k^2 B^2.
$$`
该式是SGD收敛分析的核心递推关系。
</span>



##### 情形一：$L_g = 0$ （有噪声但无依赖）
---
此时递推式简化为：
`$$
a_{k+1} \le a_k - 2\alpha_k \mathbb{E}\langle\nabla f(x_k), x_k - x^\ast\rangle + \alpha_k^2 B^2.
$$`

<span class="fragment">
    
通过凸性可得：
`$$
\mathbb{E}[f(\bar{x}_T) - f(x^\ast)] \le \frac{\|x_0 - x^\ast\|^2 + B^2 \sum_{j=0}^{T}\alpha_j^2}{2\sum_{j=0}^{T}\alpha_j}.
$$`
</span>

<span class="fragment">
    
若使用常步长 $\alpha_k = \alpha$，则次线性收敛。：
`$$
\mathbb{E}[f(\bar{x}_T) - f(x^\ast)] = O\!\left(\frac{1}{\sqrt{T}}\right),
$$`
</span>



##### 情形二：$B=0$ （无噪声强凸）
---
当目标函数 $f$ 是强凸（强凸系数为$m$）的，且梯度估计无噪声时：
`$$
a_{k+1} \le (1 - 2m\alpha_k + L_g^2 \alpha_k^2) a_k.
$$`
若使用常步长 $\alpha_k = \alpha$，且 $0 < \alpha < \frac{2m}{L_g^2}$，则线性收敛：
`$$
a_k \le \left(1 - \frac{m^2}{L_g^2}\right)^k a_0.
$$`
因此：
`$$
\mathbb{E}\|x_k - x^\ast\|^2 = O\!\left(\left(1 - \frac{m^2}{L_g^2}\right)^k\right).
$$`



##### 情形三：$B,L_g$ 均非零（一般情况）
---
一般递推式：
`$$
a_{k+1} \le (1 - 2m\alpha_k + L_g^2\alpha_k^2)a_k + \alpha_k^2 B^2.
$$`
若采用常步长 $\alpha_k = \frac{\gamma}{k_0+k}$，则：
`$$
a_k \le (1 - 2m\alpha + L_g^2\alpha^2)^k a_0 + \frac{\alpha B^2}{2mK - \alpha L_g^2}.
$$`
解释：

- 迭代首先快速收敛；
- 然后进入半径为 $\displaystyle \frac{\alpha B^2}{2m - \alpha L_g^2}$ 的“稳态噪声球”。



##### 收敛性质总结
---
<div class="right10">
    <img src="../img/sgd/sgd_converge.jpg" width=841px height=239px  >
</div>



##### 步长的选择
---
- 小步长 $\alpha_k$ 保证稳定，但收敛慢；
- 大步长加上噪声会导致震荡；
- 践中常用：
    `$$
    \alpha_k = \frac{\alpha_0}{(1 + \beta k)},
    $$`
- 理论收敛率往往为 $O(1/k)$，但SGD的噪声有助于跳出鞍点，在深度学习中表现优异。




##### batch size的选择
---
梯度的估计：

`$$\frac{1}{K} \sum_{i=1}^K \nabla_{\theta} f(x) $$`

| batch size | 梯度估计方差 | 计算效率 | 收敛步数 | 收敛稳定性 |
|------|------|------|------|------|
| 小 | 高噪声 | 每步快  |步数多|抖动大|
| 大 | 低噪声 | 每步慢 |步数多|稳定平滑|



##### 梯度方差与 batch size 的关系
---
若每个样本梯度独立同分布，方差为$\sigma^2$

则 mini-batch 平均梯度的方差为：$\frac{\sigma^2}{K}$

<span class="fragment">
    
batch size 增大 `$\rightarrow$` 方差按 $1/K$ 衰减 `$\rightarrow$` SGD 更接近确定性梯度下降。
</span>



##### 梯度方差与 batch size 的关系
---

在收敛速率随 batch 增加的收益逐渐减弱前，会出现一个“临界点”$K_{crit}$

`$$K_{crit} \approx \frac{\sigma^2 }{||\nabla f(x)||^2}$$`

<span class="fragment">
    
- 小于$K_{crit}$：增大 batch 有利
- 大于$K_{crit}$: 边际收益迅速下降
</span>



##### 实践经验
---
🚀 1. 小模型/传统ML

- 典型 batch size：32～512；
- 较小 batch 有助于引入“噪声正则化”；
- 对泛化性能（test accuracy）更有利；
- 对内存要求低，可快速迭代。

🧱 2. 大模型（如GPT、ViT、ResNet 训练）

- 实践中 batch size 通常可达 4k~64k，甚至更高。
- 大模型训练在 GPU/TPU 集群上进行，使用更大 batch 可以让设备饱和工作；通常采用“数据并行”策略（每卡一个 mini-batch，梯度聚合），大 batch 可显著提升吞吐。
- 当 batch 翻倍时，学习率也可以近似翻倍。这让大 batch 在初期仍能快速下降，稳定训练。
- 在大模型高维非凸优化中，大 batch 更稳定；




##### 目录
---
- <p class="content"><h2>随机梯度下降法</h2></p>

- <p class="content"><h2>SGD的收敛性分析</h2></p>

- <p class="content"><h4>SGD的改进方法</h4></p>




##### 动量方法 (Momentum)
---
- 传统的梯度法在问题比较病态时收敛速度非常慢，随机梯度下降法也有类似的问题
- Momentum方法在处理高曲率或是带噪声的梯度上非常有效

<span class="fragment">

<div style="font-size: 36px; margin: -10px  -10px 0;">
    
$$
{v}^{k + 1} = \mu_{k}{v}^{k} - \alpha_{k} \nabla {f}_{s_k} ( x^k )
$$

$$
{x}^{k + 1} = {x}^{k} + {v}^{k + 1}.
$$
</div>

- 在计算当前点的随机梯度 `$\nabla {f}_{{s}_{k}}\left( {x}_{k}\right)$` 后,将其和上一步更新方向 `${v}_{k}$` 做线性组合来得到新的更新方向 `${v}_{k + 1}$`
- 由动量方法迭代格式立即得出当$\mu_k = 0$时该方法退化成随机梯度下降法．在动量方法中，参数$\mu_k$ 的范围是$[0,1)$，通常取$\mu_k \geq 0.5$，其含义为迭代点带有较大惯性，每次迭代会在原始迭代方
</span>




##### 动量方法 (Momentum)
---
- 在算法迭代时一定程度上保留之前更新的方向, 同时利用当前计算的梯度调整最终的更新方向
- Momentum可以在一定程度上增加稳定性，从而学习得更快，并且还有一定摆脱局部最优解的能力
- 在普通的梯度法中, 每一步迭代只用到了当前点的梯度估计, 动量方法的更新方向还使用了之前的梯度信息。当许多连续的梯度指向相同的方向时, 步长就会很大
  
<div class="right10">
    <img src="../img/lec6/5.png" width=501px height=219px  >
</div>



##### Nesterov方法
---

$$
{y}^{k + 1} = {x}^{k} + \mu_{k} ( {{x}^{k} - {x}^{k - 1}})
$$
$$
{x}^{k + 1} = {y}^{k + 1} - \alpha_k \nabla {f}_{s_k} (y^{k + 1})
$$

- 其中, $\mu_k = \frac{k-1}{k+2}$, 步长$\alpha_k$是一个固定值或者由线搜索确定

<span class="fragment">
    
- Nesterov先对点施加速度的作用, 再求梯度, 可以理解为对标准动量方法做了一个校正.
- Momentum先求梯度, 再对点施加速度的作用
</span>




##### AdaGrad算法 (Adaptive subgradient methods)
---
- 在一般的随机梯度法中，调参是一个很大的难点，参数设置的好坏对算法的性能有显著的影响
- 对大部分问题而言，梯度的每个分量收敛到零的速度是不同的. 传统梯度算法只有一个统一的步长 `${\alpha }_{k}$` 来调节每一步迭代,它没有针对每一个分量考虑
- 当梯度的某个分量较大时，可以推断出在该方向上函数变化比较剧烈，此时应该用小步长；当梯度的某个分量较小时，在该方向上函数比较平缓，此时应该用大步长



##### AdaGrad算法 (Adaptive subgradient methods)
---

<div style="font-size: 32px; margin: -20px  -10px -10px 0;">
    
`$$
\begin{aligned}
{x}^{k + 1} &= {x}^{k} - \frac{\alpha }{\sqrt{{G}^{k} + \varepsilon {\mathbf{1}}_{n}}} \odot {g}^{k},\\
{G}^{k + 1} &= {G}^{k} + {g}^{k + 1} \odot {g}^{k + 1},\\
G^k &= \sum_{i=1}^k g^i \odot g^i
\end{aligned}$$`
</div>
    
- 其中，`${g}_{k} = \nabla {f}_{{s}_{k}}\left( {x}_{k}\right)$`, $\alpha$为初始步长

<span class="fragment">
    
- $G^k$ 的每个分量表示在迭代过程中，梯度在该分量处的累积平方和. 当梯度的某个分量较大时, 可以推断出在该方向上函数变化比较剧烈, 此时应该用小步长
- 当梯度的某个分量较小时, 在该方向上函数比较平缓, 此时应该用大步长.
- 当 `${G}_{k}$` 的某分量较大时,该分量变化比较剧烈,因此应采用小步长,反之亦然
</span>




##### RMSProp (root mean square propagation)
---
- AdaGrad 会累加之前所有的梯度分量平方，这就导致步长是单调递减的，因此在训练后期步长会非常小，同时这样做也加大了计算的开销
- RMSProp 提出只需使用离当前迭代点比较近的项，同时引入衰减参数$\rho$．具体地，令

<div style="font-size: 32px; margin: -20px  -10px -10px 0;">
    
$$M^{k+1} = \rho M^k +(1- \rho) g^{k+1}\odot g^{k+1}$$
</div>

<span class="fragment">
    
- 再对其每个分量分别求根，就得到均方根(root mean square)

<div style="font-size: 32px; margin: -20px  -10px -10px 0;">
    
$$R^k = \sqrt{M^k +\epsilon I}$$
</div>
</span>
<span class="fragment">
    
- 最后将均方根的倒数作为每个分量步长的修正，得到RMSProp 迭代格式

<div style="font-size: 32px; margin: -20px  -10px -10px 0;">
    
$$
{x}^{k + 1} = {x}^{k} -\frac{\alpha}{R^k} \odot g^{k}
$$
</div>

- 一般取$\rho= 0.9, \alpha= 0.001$, 可以看到RMSProp 和AdaGrad 的唯一区别是将$G_k$ 替换成了$M_k$
</span>




##### Adam (Adaptive moment estimation)
---
- 利用梯度的一阶矩估计和二阶矩估计动态调整每个参数步长
- 虽然RMSProp也采用了二阶矩估计，但是缺少修正因子，所以它在训练初期可能有比较大的偏差. Adam 的优点主要在于经过偏差修正后，每一次迭代的步长都有一个确定范围，使得参数比较平稳
- 在Adam 中不直接使用随机梯度作为基础的更新方向，而是选择了一个动量项进行更新：

<div style="font-size: 32px; margin: -20px  -10px -10px 0;">
    
$$
S^k = \rho_1 S^{k-1} + (1-\rho_1) g^k
$$
$$M^{k} = \rho_2 M^{k-1} +(1- \rho_2) g^{k}\odot g^{k}$$
</div>





##### Adam (Adaptive moment estimation)
---
- 由于$S_k$ 和$M_k$ 本身带有偏差，Adam 不直接使用这两个量更新，而是在更新前先对其进行修正

$$\hat{S}^k = \frac{S^k}{1-\rho_1^k}, \hat{M}^k = \frac{M^k}{1-\rho_2^k}$$

- Adam 最终使用修正后的一阶矩和二阶矩进行迭代点的更新

$$x^{k+1} = x^k -\frac{\alpha}{\sqrt{\hat{M}^k+\epsilon I}} \odot \hat{S}^k$$



##### Adam (Adaptive moment estimation)
---
<div class="right10">
    <img src="../img/lec6/23.png" width=701px height=519px  >
</div>



##### 不同算法的对比
---
<div class="right10">
    <img src="../img/lec6/26.gif" width=701px height=519px  >
</div>



##### 不同算法逃离鞍点的对比
---
<div class="right10">
    <img src="../img/lec6/28.gif" width=701px height=519px  >
</div>



##### 如何选择$^{[1]}$
---
<div style="font-size: 33px; margin: -10px  -10px -10px 0;">
    
1. 优先考虑SGD+Nesterov Momentum或者Adam.（Standford 231n : The two recommended updates to use are either SGD+Nesterov Momentum or Adam）
2. 选择你熟悉的算法——这样你可以更加熟练地利用你的经验进行调参。
3. 充分了解你的数据——如果是非常稀疏的，优先考虑自适应学习率算法。
4. 根据你的需求来选择——在模型设计实验过程中，要快速验证新模型的效果，可以先用Adam进行快速实验优化；在模型上线或者结果发布前，可以用精调的SGD进行模型的极致优化。
4. 先用小数据集进行实验。，随机梯度下降算法的收敛速度和数据集的大小的关系不大。因此可以先用一个具有代表性的小数据集进行实验，并通过参数搜索来寻找最优的训练参数。
5. 考虑不同算法的组合。先用Adam进行快速下降，而后再换到SGD进行充分的调优。
6. 数据集一定要充分的打散（shuffle）。这样在使用自适应学习率算法的时候，可以避免某些特征集中出现，而导致的有时学习过度、有时学习不足，使得下降方向出现偏差的问题。
7. 训练过程中持续监控训练数据和验证数据上的目标函数值以及精度或者AUC等指标的变化情况。对训练数据的监控是要保证模型进行了充分的训练——下降方向正确，且学习率足够高；对验证数据的监控是为了避免出现过拟合。
制定一个合适的学习率衰减策略。可以使用定期衰减策略，比如每过多少个epoch就衰减一次；或者利用精度或者AUC等性能指标来监控，当测试集上的指标不变或者下跌时，就降低学习率。

</div>

<div style="font-size: 26px; margin: 30px  -10px -10px 0;">
    
[1] https://zhuanlan.zhihu.com/p/32338983
</div>






<div class="bottom30"></div>

# 谢 谢 ! !
