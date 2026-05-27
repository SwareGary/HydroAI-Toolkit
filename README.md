# HydroAI Toolkit

> 专为水文 AI 研究者设计的单文件工具箱 — 符号速查、评估指标、代码片段、交互式可视化，一个 HTML 搞定。

![页面概览](screenshots/overview.png)

## 功能一览

### 符号工具（点击即复制）
| 模块 | 内容 | 数量 |
|------|------|------|
| 水文常用单位 | m³/s, mm, km², mm/h 等 | 12 |
| 希腊字母 | α, β, γ, θ, σ 等（水文参数常用） | 21 |
| 数学符号 | Σ, Δ, ∫, ∂, √, ≈ 等 | 18 |
| 上下标 | ², ³, ₀, ₁ 等 | 20 |
| 水文专业符号 | Q, P, ET, R, S, Z 等 | 16 |

### 研究工具
| 模块 | 说明 |
|------|------|
| 评估指标速查 | NSE, KGE, RMSE, MAE, PBIAS, R², RE, RSE — 含公式与参考范围 |
| LaTeX 公式模板 | NSE, KGE, 曼宁公式, 水量平衡, Horton 下渗, GEV 分布等 — 点击复制 |
| 交互式指标计算器 | 粘贴观测/模拟值，一键计算全部指标并自动评级 |
| 时序数据可视化 | 粘贴数据绘制水文过程线，支持折线/散点/双序列叠加 |

![计算器效果](screenshots/calculator.png)

### 代码片段（点击复制）
| 类别 | 内容 |
|------|------|
| 模型评估 | NSE 计算、KGE 计算、数据标准化、时间序列滑动窗口、水文过程线绘制、LSTM 模型 |
| 数据预处理 | 缺失值处理、时间格式转换、训练/验证/测试集划分、异常值检测 |
| 参数率定 | SCE-UA 差分进化、贝叶斯优化、NSGA-II 多目标优化 |

![可视化效果](screenshots/visualization.png)

### 其他功能
- 个人文献管理（浏览器本地存储，支持导入/导出 JSON）
- 明暗主题切换
- 全局搜索（`Ctrl+K`）
- 响应式设计，支持移动端

## 使用方式

**无需安装任何依赖**，直接在浏览器中打开 `Hydrology.html` 即可使用。

```
# 克隆仓库
git clone https://github.com/SwareGary/HydroAI-Toolkit.git

# 或者直接下载 Hydrology.html，双击打开
```

## 截图

<!-- 请替换为实际截图 -->
| 功能 | 截图 |
|------|------|
| 页面概览 | ![概览](screenshots/overview.png) |
| 指标计算器 | ![计算器](screenshots/calculator.png) |
| 时序可视化 | ![可视化](screenshots/visualization.png) |
| 文献管理 | ![文献](screenshots/documentary.png) |

## 技术栈

- 纯 HTML + CSS + JavaScript，单文件，无外部依赖
- Canvas API 实现图表绘制
- LocalStorage 实现数据持久化

## License

MIT License

---

> 如果这个工具对你的研究有帮助，欢迎 Star 支持！
