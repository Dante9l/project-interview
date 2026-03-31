# JD 推断参考

当用户未提供职位 JD 时，根据项目技术栈推断目标职位，向用户确认后使用。

---

## 推断规则

扫描到以下技术特征时，映射到对应职位：

### 前端方向
| 技术特征 | 推断职位 |
|---|---|
| React / Vue / Angular + TypeScript | 前端工程师 / React 工程师 |
| Next.js / Nuxt.js | 全栈工程师 / 前端工程师 |
| React Native / Flutter | 移动端工程师 |
| Electron | 桌面端工程师 |

### 后端方向
| 技术特征 | 推断职位 |
|---|---|
| Spring Boot / MyBatis / Java | Java 后端工程师 |
| Express / NestJS / Node.js | Node.js 后端工程师 |
| Django / FastAPI / Flask | Python 后端工程师 |
| Go + gin / echo | Go 后端工程师 |
| Rust + actix / axum | Rust 工程师 |
| Ruby on Rails | Ruby 工程师 |

### 数据 / AI 方向
| 技术特征 | 推断职位 |
|---|---|
| PyTorch / TensorFlow + 模型训练代码 | 算法工程师 / ML 工程师 |
| LangChain / OpenAI SDK / Anthropic SDK | AI 应用工程师 |
| Pandas / Spark / SQL + 数据处理 | 数据工程师 |
| Jupyter Notebook 为主 | 数据科学家 |

### 基础设施 / 运维方向
| 技术特征 | 推断职位 |
|---|---|
| Dockerfile / docker-compose / k8s YAML | DevOps 工程师 |
| Terraform / Ansible / CDK | 云架构师 / SRE |
| 大量 shell 脚本 + CI 配置 | DevOps / 平台工程师 |

### 全栈 / 其他
| 技术特征 | 推断职位 |
|---|---|
| 前后端均有，且代码量相当 | 全栈工程师 |
| 微服务 + 多语言 | 后端工程师（微服务方向）|
| 游戏引擎 / 图形相关 | 游戏开发工程师 |

---

## 从 JD 提取考察重点

获取 JD 后，提取以下维度对齐出题方向：

| JD 关键词 | 对应题目方向 |
|---|---|
| 高并发、性能优化 | 并发处理、缓存设计、瓶颈分析 |
| 系统设计、架构设计 | 整体架构、模块拆分、扩展性 |
| 微服务、分布式 | 服务拆分、通信方式、一致性 |
| 数据库设计、SQL 优化 | 数据模型、索引、查询优化 |
| 前端性能、用户体验 | 渲染优化、状态管理、组件设计 |
| CI/CD、DevOps | 构建流程、部署方式、自动化测试 |
| 代码质量、重构 | 设计模式、测试覆盖、代码规范 |
| 跨团队协作、技术方案 | 接口设计、文档、技术决策过程 |

---

## 推断后的确认话术

> "根据项目技术栈（[列出识别到的主要技术]），我推断你的目标职位是 **[职位名称]**。
> 面试将重点考察：[列出 2-3 个核心方向]。
> 这个方向是否正确？或者你有特定的 JD 想贴上来？"
