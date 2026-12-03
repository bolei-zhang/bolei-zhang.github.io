<section data-state="no-toc-progress">
<div class="bottom20"></div>

<h1 class="no-toc-progress">大模型优化</h1>

<hr class="width50 center">

### 从预训练到可验证奖励强化学习

<div class="bottom6"></div>

<h4 class="no-toc-progress">张伯雷</h4>

#### 南京邮电大学 计算机学院 &nbsp;&nbsp;

#### _bolei.zhang@njupt.edu.cn_

#### [http://bolei-zhang.github.io/course/opt.html](http://bolei-zhang.github.io/course/opt.html)
</section>



##### 从优化视角研究大模型
---

大语言模型的训练与使用包含多层次优化问题：

- **参数优化**：在海量文本上最小化下一 Token 的预测损失
- **资源分配**：在计算预算约束下选择模型规模与训练数据量
- **行为优化**：通过监督微调，使模型从“会续写”变为“会回答”
- **策略优化**：利用可验证奖励，直接提高数学、代码等任务的正确率

<div class="fragment">

<font color="SteelBlue">核心问题：目标函数如何构造？梯度如何估计？计算资源如何分配？</font>

</div>



##### 大模型训练的优化全景
---

<p style="font-size: 30px; text-align: center; margin: 25px 0;">
文本数据 → 预训练 → 监督微调（SFT）→ 奖励优化（RLHF / RLVR）
</p>

- **预训练**：优化无条件序列似然，获得通用知识与生成能力
- **Scaling Law**：研究损失随参数量、数据量和计算量的变化规律
- **SFT**：优化以指令为条件的回答似然，模仿高质量示范
- **RLHF / RLVR**：优化偏好奖励或可验证奖励，直接改善输出质量

<div class="fragment">

本讲主线：**优化对象 → 预训练目标 → 计算分配 → 条件似然 → 策略梯度**

</div>



##### Token：文本切分后的基本单位
---

**分词器（Tokenizer）**把文本切成一串 Token。一个 Token 可以对应整个词、词的一部分、一个或多个汉字，也可以包含空格或标点。

| 原始文本 | 可能的 Token 切分 |
| --- | --- |
| `I am learning!` | `["I", " am", " learn", "ing", "!"]` |
| `我爱学习！` | `["我", "爱", "学习", "！"]` |

这里的切分用于示意。同一段文本换用不同的分词器，切分方式和 Token 数量都可能变化。



##### 从文本到 Token ID
---

- **词表**记录模型支持的 Token，每个 Token 对应一个固定的整数编号。
- **编码**时，分词器先切分文本，再查词表得到 ID 序列。例如：

<p style="text-align: center;">
<code>我爱学习！</code> → <code>["我", "爱", "学习", "！"]</code> → <code>[12, 35, 86, 9]</code>（示意编号）
</p>

- **生成**时，模型根据已有的 Token ID，在词表上预测下一个 Token 的概率分布。生成的 ID 序列再由分词器解码成文本。



##### 语言建模：把文本生成写成概率模型
---

将文本表示为 Token 序列 `$x=(x_1,x_2,\ldots,x_T)$`，利用概率链式法则：

`$$p_\theta(x)=\prod_{t=1}^{T}p_\theta(x_t\mid x_{<t})$$`

- `$x_{<t}=(x_1,\ldots,x_{t-1})$`：当前 Token 之前的上下文
- `$p_\theta(\cdot\mid x_{<t})$`：模型在词表上输出的条件概率分布
- 每生成一个 Token，就把它加入上下文，继续预测下一个 Token

<div class="fragment">

<font color="SteelBlue">Transformer 为条件概率分布提供参数化，训练则调整参数 `$\theta$`。</font>

</div>



##### 从 Token 到向量
---

- **Token Embedding**：将离散 Token `$x_t$` 映射为向量 `$e_{x_t}\in\mathbb R^d$`
- **位置信息**：自注意力本身不包含顺序，必须额外注入位置信息
- 初始表示可写为

`$$h_t^{(0)}=e_{x_t}+p_t$$`

其中 `$p_t$` 表示位置编码；现代大模型也常使用 **RoPE**：

- 对 Query 和 Key 按位置进行旋转变换
- 使注意力内积能够感知 Token 间的相对位置

<font color="SteelBlue">表示方式会影响优化性质、上下文泛化和计算效率。</font>



##### Self-Attention：上下文相关的加权求和
---

对输入表示 `$H\in\mathbb R^{T\times d}$`，计算

`$$Q=HW_Q,\qquad K=HW_K,\qquad V=HW_V$$`

`$$\operatorname{Attention}(Q,K,V)=\operatorname{softmax}\!\left(\frac{QK^T}{\sqrt{d_k}}\right)V$$`

- `$QK^T$`：任意两个 Token 之间的相关性分数
- 除以 `$\sqrt{d_k}$`：避免内积过大导致 softmax 饱和、梯度过小
- softmax 得到权重，再对 Value 向量加权求和

<div class="fragment">

注意力中的矩阵运算可微，因此参数可通过梯度方法端到端优化。

</div>



##### 因果掩码与多头注意力
---

**因果掩码（Causal Mask）**

`$$\operatorname{Attention}(Q,K,V)=\operatorname{softmax}\!\left(\frac{QK^T+M}{\sqrt{d_k}}\right)V,\qquad M_{ij}=\begin{cases}0,&j\le i\\-\infty,&j>i\end{cases}$$`

保证位置 `$i$` 不能看到未来 Token，与自回归分解一致。

**多头注意力（Multi-Head Attention）**

- 在不同子空间学习不同类型的依赖关系，再拼接并线性变换
- 注意力分数需要 `$O(T^2)$` 的 pairwise 计算与存储
- 长上下文训练因此面临显著的计算和显存压力



##### Transformer Block 的完整结构
---

现代 Decoder-only 模型通常采用 **Pre-Norm** 结构：

`$$\begin{aligned}
U&=H+\operatorname{MHA}(\operatorname{RMSNorm}(H)),\\
H'&=U+\operatorname{FFN}(\operatorname{RMSNorm}(U)).
\end{aligned}$$`

- **残差连接**：为深层网络提供直接的梯度传播路径
- **RMSNorm**：稳定各层激活的尺度，改善训练稳定性
- **FFN**：对每个位置独立进行非线性变换，常使用 SwiGLU

<div class="fragment">

多个 Block 堆叠后，模型同时具备上下文交互与非线性表示能力。

</div>



##### Decoder-only 大模型的前向过程
---

<p style="font-size: 29px; text-align: center; margin: 25px 0;">
Token → Embedding → `$L$` 个 Transformer Block → 归一化 → 词表 Logits → Softmax
</p>

`$$z_t=W_{\mathrm{out}}h_t^{(L)},\qquad p_\theta(x_{t+1}=v\mid x_{\le t})=\frac{\exp(z_{t,v})}{\sum_u\exp(z_{t,u})}$$`

主要可学习参数来自：

- Token 与输出 Embedding
- 各层 Attention 的 `$W_Q,W_K,W_V,W_O$`
- 各层 FFN 的投影矩阵

<font color="SteelBlue">架构决定假设空间，也决定每次梯度计算的成本。</font>



##### 架构演进：围绕计算与优化做权衡
---

- **GQA / MQA**：让多个 Query 头共享 Key、Value，减少推理时的 KV Cache
- **MoE（混合专家）**：每个 Token 只激活部分专家，用稀疏计算扩大参数量
- **长上下文机制**：滑动窗口、稀疏注意力等降低二次复杂度，但会改变信息交互范围
- **归一化与激活函数改进**：提高深层、大规模训练的稳定性

<div class="fragment">

这些设计是在<font color="SteelBlue">模型能力、训练稳定性、计算量、显存与推理延迟之间权衡。</font>

</div>



##### 参数量、计算量与显存
---

描述训练规模的三个变量：

- `$N$`：模型参数量，通常统计非 Embedding 参数
- `$D$`：训练 Token 总数
- `$C$`：训练计算量，通常以 FLOPs 衡量

对标准稠密 Transformer，参数量近似随“层数 × 隐藏维数平方”增长：

`$$N\approx 12Ld^2$$`

训练时还需保存参数、梯度、优化器状态和中间激活：

- Adam 类优化器的显存开销通常显著高于仅保存模型参数
- 混合精度、梯度检查点和并行策略可降低成本，但不改变优化目标



##### 预训练目标：下一 Token 的负对数似然
---

给定训练语料 `$\mathcal D$`，最小化平均交叉熵：

`$$\min_\theta\ \mathcal L_{\mathrm{pre}}(\theta)=-\mathbb E_{x\sim\mathcal D}\left[\frac1T\sum_{t=1}^{T}\log p_\theta(x_t\mid x_{<t})\right]$$`

等价于最大化训练文本的对数似然：

`$$\max_\theta\ \mathbb E_{x\sim\mathcal D}[\log p_\theta(x)]$$`

- 对每个位置计算词表上的交叉熵，再求平均
- 反向传播同时更新 Embedding、Attention 和 FFN 等全部参数
- 困惑度 `$\operatorname{PPL}=\exp(\mathcal L)$`，越低表示预测越确定



##### 如何求解：小批量随机梯度与 AdamW
---

每次只采样一个 mini-batch `$\mathcal B_k$`，用随机梯度代替全数据梯度：

`$$\theta_{k+1}=\theta_k-\eta_k\,\widehat{\nabla\mathcal L}_{\mathcal B_k}(\theta_k)$$`

**AdamW** 沿用第 7 讲 Adam 的自适应更新，并加入权重衰减：

- 一阶矩估计 `$S^k$`：类似 Momentum，平滑梯度方向
- 二阶矩估计 `$M^k$`：按坐标自适应调整步长
- **权重衰减**：每步将需要衰减的参数向零收缩

<div class="fragment">

学习率 warmup、衰减和梯度裁剪也是大规模训练稳定性的关键。

</div>



##### 从 Adam 到 AdamW：解耦权重衰减
---

用 mini-batch 的梯度计算经偏差修正的 `$\hat S^k$` 和 `$\hat M^k$`，把 Adam 的自适应更新方向记作 `$d_k$`。

`$$\begin{aligned}
\mathrm{Adam}:\quad &\theta_{k+1}=\theta_k-\eta_k d_k,\\
\mathrm{AdamW}:\quad &\theta_{k+1}=(1-\eta_k\lambda)\theta_k-\eta_k d_k.
\end{aligned}$$`

- `$\lambda$` 是权重衰减系数。令 `$\lambda=0$`，AdamW 就退化为 Adam。
- **把 `$L_2$` 正则项加进 Adam**：梯度变为 `$g_k+\lambda\theta_k$`，这一项会参与两种矩估计。
- **AdamW 的解耦**：矩估计只用数据损失的梯度 `$g_k$`。权重衰减单独作用在参数上，不受逐坐标自适应缩放的影响。



##### 大模型参数优化为什么困难？
---

- **非凸**：局部最优、鞍点和不同参数化导致理论分析困难
- **随机性**：mini-batch 梯度有噪声，数据顺序也会影响训练
- **病态曲率**：不同参数方向的合适步长差异很大
- **规模化不稳定**：激活异常、Loss Spike、梯度爆炸会被规模放大
- **目标不完全一致**：预训练 Loss 降低，不代表每项下游能力都同步提高

<div class="fragment">

实践中依赖初始化、归一化、AdamW、学习率调度与数值精度共同保证可优化性。

</div>



##### 从单次训练到资源分配：三个规模变量
---

固定计算预算 `$C_{\max}$`，需要同时选择：

- 模型参数量 `$N$`
- 训练 Token 数 `$D$`
- 相应的 Batch、训练步数与计算配置

可以写成资源约束优化问题：

`$$\min_{N,D}\quad L(N,D),\qquad \text{s.t.}\quad C(N,D)\le C_{\max}$$`

<div class="fragment">

<font color="SteelBlue">关键不是“能不能把模型变大”，而是“同样的计算花在哪里最有效”。</font>

</div>



##### Scaling Law：损失随规模呈幂律下降
---

在控制其他因素时，模型规模或数据规模增大，验证损失常近似满足幂律：

`$$L(N)\approx L_\infty+aN^{-\alpha},\qquad L(D)\approx L_\infty+bD^{-\beta}$$`

- 在双对数坐标中，幂律项近似表现为直线
- `$\alpha,\beta>0$` 控制收益下降的速度
- `$L_\infty$` 表示不可约损失，规模扩大不可能让损失无限下降

<div class="fragment">

Scaling Law 是基于实验的**经验规律**，不是对所有模型和数据都成立的数学定理。

</div>



##### 模型规模与数据规模的联合经验公式
---

Chinchilla 等工作使用联合形式拟合预训练损失：

`$$L(N,D)\approx E+\frac{A}{N^\alpha}+\frac{B}{D^\beta}$$`

- `$E$`：文本生成本身的不可约损失
- `$A/N^\alpha$`：有限模型容量带来的损失
- `$B/D^\beta$`：有限训练数据带来的损失
- `$A,B,\alpha,\beta$`：通过多组训练实验拟合得到

<div class="fragment">

该形式把“增大模型”和“增加数据”放在同一个可优化的目标函数中。

</div>



##### 计算约束：为什么常用 $C\approx 6ND$？
---

对稠密 Transformer，矩阵乘法近似主导计算：

- 前向传播：每个 Token、每个参数约需 2 FLOPs（一次乘法、一次加法）
- 反向传播：计算激活梯度与参数梯度，通常约为前向的 2 倍

因此完整训练一步近似为

`$$C_{\mathrm{forward}}\approx2ND,\qquad C_{\mathrm{backward}}\approx4ND,\qquad C\approx6ND$$`

这是便于资源估算的近似：会受序列长度、注意力计算、重计算和具体实现影响。




##### 固定预算下如何分配 $N$ 和 $D$？
---

在 `$C\approx kND$` 约束下，最小化 `$L(N,D)=E+AN^{-\alpha}+BD^{-\beta}$`。

对约束取对数，并在最优解处使用一阶条件，可得

<div style="font-size: 35px; text-align: center; margin: -10px 0 -10px 0;">
    
`$$\alpha AN^{-\alpha}=\beta BD^{-\beta}$$`
</div>

进一步得到最优规模随计算预算的增长关系：

<div style="font-size: 35px; text-align: center; margin: -10px 0 -10px 0;">
    
`$$N^*\propto C^{\frac{\beta}{\alpha+\beta}},\qquad D^*\propto C^{\frac{\alpha}{\alpha+\beta}}$$`
</div>

- 指数决定新增计算应更多投向模型还是数据
- “每个参数约 20 个 Token”只是特定实验设置下的近似经验，不是普适常数



##### Chinchilla 实验一：损失下包络
---

<figure style="margin: 16px auto; text-align: center;">
  <img src="../img/chinchilla-1.png" style="display: block; width: 100%; max-width: 100%; margin: 0 auto;" alt="左图是不同模型的训练损失曲线及其下包络，中图和右图分别拟合最优参数量和最优 Token 数随计算预算的变化。">
  <figcaption style="font-size: 0.58em;"><a href="https://arxiv.org/pdf/2203.15556#page=5">Hoffmann 等（2022），图 2</a></figcaption>
</figure>

- **左图**：在每个 FLOPs 预算下，取所有训练曲线中损失最低的点，连成下包络。
- **中图和右图**：用这些最低点对应的参数量与 Token 数拟合幂律。在 Gopher 的训练预算处，估计约为 **67B 参数、1.5T Token**。



##### Chinchilla 实验二：固定计算预算
---

<figure style="margin: 16px auto; text-align: center;">
  <img src="../img/chinchilla-2.png" style="display: block; width: 100%; max-width: 100%; margin: 0 auto;" alt="左图是不同固定计算预算下，训练损失随参数量变化的曲线；中图和右图用各曲线的最低点拟合最优参数量和 Token 数。">
  <figcaption style="font-size: 0.58em;"><a href="https://arxiv.org/pdf/2203.15556#page=6">Hoffmann 等（2022），图 3</a></figcaption>
</figure>

- **左图**：每条曲线固定一个 FLOPs 预算。增大模型时相应减少训练 Token 数，曲线谷底对应最低损失。
- **中图和右图**：用各预算的谷底拟合最优规模。在 Gopher 的训练预算处，估计约为 **63B 参数、1.4T Token**。



##### Scaling Law 的边界与优化启示
---

- **数据质量与配比**：幂律系数依赖数据分布，不能脱离语料讨论最优规模
- **重复数据与数据上限**：高质量 Token 有限时，简单增加 `$D$` 的收益会改变
- **训练最优 ≠ 推理最优**：推理预算高时，较小模型、更多训练可能更划算
- **外推风险**：拟合区间之外的预测需要新的实验验证
- **下游能力不一定平滑**：平均 Loss 的幂律不保证具体任务能力同样平滑

<font color="SteelBlue">启示：用经验模型辅助资源决策，而不是用单一规则替代实验。</font>



##### 为什么预训练模型还需要后训练？
---

预训练优化的是文本续写概率：

`$$\min_\theta\ \mathbb E_{x\sim\mathcal D_{\mathrm{web}}}[-\log p_\theta(x)]$$`

但用户需要的是：

- 理解并遵循指令，而不是续写新的指令
- 给出有用、可靠、格式合适的回答
- 在数学、代码等任务中提高最终答案的正确率

<div class="fragment">

<font color="SteelBlue">后训练改变的是数据分布和监督信号，使优化目标更接近实际使用目标。</font>

</div>



##### SFT 数据与优化变量
---

监督微调（Supervised Fine-Tuning）使用示范数据

`$$\mathcal D_{\mathrm{SFT}}=\{(x^{(i)},y^{(i)})\}_{i=1}^{n}$$`

- `$x^{(i)}$`：指令、问题或对话上下文
- `$y^{(i)}$`：人工或高质量模型生成的理想回答
- 通常从预训练模型初始化，而非随机初始化

两种优化方式：

- **全参数微调**：更新全部参数，表达能力充分但成本较高
- **LoRA 等参数高效微调**：固定原参数，只优化低秩增量，降低训练与存储成本



##### SFT 的目标函数：条件最大似然
---

最小化回答部分的条件负对数似然：

`$$\min_\theta\ \mathcal L_{\mathrm{SFT}}(\theta)=-\mathbb E_{(x,y)\sim\mathcal D_{\mathrm{SFT}}}\left[\sum_{t=1}^{|y|}m_t\log p_\theta(y_t\mid x,y_{<t})\right]$$`

- `$m_t\in\{0,1\}$` 是 Loss Mask，通常只对回答 Token 取 1
- 提示词用于提供条件，不要求模型学习“生成用户问题”
- 本质仍是最大似然估计，但数据从普通文本变为指令—回答对

<div class="fragment">

优化器仍可使用 AdamW，改变的是**目标分布、初始化和训练规模**。

</div>



##### SFT 与预训练
---

<div class="fullborder">

| 对比维度 | 预训练 | SFT |
|---|---|---|
| 数据 | 大规模通用文本 | 小规模高质量指令—回答 |
| 目标 | 下一 Token 似然 | 回答 Token 的条件似然 |
| 初始化 | 随机或已有检查点 | 预训练模型 |
| 主要作用 | 获得知识与通用表示 | 学习任务格式与回答行为 |

</div>

SFT 通常使用更小学习率和更少训练步数：

- 保留预训练获得的通用能力
- 减轻对少量示范数据的过拟合与灾难性遗忘



##### 从模仿学习理解 SFT
---

把语言模型看作策略 `$\pi_\theta(y_t\mid x,y_{<t})$`，专家提供示范轨迹。

SFT 等价于对专家回答进行行为克隆：

`$$\min_\theta\ \mathbb E_{(x,y)\sim\mathcal D_{\mathrm{expert}}}\left[-\log\pi_\theta(y\mid x)\right]$$`

它优化的是“在专家上下文中模仿专家下一步”，而不是最终任务奖励：

- 示范回答可能包含多种风格，模型学习其条件分布
- 训练时看到专家前缀，生成时却看到自己的历史输出
- 因此会产生训练与生成分布不一致的问题



##### SFT 的局限
---

- **数据覆盖有限**：未见过的问题和状态难以仅靠模仿解决
- **分布偏移**：生成错误会进入后续上下文，并可能逐步累积
- **质量受示范限制**：模仿高质量回答，不等于显式优化答案正确性
- **目标间接**：Token 级似然与“回答是否有用、代码是否通过测试”并不完全一致

<div class="fragment">

<font color="SteelBlue">如果最终答案可以自动验证，能否绕过人工示范，直接优化正确率？</font>

</div>



##### 从 SFT 到奖励优化：RLHF 与 RLVR
---

两类方法都把模型作为策略，通过采样和奖励信号更新参数：

- **RLHF**：从人类偏好比较中学习奖励模型 `$r_\phi(x,y)$`，再优化该奖励
- **RLVR**：使用可自动验证的规则或程序计算奖励 `$r(x,y)$`

`$$\max_\theta\ \mathbb E_{x\sim\mathcal D,\,y\sim\pi_\theta(\cdot\mid x)}[r(x,y)]$$`

共同点：监督信号作用于**完整输出**，而非只监督每个专家 Token。

主要区别：RLVR 的奖励通常更客观、便宜，但只适用于能够可靠验证的任务。



##### 什么是可验证奖励？
---

**RLVR：Reinforcement Learning with Verifiable Rewards**

- **数学**：最终数值或表达式是否与标准答案等价
- **代码**：生成程序是否通过编译和单元测试
- **逻辑与形式化任务**：证明是否通过检查器，约束是否全部满足

奖励可以非常简单：

`$$r(x,y)=\mathbb{1}[\operatorname{verify}(x,y)=1]$$`

优点：无需为每个 Token 标注，能够直接优化最终正确性。

挑战：奖励常是**终端、稀疏、二值**的，错误验证规则还可能被模型利用。



##### 把语言模型写成策略：Token 级 MDP
---

- **状态** `$s_t=(x,y_{<t})$`：提示词与已经生成的 Token
- **动作** `$a_t=y_t$`：从词表中选择下一个 Token
- **策略** `$\pi_\theta(a_t\mid s_t)$`：语言模型输出的条件概率
- **轨迹** `$y=(y_1,\ldots,y_T)$`：完整回答
- **奖励** `$r(x,y)$`：回答结束后由验证器计算，常取折扣因子 `$\gamma=1$`

轨迹概率为

`$$\pi_\theta(y\mid x)=\prod_{t=1}^{T}\pi_\theta(y_t\mid x,y_{<t})$$`

<font color="SteelBlue">生成回答就是采样轨迹，RLVR 就是提高高奖励轨迹的概率。</font>



##### RLVR 的优化目标
---

常用目标是在期望奖励之外加入相对参考模型的 KL 正则：

`$$\max_\theta\ J(\theta)=\mathbb E_{x\sim\mathcal D}\!\left[\mathbb E_{y\sim\pi_\theta}[r(x,y)]-\beta D_{\mathrm{KL}}(\pi_\theta(\cdot\mid x)\Vert\pi_{\mathrm{ref}}(\cdot\mid x))\right]$$`

- 参考模型通常取 SFT 模型，训练初期 `$\pi_\theta=\pi_{\mathrm{ref}}$`
- `$\beta$` 较大：更新保守、行为稳定，但奖励提升可能较慢
- `$\beta$` 较小：优化自由度高，但容易偏离语言能力或利用奖励漏洞

奖励通过离散采样获得，不能直接对 `$r(x,y)$` 做普通反向传播。



##### GRPO：用组内相对表现构造优势
---

对每个提示词 `$x$`，从旧策略采样 `$G$` 个回答 `$\{y_i\}_{i=1}^{G}$`，得到奖励 `$\{r_i\}_{i=1}^{G}$`。

组内归一化优势：

`$$A_i=\frac{r_i-\operatorname{mean}(r_1,\ldots,r_G)}{\operatorname{std}(r_1,\ldots,r_G)+\delta}$$`

- 将同一个 `$A_i$` 用于该回答的 Token，再结合 PPO 式比率与裁剪更新
- 不需要额外学习一个 Critic 价值网络，依靠同题多次采样建立 Baseline
- 组内比较能部分消除问题难度差异，适合数学、代码等可验证任务

代价：每个提示词需要多次完整生成，采样本身成为重要计算成本。



##### RLVR 的完整训练流程
---

1. 从当前策略附近的旧策略采样：每个问题生成 `$G$` 个回答
2. 调用验证器：计算每个回答的奖励 `$r_i$`
3. 估计优势：使用组内统计量或价值函数得到 `$A_i$`
4. 构造目标：概率比率、优势、裁剪和 KL 正则
5. 反向传播：更新策略参数 `$\theta$`，再进行下一轮采样与优化

<p style="font-size: 28px; text-align: center; margin-top: 25px;">
采样分布 → 奖励信号 → 优势估计 → 受约束更新 → 新采样分布
</p>

<font color="SteelBlue">它既是在线采样的优化，也是不断改变数据分布的训练过程。</font>



##### RLVR 中的优化难题
---

- **高方差**：采样有限、奖励稀疏，优势估计可能噪声很大
- **探索不足**：熵过快下降会减少输出多样性，使正确轨迹更难被发现
- **奖励作弊**：模型可能迎合验证器的漏洞，而非真正解决问题
- **KL 权衡**：约束太强限制学习，太弱则容易遗忘或产生异常输出
- **计算成本**：大量 rollout 与验证消耗计算，优势全为零的组几乎没有学习信号
- **分布依赖**：问题过难或过易都会降低组内比较提供的信息量

优化效果取决于策略算法、数据难度、验证器和采样策略的共同设计。



##### SFT、RLHF、RLVR 的优化对比
---

<div class="fullborder" style="font-size: 24px">

| 方法 | 监督信号 | 优化目标 | 主要优点 | 主要局限 |
|---|---|---|---|---|
| SFT | 专家 Token / 示范回答 | 条件负对数似然 | 稳定、实现简单 | 模仿目标间接，受示范覆盖限制 |
| RLHF | 人类偏好训练的奖励模型 | 奖励最大化 + KL | 可优化主观质量与偏好 | 奖励模型有偏差，标注成本高 |
| RLVR | 程序或规则验证结果 | 可验证奖励 + KL | 奖励客观，直接优化正确率 | 依赖可靠验证，奖励常稀疏 |

</div>

- RLVR 不取代 SFT：通常先用 SFT 获得基本指令遵循和格式能力
- 三者可以组合，区别主要在于**目标函数与监督信号的来源**



##### 统一视角：四类优化问题
---

<div style="font-size: 35px">

**预训练：优化通用序列似然**

`$$\min_\theta\ \mathbb E_x[-\log p_\theta(x)]$$`

**Scaling Law：优化计算资源分配**

`$$\min_{N,D}\ L(N,D),\qquad \text{s.t. }kND\le C_{\max}$$`

**SFT：优化指令条件下的回答似然**

`$$\min_\theta\ \mathbb E_{(x,y)\sim\mathcal D_{\mathrm{SFT}}}[-\log\pi_\theta(y\mid x)]$$`

**RLVR：优化受参考策略约束的可验证奖励**

`$$\max_\theta\ \mathbb E_{x,y\sim\pi_\theta}[r(x,y)]-\beta\,\mathbb E_xD_{\mathrm{KL}}(\pi_\theta\Vert\pi_{\mathrm{ref}})$$`

</div>



##### 总结与参考资料
---

**本讲要点**

- Transformer 定义参数化模型，预训练通过随机梯度方法优化下一 Token 似然
- Scaling Law 将大模型训练转化为计算约束下的模型—数据资源分配问题
- SFT 优化条件似然；RLVR 用策略梯度直接优化可验证奖励，并通过 Baseline、裁剪和 KL 控制优化过程

<div style="font-size: 21px; margin-top: 18px">

**参考资料**

- [Stanford CS336: Language Modeling from Scratch](https://cs336.stanford.edu/)：Lectures 3, 9, 11, 15, 16
- Vaswani et al. [Attention Is All You Need](https://arxiv.org/abs/1706.03762), 2017
- Hoffmann et al. [Training Compute-Optimal Large Language Models](https://arxiv.org/abs/2203.15556), 2022
- Schulman et al. [Proximal Policy Optimization Algorithms](https://arxiv.org/abs/1707.06347), 2017
- Shao et al. [DeepSeekMath: Pushing the Limits of Mathematical Reasoning in Open Language Models](https://arxiv.org/abs/2402.03300), 2024

</div>
