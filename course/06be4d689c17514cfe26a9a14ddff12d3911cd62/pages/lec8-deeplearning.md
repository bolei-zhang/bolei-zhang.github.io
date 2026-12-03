<!-- .slide: class="lecture-cover" data-state="no-toc-progress" -->

# 最优化方法

<hr class="width50 center">

### 第 8 讲：深度学习及其优化算法

#### 张伯雷

#### 南京邮电大学 · 计算机学院

#### bolei.zhang@njupt.edu.cn

#### [课程主页](http://bolei-zhang.github.io/course/opt.html)

Note:
依据《深度学习优化》PDF（95 页）整理。将重复的逐步演示合并为完整推导，公式与代码改为可编辑文本。



##### 本讲路线

---

1. 从线性模型到神经网络：非线性、激活函数与损失
2. 计算图与反向传播：链式法则、数值例子与模块化实现
3. 卷积与 Transformer：局部特征、序列表示与自注意力
4. 深层网络训练：梯度消失、梯度爆炸与梯度裁剪
5. PyTorch 自动微分与两层网络作业

与上一讲衔接：**优化器负责更新参数，反向传播负责计算梯度。**

Note:
来源：《深度学习优化》PDF，第 2–5、11–95 页。



##### 回顾：把学习写成优化问题

---

给定训练集 $\{(x_i,y_i)\}_{i=1}^N$，模型 $f(x;\theta)$ 输出预测或分类得分。

`$$\min_\theta L(\theta)=\frac1N\sum_{i=1}^N\ell(f(x_i;\theta),y_i)+\lambda R(\theta).$$`

- 数据：输入 $x_i$ 与目标 $y_i$。
- 模型：参数 $\theta$ 决定从输入到预测的映射。
- 损失：衡量预测误差；正则项约束模型复杂度。
- 训练：计算 $\nabla_\theta L$，再由优化算法更新 $\theta$。

Note:
来源：《深度学习优化》PDF，第 2–4 页。



##### 回顾：SGD 与学习率

---

对小批量 $B_t$ 计算随机梯度，再更新参数：

`$$g_t=\frac1{|B_t|}\sum_{i\in B_t}\nabla_\theta\ell(f(x_i;\theta_t),y_i)+\lambda\nabla R(\theta_t),$$`

`$$\theta_{t+1}=\theta_t-\alpha_t g_t.$$`

- 学习率过大容易振荡；过小会使训练缓慢。
- 步骤衰减：在指定 epoch 将学习率乘以衰减因子。
- 原课件示例：第 30、60、90 个 epoch 后乘以 $0.1$；具体节点取决于训练任务。

Note:
来源：《深度学习优化》PDF，第 3–5 页。



##### 深度学习的应用与训练核心

---

原课件展示了 DALL·E 2/3、GPT-4、SAM 与 Sora 等应用案例。

- 图像生成、语言建模、图像分割、视频生成采用不同网络结构和损失。
- 共同训练流程：**前向计算 → 损失 → 反向传播 → 参数更新**。
- 本讲关注支撑这些模型训练的基础：如何组织计算、如何高效求导。

这些案例作为课件中的应用背景，不展开具体产品能力。

Note:
来源：《深度学习优化》PDF，第 6–10 页。



##### 从线性模型到两层神经网络

---

线性模型：$s=Wx+b$。

引入一个隐藏层与非线性激活：

`$$z^{(1)}=W^{(1)}x+b^{(1)},\qquad h=\phi(z^{(1)}),$$`

`$$s=W^{(2)}h+b^{(2)}.$$`

- $x\in\mathbb R^d$，$h\in\mathbb R^m$，$s\in\mathbb R^C$。
- $W^{(1)}\in\mathbb R^{m\times d}$，$W^{(2)}\in\mathbb R^{C\times m}$。
- 课件例子：$3072\rightarrow100\rightarrow10$；这里“两层”指两层可学习权重。

Note:
来源：《深度学习优化》PDF，第 11–17 页。



##### 为什么需要非线性激活？

---

如果去掉激活函数，多层仿射变换仍是仿射变换：

`$$W^{(2)}(W^{(1)}x+b^{(1)})+b^{(2)}=\widetilde W x+\widetilde b.$$`

- 单纯堆叠线性层不会产生更复杂的非线性决策边界。
- 激活函数让网络能够组合出复杂特征。
- 多层感知机（MLP）：将全连接层与非线性激活逐层堆叠。

`$$h^{(l)}=\phi(W^{(l)}h^{(l-1)}+b^{(l)}),\qquad h^{(0)}=x.$$`

Note:
来源：《深度学习优化》PDF，第 12–17 页。



##### 常见激活函数

---

| 函数 | 定义 | 求导时的关注点 |
| --- | --- | --- |
| Sigmoid | $\sigma(z)=1/(1+e^{-z})$ | 饱和区导数接近 0 |
| Tanh | $\tanh(z)$ | 饱和区导数接近 0 |
| ReLU | $\max(0,z)$ | 正区间导数为 1，负区间为 0 |
| Leaky ReLU | $\max(az,z),\ 0<a<1$ | 负区间保留斜率 $a$ |

<div class="lecture-figure compact"><img src="../img/lec8/activation-functions.png" alt="原课件中的常见激活函数曲线"></div>

Note:
来源：《深度学习优化》PDF，第 16 页。



##### 网络结构与前向传播

---

<div class="lecture-figure"><img src="../img/lec8/network-architecture.png" alt="具有一个和两个隐藏层的全连接神经网络"></div>

- 前向传播按输入到输出的顺序逐层计算。
- 深度：可学习层的数量；宽度：每层神经元的数量。
- 人工神经元采用“加权求和 + 激活”的抽象；生物神经元具有更复杂的连接和动力学。

Note:
来源：《深度学习优化》PDF，第 17–18、22–27 页。



##### 容量、正则化与泛化

---

<div class="lecture-figure compact"><img src="../img/lec8/network-capacity.png" alt="不同隐藏单元数量下的分类边界，宽网络可以拟合更复杂边界"></div>

- 更多神经元通常带来更强拟合能力，也可能拟合训练噪声。
- 原课件比较了不同正则化强度下的分类边界。
- 模型容量与正则化应配合验证集选择；训练损失低不代表泛化误差低。

<div class="lecture-figure compact"><img src="../img/lec8/regularization.png" alt="不同正则化强度对模型分类边界的影响"></div>

Note:
来源：《深度学习优化》PDF，第 19–21 页。



##### 分类损失：Hinge 与 Softmax

---

对得分 $s=f(x;\theta)$，真实类别为 $y$：

`$$\ell_{\mathrm{hinge}}(s,y)=\sum_{j\ne y}\max(0,s_j-s_y+\Delta).$$`

Softmax 交叉熵可写成：

`$$p_j=\frac{e^{s_j}}{\sum_k e^{s_k}},\qquad \ell_{\mathrm{CE}}(s,y)=-\log p_y.$$`

总损失加上正则项，例如 $R(\theta)=\sum_l\|W^{(l)}\|_F^2$。

**核心问题：如何计算每一层参数的梯度？**

Note:
来源：《深度学习优化》PDF，第 2、28–30 页。



##### 计算图：把复杂求导拆成局部求导

---

将模型与损失拆成基本运算：矩阵乘法、加法、激活、求和等。

`$$x\ \longrightarrow\ z^{(1)}\ \longrightarrow\ h\ \longrightarrow\ s\ \longrightarrow\ \ell\ \longrightarrow\ L.$$`

- 前向：计算节点输出，并保存反向计算需要的中间量。
- 反向：从损失出发，按逆拓扑顺序传播梯度。
- 更换损失或网络结构时，可复用各算子的局部求导规则。
- 正则化是计算图的另一条分支，对同一参数的梯度需要相加。

Note:
来源：《深度学习优化》PDF，第 29–34 页。



##### 反向传播的核心：链式法则

---

设 $z=f(x,y)$，最终损失为 $L$。

`$$\frac{\partial L}{\partial x}=\underbrace{\frac{\partial L}{\partial z}}_{\text{上游梯度}}\underbrace{\frac{\partial z}{\partial x}}_{\text{局部梯度}},\qquad \frac{\partial L}{\partial y}=\frac{\partial L}{\partial z}\frac{\partial z}{\partial y}.$$`

- 每个节点只需要知道自己的输入、输出以及上游梯度。
- 将上游梯度乘以局部梯度，得到对各输入的梯度。
- 对向量节点，这一过程对应雅可比矩阵转置与上游梯度相乘，无需显式构造完整雅可比矩阵。

Note:
来源：《深度学习优化》PDF，第 35–54 页。



##### 例 1：先做前向计算

---

考虑 $f(x,y,z)=(x+y)z$，给定 $x=-2,\ y=5,\ z=-4$。

拆为两个节点：

`$$q=x+y=3,\qquad f=qz=-12.$$`

| 节点 | 运算 | 反向所需的局部导数 |
| --- | --- | --- |
| 加法 | $q=x+y$ | $\partial q/\partial x=1,\ \partial q/\partial y=1$ |
| 乘法 | $f=qz$ | $\partial f/\partial q=z,\ \partial f/\partial z=q$ |

前向保存 $q$ 和 $z$，供乘法节点反向使用。

Note:
来源：《深度学习优化》PDF，第 35–44 页。



##### 例 1：沿计算图反向求导

---

以 $\partial f/\partial f=1$ 为起点：

`$$\frac{\partial f}{\partial q}=z=-4,\qquad \frac{\partial f}{\partial z}=q=3.$$`

继续经过加法节点：

`$$\frac{\partial f}{\partial x}=\frac{\partial f}{\partial q}\cdot1=-4,\qquad \frac{\partial f}{\partial y}=-4.$$`

结果：$\nabla f=(-4,-4,3)$。

每一步只做“上游梯度 × 局部梯度”，就能得到原始输入的梯度。

Note:
来源：《深度学习优化》PDF，第 39–48 页。



##### 常用节点的反向传播规则

---

记上游梯度为 $\bar z=\partial L/\partial z$。

| 节点 | 前向 | 反向 |
| --- | --- | --- |
| 加法 | $z=x+y$ | $\bar x=\bar z,\ \bar y=\bar z$ |
| 乘法 | $z=xy$ | $\bar x=y\bar z,\ \bar y=x\bar z$ |
| 指数 | $z=e^x$ | $\bar x=z\bar z$ |
| 倒数 | $z=1/x$ | $\bar x=-\bar z/x^2$ |
| ReLU | $z=\max(0,x)$ | $\bar x=\mathbf1_{x>0}\bar z$ |

ReLU 在零点不可微，实现中通常取导数为 0。

Note:
来源：《深度学习优化》PDF，第 45–67 页。



##### 分支节点：梯度要累加

---

当一个变量经过多条路径影响损失时，所有路径的贡献相加：

`$$\frac{\partial L}{\partial x}=\sum_k\frac{\partial L}{\partial z_k}\frac{\partial z_k}{\partial x}.$$`

- 同一权重同时出现在数据损失和正则项中：两部分梯度相加。
- 同一参数在多个位置复用：各位置的梯度贡献相加。
- 实现中使用累加（`+=`），避免覆盖其他分支的贡献。

例如 $L=x^2+x$，两条路径给出 $2x$ 和 $1$，合计 $2x+1$。

Note:
来源：《深度学习优化》PDF，第 33、49–54、85 页。



##### 例 2：Sigmoid 神经元的计算图

---

`$$a=w_0x_0+w_1x_1+w_2,\qquad f=\sigma(a)=\frac1{1+e^{-a}}.$$`

原课件取 $w=(2,-3,-3)$，$x=(-1,-2)$，其中 $w_2$ 是偏置。

`$$a=2(-1)+(-3)(-2)-3=1,\qquad f=\sigma(1)\approx0.7311.$$`

<div class="lecture-figure"><img src="../img/lec8/sigmoid-graph.png" alt="Sigmoid 神经元的加法乘法计算图，绿字为前向值，红字为反向梯度"></div>

Note:
来源：《深度学习优化》PDF，第 55–67 页。



##### 例 2：把 Sigmoid 看作一个模块

---

Sigmoid 的局部导数可以直接用输出表示：

`$$\sigma'(a)=\sigma(a)(1-\sigma(a)).$$`

在 $a=1$、上游梯度为 1 时，$\delta=\sigma'(1)\approx0.1966$。

`$$\frac{\partial f}{\partial w_0}=\delta x_0\approx-0.1966,\quad \frac{\partial f}{\partial w_1}=\delta x_1\approx-0.3932,\quad \frac{\partial f}{\partial w_2}=\delta.$$`

`$$\frac{\partial f}{\partial x_0}=\delta w_0\approx0.3932,\qquad \frac{\partial f}{\partial x_1}=\delta w_1\approx-0.5898.$$`

计算图的拆分方式不唯一；应选择局部梯度易于实现的模块。

Note:
来源：《深度学习优化》PDF，第 60–67 页。



##### 模块化实现：缓存与 backward

---

```python
class Multiply:
    def forward(self, x, y):
        self.x, self.y = x, y
        return x * y

    def backward(self, grad_output):
        return grad_output * self.y, grad_output * self.x
```

- `forward` 计算输出并缓存输入。
- `backward` 接收上游梯度，返回对各输入的梯度。
- 对复杂网络，每个算子遵循相同接口，再由图调度反向计算。

Note:
来源：《深度学习优化》PDF，第 68–75 页。



##### 全连接层的矩阵反向传播

---

单样本采用列向量：$z=Wh+b$，上游梯度 $\delta=\partial L/\partial z$。

`$$\frac{\partial L}{\partial W}=\delta h^T,\qquad \frac{\partial L}{\partial b}=\delta,\qquad \frac{\partial L}{\partial h}=W^T\delta.$$`

- 若 $W\in\mathbb R^{m\times d}$，则 $\delta\in\mathbb R^m$、$h\in\mathbb R^d$。
- $\delta h^T\in\mathbb R^{m\times d}$，与权重矩阵形状一致。
- 批量训练对样本梯度求和或平均；缩放方式应与损失定义一致。

检查张量形状，是排查反向传播错误的有效方法。

Note:
来源：《深度学习优化》PDF，第 19、68–75（矩阵形式整理） 页。



##### 两层网络：完整梯度公式

---

设 $z^{(1)}=W^{(1)}x+b^{(1)}$、$h=\phi(z^{(1)})$、$s=W^{(2)}h+b^{(2)}$。

令 $\delta^{(2)}=\nabla_s\ell$，则

`$$\nabla_{W^{(2)}}\ell=\delta^{(2)}h^T,\qquad \nabla_{b^{(2)}}\ell=\delta^{(2)},$$`

`$$\delta^{(1)}=((W^{(2)})^T\delta^{(2)})\odot\phi'(z^{(1)}),$$`

`$$\nabla_{W^{(1)}}\ell=\delta^{(1)}x^T,\qquad \nabla_{b^{(1)}}\ell=\delta^{(1)}.$$`

$\odot$ 表示逐元素乘法；若含正则项，还需加上对应的正则梯度。

Note:
来源：《深度学习优化》PDF，第 19、28–29、68–75（链式法则整理） 页。



##### 一次训练迭代做什么？

---

1. 读取一个小批量，清空上一轮梯度。
2. 前向传播，得到预测并计算损失。
3. 从损失出发执行反向传播。
4. 必要时裁剪梯度。
5. 使用 SGD 等优化器更新参数。

反向传播得到的是损失对**当前参数**的梯度，更新参数应发生在反向计算完成后。

前向缓存会占用内存；网络越深、批量越大，通常需要保存更多中间量。

Note:
来源：《深度学习优化》PDF，第 3–4、19、68–75、88、93 页。



##### 为什么图像任务需要卷积？

---

把 $200\times200\times3$ 图像展平，连接到 1000 个隐藏单元：

`$$200\times200\times3\times1000=120\,000\,000$$`

仅第一层就有 **1.2 亿个权重**，尚未计入偏置。

- 全连接层参数量大，也没有直接利用图像局部结构。
- 相似特征可能出现在图像的不同位置。
- 卷积通过**局部连接与权重共享**提取空间特征。

Note:
来源：《深度学习优化》PDF，第 76 页。



##### 从一维卷积到二维卷积

---

离散一维卷积：

`$$(a*b)_i=\sum_j a_jb_{i-j}.$$`

二维卷积：

`$$(A*B)_{ij}=\sum_u\sum_v A_{uv}B_{i-u,j-v}.$$`

- 卷积核在输入上滑动，对局部区域做加权求和。
- 深度学习中的“卷积层”通常实现互相关：不翻转卷积核。
- 两者都体现局部连接与参数共享；写索引时要保持约定一致。

Note:
来源：《深度学习优化》PDF，第 77–78 页。



##### 卷积层如何提取特征？

---

<div class="lecture-figure"><img src="../img/lec8/convolution-filters.png" alt="不同卷积核对人像产生不同方向的边缘响应"></div>

- 不同卷积核响应不同局部模式，如不同方向的边缘。
- 训练时通过反向传播学习卷积核的权重。
- 固定权重时卷积对输入是线性映射；带偏置是仿射映射，之后通常接 ReLU 等非线性激活。

Note:
来源：《深度学习优化》PDF，第 79–81 页。



##### 池化：聚合局部响应

---

最大池化在每个局部窗口内取最大值：

`$$y_i=\max_{j\in\mathcal W_i}z_j.$$`

<div class="lecture-figure"><img src="../img/lec8/max-pooling.png" alt="最大池化和平均池化对局部窗口的数值聚合示例"></div>

- 池化可以降低特征图的空间分辨率。
- 最大池化反向时，梯度传给前向选中的最大值位置。
- 若窗口重叠，同一输入收到的梯度需要累加。

Note:
来源：《深度学习优化》PDF，第 82 页。



##### Transformer：从序列到上下文表示

---

Transformer 用**自注意力**让序列中的每个位置汇聚其他可见位置的信息。

<div class="transformer-overview">
  <div>
    <ul>
      <li><strong>输入表示</strong>：将 Token 映射为向量，并加入位置信息。</li>
      <li><strong>编码器（左）</strong>：用自注意力汇聚输入序列的上下文信息。</li>
      <li><strong>解码器（右）</strong>：用带因果掩码的自注意力读取已生成的 Token，再用交叉注意力读取编码器的输出。</li>
    </ul>
    <p>例如，模型可根据「午饭吃」和「这家公司叫」区分后面的「苹果」的含义。</p>
  </div>
  <figure>
    <img src="../img/Transformer.png" alt="Transformer 编码器–解码器结构。左侧编码器的输出作为右侧解码器交叉注意力的键和值。">
    <figcaption>Transformer 的编码器–解码器结构</figcaption>
  </figure>
</div>



##### 自注意力：用相似度决定信息权重

---

将各位置的向量按行组成矩阵 $X$，通过三组可学习的权重得到查询 $Q$、键 $K$ 和值 $V$：

`$$Q=XW_Q,\qquad K=XW_K,\qquad V=XW_V.$$`

`$$\operatorname{Attention}(Q,K,V)=\operatorname{softmax}\!\left(\frac{QK^\top}{\sqrt{d_k}}\right)V.$$`

- 位置 $i$ 的查询与位置 $j$ 的键做点积，得到两者的匹配分数。$d_k$ 是键向量的维数。
- 对每一行做 Softmax，再按所得权重汇总各位置的值向量。
- **多头注意力**用多组投影并行计算，再拼接各头的输出并做线性变换。



##### Transformer 块：自注意力与前馈网络

---

以采用 **Pre-LN** 的 Transformer 块为例，每个子层先对其输入做层归一化（LN）：

`$$U=X+\operatorname{MHA}(\operatorname{LN}(X)).$$`

`$$Y=U+\operatorname{FFN}(\operatorname{LN}(U)).$$`

- **多头自注意力（MHA）**在位置之间交换信息，**前馈网络（FFN）**对每个位置独立使用同一组参数。
- **残差连接**让梯度可以沿恒等路径传播。多层堆叠后，模型仍用反向传播训练。
- 自回归生成时，**因果掩码**让每个位置只看当前及更早的位置，再据此预测下一个 Token。第 9 讲将继续讨论这一训练目标。



##### 梯度消失与梯度爆炸

---

用标量链式模型理解：若每层导数近似为 $c$，跨越 $k$ 层的梯度因子近似 $c^k$。

- $|c|<1$：随深度增加迅速衰减，前面各层学习缓慢。
- $|c|>1$：随深度增加迅速放大，更新可能不稳定。
- Sigmoid 导数最大为 $1/4$，连续饱和会进一步削弱梯度。
- 实际网络还受权重矩阵、激活状态与连乘方向共同影响。

训练时可观察分层梯度范数、损失曲线以及是否出现非有限数值。

Note:
来源：《深度学习优化》PDF，第 86–87 页。



##### 梯度裁剪：限制更新方向的范数

---

给定阈值 $\tau>0$，对所有参数梯度组成的向量 $g$ 做全局范数裁剪：

`$$\widetilde g=g\min\left(1,\frac{\tau}{\|g\|_2}\right),\qquad g\ne0.$$`

$g=0$ 时保持为零；裁剪后 $\|\widetilde g\|_2\le\tau$。

<div class="lecture-figure compact"><img src="../img/lec8/gradient-clipping.png" alt="原课件中未裁剪与裁剪梯度时的更新路径对比"></div>

梯度裁剪用于控制梯度爆炸；梯度消失仍需要从网络和激活等方面处理。

Note:
来源：《深度学习优化》PDF，第 88 页。



##### PyTorch：自动微分连接前向与反向

---

```python
import torch

x = torch.tensor([1.0], requires_grad=True)
y = torch.sigmoid(x)
y.sum().backward()
print(y.detach())  # 约 0.7311
print(x.grad)      # 约 0.1966
```

- `requires_grad=True` 表示需要跟踪该张量的梯度。
- 前向运算构造计算图；`backward()` 触发反向传播。
- 梯度累加在叶子张量的 `.grad` 上。

本例对应前面手算的 Sigmoid 导数。

Note:
来源：《深度学习优化》PDF，第 89–92（教学代码整理） 页。



##### 自定义 Sigmoid：明确 forward / backward

---

```python
class SigmoidFunction(torch.autograd.Function):
    @staticmethod
    def forward(ctx, x):
        y = torch.sigmoid(x)
        ctx.save_for_backward(y)
        return y

    @staticmethod
    def backward(ctx, grad_output):
        (y,) = ctx.saved_tensors
        return grad_output * y * (1 - y)
```

前向缓存输出 $y$；反向返回 $\bar y\,y(1-y)$。该示例用于展示一阶求导接口。

Note:
来源：《深度学习优化》PDF，第 75、90–92（教学代码整理） 页。



##### PyTorch 训练循环

---

```python
optimizer = torch.optim.SGD(model.parameters(), lr=0.01)

for x, target in loader:
    optimizer.zero_grad()
    prediction = model(x)
    loss = loss_fn(prediction, target)
    loss.backward()
    torch.nn.utils.clip_grad_norm_(model.parameters(), max_norm=1.0)
    optimizer.step()
```

- 清空梯度 → 前向 → 反向 → 裁剪 → 更新。
- 裁剪阈值和学习率是示例值，应根据具体任务选择。
- 自动微分负责求导，优化器负责使用梯度更新参数。

Note:
来源：《深度学习优化》PDF，第 19、88–93（教学代码整理） 页。



##### 本讲要点

---

- 神经网络由仿射变换与非线性激活堆叠而成。
- 计算图将复杂模型拆成可复用、易求导的局部模块。
- 反向传播在图上应用链式法则，分支处累加梯度。
- 卷积用共享卷积核提取局部特征，Transformer 用自注意力汇聚上下文信息。
- 深层网络中的导数连乘可能造成梯度消失或爆炸。
- 前向缓存、反向计算、参数更新共同组成一次训练迭代。

Note:
来源：《深度学习优化》PDF，第 93（结合前文整理） 页。



##### 作业 1：两层网络的前向计算

---

给定输入与隐藏层参数：

`$$x=\begin{bmatrix}0.5\\-1.5\end{bmatrix},\quad W^{(1)}=\begin{bmatrix}0.4&-0.2\\-0.1&0.3\end{bmatrix},\quad b^{(1)}=\begin{bmatrix}0.1\\-0.3\end{bmatrix}.$$`

隐藏层为 Sigmoid，输出层为线性映射：

`$$z^{(1)}=W^{(1)}x+b^{(1)},\qquad h=\sigma(z^{(1)}),$$`

`$$W^{(2)}=\begin{bmatrix}0.2&-0.5\end{bmatrix},\quad b^{(2)}=0.05,\quad y=W^{(2)}h+b^{(2)}.$$`

**求 $z^{(1)}$、$h$、$y$，并注明各变量形状。**

Note:
来源：《深度学习优化》PDF，第 94 页。



##### 作业 2：两层网络的反向传播

---

沿用上一页的输入和网络，目标值 $t=0.3$，损失为

`$$L=\frac12(y-t)^2.$$`

求四组参数的梯度：

`$$\frac{\partial L}{\partial W^{(2)}},\quad\frac{\partial L}{\partial b^{(2)}},\quad\frac{\partial L}{\partial W^{(1)}},\quad\frac{\partial L}{\partial b^{(1)}}.$$`

提示：$\sigma'(u)=\sigma(u)(1-\sigma(u))$。

先从 $\partial L/\partial y=y-t$ 开始，逐层向前一层传递梯度，并检查梯度与参数的形状一致。

Note:
来源：《深度学习优化》PDF，第 94 页。



##### 课后实践：验证你的反向传播

---

1. 用 PyTorch 建立同一网络，设置题目给出的参数。
2. 比较自动微分与手工推导的四组梯度。
3. 用中心差分检查某个权重的梯度：

`$$\frac{\partial L}{\partial\theta_j}\approx\frac{L(\theta+\varepsilon e_j)-L(\theta-\varepsilon e_j)}{2\varepsilon}.$$`

建议使用双精度和适当的 $\varepsilon$；每次扰动后恢复原参数。

此页为配合作业增加的验证练习。

Note:
来源：《深度学习优化》PDF，第 94（补充验证练习） 页。



##### 资料与原课件对应

---

| 本讲内容 | 原 PDF 页码 |
| --- | --- |
| 训练回顾与应用背景 | 2–10 |
| 神经网络、激活、容量与损失 | 11–30 |
| 计算图、链式法则与反向传播实现 | 31–75 |
| 卷积与池化 | 76–82 |
| Transformer | 本讲补充 |
| 梯度消失、爆炸与裁剪 | 86–88 |
| PyTorch、总结与作业 | 89–94 |

[打开原始课件《深度学习优化》](../pdf/深度学习优化.pdf)。图示裁自原课件；代码与矩阵梯度公式按教学顺序整理。

Note:
来源：《深度学习优化》PDF，第 1–95 页。



<!-- .slide: class="lecture-cover" data-state="no-toc-progress" -->

# 谢谢！

### 讨论与答疑
