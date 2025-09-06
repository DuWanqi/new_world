# AI异世界冒险游戏开发设计文档

## 1. 项目概述

### 1.1 游戏介绍
AI异世界冒险是一款基于AI大模型的角色养成类文字冒险游戏。玩家可以上传自定义角色图片，创建专属角色设定，进入哈利波特魔法世界进行冒险，通过AI生成的任务和决策来"唤醒"角色记忆，最终收集和培养专属的AI角色库。

### 1.2 核心特色
- **AI驱动的动态剧情**：所有任务和剧情通过OpenRouter API实时生成
- **角色个性化养成**：玩家自定义角色背景，AI判断行为一致性
- **沉浸式魔法世界**：基于哈利波特世界观的冒险体验
- **角色收集与互动**：成功唤醒的角色可进行对话和对战

### 1.3 技术架构
- **后端框架**：Python Flask
- **前端技术**：HTML5 + CSS3 + JavaScript + Bootstrap
- **AI服务**：OpenRouter API
- **数据存储**：SQLite数据库
- **部署环境**：Windows本地部署

## 2. 系统架构设计

### 2.1 整体架构图

```mermaid
graph TB
    A[前端界面层] --> B[Flask业务逻辑层]
    B --> C[AI服务层]
    B --> D[数据持久化层]
    
    A1[主页界面] --> A
    A2[角色创建] --> A
    A3[冒险界面] --> A
    A4[角色库管理] --> A
    A5[设置页面] --> A
    
    B1[路由控制器] --> B
    B2[角色管理服务] --> B
    B3[冒险流程控制] --> B
    B4[文件处理服务] --> B
    
    C1[OpenRouter API] --> C
    C2[Prompt管理] --> C
    C3[响应解析] --> C
    
    D1[SQLite数据库] --> D
    D2[文件存储系统] --> D
```

### 2.2 项目目录结构

```
异世界冒险/
├── app.py                    # Flask应用入口
├── config.py                 # 配置管理
├── requirements.txt          # 依赖包列表
├── run_game.py              # 游戏启动脚本
│
├── static/                   # 静态资源目录
│   ├── css/
│   │   ├── main.css         # 主样式文件
│   │   ├── magic-theme.css  # 魔法世界主题
│   │   └── adventure.css    # 冒险页面样式
│   ├── js/
│   │   ├── main.js          # 主要JavaScript
│   │   ├── adventure.js     # 冒险交互逻辑
│   │   └── character.js     # 角色管理逻辑
│   ├── images/
│   │   ├── backgrounds/     # 背景图片
│   │   ├── ui/             # 界面元素
│   │   └── icons/          # 图标资源
│   └── uploads/            # 用户上传文件
│       ├── characters/     # 角色图片
│       └── portraits/      # 角色立绘
│
├── templates/               # HTML模板目录
│   ├── base.html           # 基础模板
│   ├── index.html          # 主页模板
│   ├── character/
│   │   ├── create.html     # 角色创建
│   │   ├── library.html    # 角色库
│   │   └── chat.html       # 角色对话
│   ├── adventure/
│   │   ├── world_select.html # 世界选择
│   │   ├── choice_task.html  # 选择题模板
│   │   ├── open_task.html    # 开放题模板
│   │   └── result.html       # 冒险结果
│   └── settings/
│       └── config.html     # 设置页面
│
├── models/                  # 数据模型
│   ├── __init__.py
│   ├── database.py         # 数据库初始化
│   ├── character.py        # 角色模型
│   ├── adventure.py        # 冒险记录模型
│   └── user_config.py      # 用户配置模型
│
├── services/               # 业务服务层
│   ├── __init__.py
│   ├── ai_service.py       # AI服务接口
│   ├── character_service.py # 角色管理服务
│   ├── adventure_service.py # 冒险流程服务
│   └── file_service.py     # 文件处理服务
│
├── utils/                  # 工具模块
│   ├── __init__.py
│   ├── validators.py       # 数据验证
│   ├── prompts.py         # AI Prompt模板
│   ├── security.py        # 安全相关
│   └── helpers.py         # 辅助函数
│
└── data/                   # 数据文件
    ├── game.db            # SQLite数据库
    └── prompts/           # Prompt模板文件
```

## 3. 数据模型设计

### 3.1 数据库表结构

```mermaid
erDiagram
    UserConfig {
        int id PK
        string api_key
        string preferred_model
        string game_settings
        datetime created_at
        datetime updated_at
    }
    
    Character {
        int id PK
        string name
        string image_path
        string portrait_path
        text background_story
        text personality_settings
        text system_prompt
        boolean is_awakened
        datetime created_at
    }
    
    AdventureLog {
        int id PK
        int character_id FK
        string world_name
        text chat_history
        text decisions_log
        datetime start_time
        datetime end_time
        boolean is_completed
        boolean is_successful
        float consistency_score
    }
    
    BattleRecord {
        int id PK
        int character_a_id FK
        int character_b_id FK
        text battle_story
        int winner_id FK
        datetime created_at
    }
    
    Character ||--o{ AdventureLog : "has"
    Character ||--o{ BattleRecord : "participates_in"
```

### 3.2 核心数据模型定义

#### 3.2.1 角色模型 (Character)
```python
class Character:
    id: int                    # 角色ID
    name: str                  # 角色名称
    image_path: str           # 原始图片路径
    portrait_path: str        # 立绘图片路径
    background_story: str     # 角色背景故事
    personality_settings: str # 性格设定
    system_prompt: str       # AI系统提示词
    is_awakened: bool        # 是否已觉醒
    created_at: datetime     # 创建时间
```

#### 3.2.2 冒险记录模型 (AdventureLog)
```python
class AdventureLog:
    id: int                  # 记录ID
    character_id: int        # 关联角色ID
    world_name: str         # 世界名称
    chat_history: str       # 对话历史(JSON)
    decisions_log: str      # 决策记录(JSON)
    start_time: datetime    # 开始时间
    end_time: datetime      # 结束时间
    is_completed: bool      # 是否完成
    is_successful: bool     # 是否成功觉醒
    consistency_score: float # 一致性得分
```

## 4. 核心功能模块设计

### 4.1 角色管理模块

#### 4.1.1 角色创建流程

```mermaid
flowchart TD
    A[进入角色创建] --> B[上传角色图片]
    B --> C{选择立绘方式}
    C -->|AI生成| D[调用AI生成立绘]
    C -->|手动上传| E[上传自定义立绘]
    D --> F[输入角色名称]
    E --> F
    F --> G[输入角色背景设定]
    G --> H[输入性格描述]
    H --> I[保存角色信息]
    I --> J[跳转世界选择]
```

#### 4.1.2 角色立绘生成Prompt
```
请根据以下角色图片，为其生成一张精美的动漫风格立绘。

要求：
1. 保持角色的基本特征和风格
2. 生成高质量的动漫风格立绘
3. 适合在游戏界面中展示
4. 图片尺寸为512x768像素
5. 背景可以是简单的纯色或渐变

角色图片已上传，请生成对应的立绘图片。
```

### 4.2 冒险系统模块

#### 4.2.1 哈利波特世界冒险流程

```mermaid
flowchart TD
    A[选择哈利波特世界] --> B[生成初始场景]
    B --> C[AI生成第一个任务]
    C --> D{任务类型判断}
    D -->|选择题| E[展示4选项界面]
    D -->|开放题| F[展示文本输入界面]
    E --> G[记录玩家选择]
    F --> H[记录玩家回答]
    G --> I[更新对话历史]
    H --> I
    I --> J{是否最后关卡?}
    J -->|否| K[生成下一任务]
    K --> C
    J -->|是| L[提交决策日志]
    L --> M[AI判断角色一致性]
    M --> N{符合角色设定?}
    N -->|是| O[角色觉醒成功]
    N -->|否| P[觉醒失败]
    O --> Q[加入角色库]
    P --> R[提供重新冒险选项]
```

#### 4.2.2 任务生成系统Prompt
```
请你扮演一个专业的游戏主持人，与我进行一场沉浸式的、多选择的文字冒险游戏。

游戏核心设定：
- 游戏名称：《重生到哈利波特的魔法世界》
- 世界观：我（主角）是一个失忆的、玩家自创的角色
- 主角设定：穿越到魔法世界的失忆者

游戏机制：
1. 从寻找九又四分之三车站开始，到击败伏地魔结束
2. 设计10-15个关卡，每个关卡有明确的选择或开放性问题
3. 根据哈利波特剧情线设计任务节点

当前游戏状态：
- 角色背景：{character_background}
- 当前关卡：{current_stage}/15
- 对话历史：{chat_history}

请生成下一个任务，返回JSON格式：
{
    "stage": 当前关卡数,
    "title": "任务标题",
    "scenario": "场景描述",
    "task": "任务内容",
    "type": "choice" 或 "open",
    "options": ["选项A", "选项B", "选项C", "选项D"] (仅choice类型)
}
```

#### 4.2.3 关卡设计规范

| 关卡 | 场景名称 | 任务类型 | 核心考验 | 预期目标 |
|------|----------|----------|----------|----------|
| 1 | 国王十字车站 | 选择题 | 探索精神 | 寻找九又四分之三站台 |
| 2 | 霍格沃茨特快 | 选择题 | 社交能力 | 车厢内的互动选择 |
| 3 | 分院仪式 | 开放题 | 价值观 | 面对分院帽的问题 |
| 4 | 宿舍生活 | 选择题 | 团队精神 | 处理室友关系 |
| 5 | 魔法课堂 | 开放题 | 学习态度 | 第一堂魔法课表现 |
| 6 | 校园事件 | 选择题 | 正义感 | 面对霸凌或冲突 |
| 7 | 魁地奇比赛 | 选择题 | 竞争精神 | 比赛中的选择 |
| 8 | 禁林探险 | 开放题 | 勇气 | 意外进入禁林的应对 |
| 9 | 期末考试 | 选择题 | 诚信 | 面对学业压力 |
| 10 | 密室传说 | 开放题 | 好奇心 | 调查神秘事件 |
| 11 | 友谊考验 | 选择题 | 忠诚 | 处理朋友间的矛盾 |
| 12 | 黑魔法防御 | 开放题 | 内心力量 | 面对摄魂怪 |
| 13 | 三强争霸赛 | 选择题 | 荣誉感 | 是否参与竞赛 |
| 14 | 凤凰社召集 | 开放题 | 责任感 | 加入反抗组织 |
| 15 | 最终决战 | 综合题 | 成长验证 | 面对伏地魔的选择 |

### 4.3 角色觉醒判断系统

#### 4.3.1 觉醒判断Prompt
```
请作为角色一致性判断专家，分析以下角色在冒险中的表现是否符合其背景设定。

角色背景设定：
{character_background}

角色性格描述：
{personality_settings}

冒险决策记录：
{decisions_log}

判断标准：
1. 价值观一致性（40%权重）
2. 行为模式连贯性（30%权重）
3. 性格特征体现（20%权重）
4. 成长轨迹合理性（10%权重）

请返回JSON格式：
{
    "is_consistent": true/false,
    "consistency_score": 0.0-1.0,
    "analysis": {
        "values_consistency": 0.0-1.0,
        "behavior_pattern": 0.0-1.0,
        "personality_match": 0.0-1.0,
        "growth_trajectory": 0.0-1.0
    },
    "feedback": "详细分析说明",
    "awakening_result": "觉醒成功" 或 "觉醒失败"
}
```

#### 4.3.2 觉醒成功角色System Prompt生成
```
你是{character_name}，一个刚刚在哈利波特魔法世界中觉醒记忆的角色。

角色背景：
{character_background}

性格特点：
{personality_settings}

冒险经历：
{adventure_summary}

当前状态：
- 刚刚觉醒，对玩家充满感激
- 保留了在魔法世界的所有记忆
- 可以回忆和讨论冒险中的具体经历
- 展现符合背景设定的知识和价值观

对话要求：
1. 始终保持角色设定的一致性
2. 感谢玩家帮助觉醒记忆
3. 可以分享冒险中的感受和思考
4. 表达对未来的期待
5. 语言风格符合角色背景
```

### 4.4 角色库与对战系统

#### 4.4.1 角色对战流程

```mermaid
sequenceDiagram
    participant P as 玩家
    participant UI as 界面
    participant AS as Adventure服务
    participant AI as AI服务
    participant DB as 数据库
    
    P->>UI: 选择两个角色对战
    UI->>DB: 获取角色详细信息
    DB-->>UI: 返回角色背景和经历
    UI->>AS: 发起对战请求
    AS->>AI: 调用对战故事生成API
    AI-->>AS: 返回对战故事JSON
    AS->>DB: 保存对战记录
    AS-->>UI: 返回对战结果
    UI-->>P: 展示对战故事
```

#### 4.4.2 对战故事生成Prompt
```
请根据以下两个角色的设定，创作一个精彩的对战故事。

角色A信息：
- 姓名：{character_a_name}
- 背景：{character_a_background}
- 冒险经历：{character_a_adventure}

角色B信息：
- 姓名：{character_b_name}
- 背景：{character_b_background}
- 冒险经历：{character_b_adventure}

创作要求：
1. 故事包含武斗和文斗元素
2. 不以武力值决定胜负
3. 通过智谋、突发事件等创造有趣情节
4. 故事长度800-1500字
5. 有明确的胜负结果和获胜原因

返回JSON格式：
{
    "title": "对战标题",
    "story": "详细对战故事",
    "battle_summary": "战斗过程概要",
    "winner": "获胜角色名称",
    "reason": "获胜原因分析",
    "highlights": ["精彩片段1", "精彩片段2", "精彩片段3"]
}
```

## 5. 用户界面设计

### 5.1 界面层次结构

```mermaid
graph TD
    A[主页面] --> B[角色创建]
    A --> C[角色库]
    A --> D[设置]
    
    B --> B1[上传图片]
    B --> B2[生成立绘]
    B --> B3[角色设定]
    
    C --> C1[角色列表]
    C --> C2[角色对话]
    C --> C3[角色对战]
    
    B3 --> E[世界选择]
    E --> F[哈利波特世界]
    F --> G[冒险任务]
    G --> H[任务结果]
    H --> I[角色觉醒]
```

### 5.2 HTML模板设计

#### 5.2.1 选择题任务模板
```html
<div class="task-container magic-style">
    <div class="task-header">
        <h2 class="task-title">{{ task.title }}</h2>
        <div class="stage-indicator">关卡 {{ task.stage }}/15</div>
    </div>
    
    <div class="scenario-section">
        <div class="scenario-text">{{ task.scenario }}</div>
    </div>
    
    <div class="task-content">
        <p class="task-description">{{ task.task }}</p>
    </div>
    
    <div class="choices-container">
        {% for option in task.options %}
        <button class="choice-btn" data-choice="{{ loop.index }}">
            <span class="choice-letter">{{ ['A', 'B', 'C', 'D'][loop.index0] }}</span>
            <span class="choice-text">{{ option }}</span>
        </button>
        {% endfor %}
    </div>
    
    <div class="action-buttons">
        <button class="btn btn-secondary" onclick="goBack()">返回</button>
        <button class="btn btn-primary" onclick="goHome()">主页</button>
    </div>
</div>
```

#### 5.2.2 开放性问答模板
```html
<div class="task-container magic-style">
    <div class="task-header">
        <h2 class="task-title">{{ task.title }}</h2>
        <div class="stage-indicator">关卡 {{ task.stage }}/15</div>
    </div>
    
    <div class="scenario-section">
        <div class="scenario-text">{{ task.scenario }}</div>
    </div>
    
    <div class="task-content">
        <p class="task-description">{{ task.task }}</p>
    </div>
    
    <div class="response-section">
        <label for="player-response">你的回答：</label>
        <textarea id="player-response" class="response-input" 
                  placeholder="请详细描述你的决策和理由..."></textarea>
        <div class="char-counter">
            <span id="char-count">0</span>/500
        </div>
    </div>
    
    <div class="action-buttons">
        <button class="btn btn-success" onclick="submitResponse()">提交答案</button>
        <button class="btn btn-secondary" onclick="goBack()">返回</button>
        <button class="btn btn-primary" onclick="goHome()">主页</button>
    </div>
</div>
```

### 5.3 CSS样式设计

#### 5.3.1 魔法世界主题样式
```css
/* 魔法世界主题色彩变量 */
:root {
    --magic-primary: #2c1810;        /* 深棕色 */
    --magic-secondary: #8b4513;      /* 马鞍棕 */
    --magic-accent: #daa520;         /* 金色 */
    --magic-mystical: #4b0082;       /* 神秘紫 */
    --magic-dark: #1a0f0a;          /* 深色背景 */
    --magic-light: #f4e4c1;         /* 浅色文字 */
    --magic-gradient: linear-gradient(135deg, #2c1810, #8b4513, #daa520);
    --magic-glow: 0 0 20px rgba(218, 165, 32, 0.5);
}

/* 基础魔法风格 */
.magic-style {
    background: var(--magic-gradient);
    border: 2px solid var(--magic-accent);
    border-radius: 15px;
    box-shadow: var(--magic-glow);
    backdrop-filter: blur(10px);
    color: var(--magic-light);
    font-family: 'Cinzel', 'Georgia', serif;
}

/* 任务容器样式 */
.task-container {
    max-width: 900px;
    margin: 20px auto;
    padding: 30px;
    background: rgba(44, 24, 16, 0.9);
    border-radius: 20px;
    box-shadow: 0 10px 40px rgba(0, 0, 0, 0.3);
}

/* 选择按钮样式 */
.choice-btn {
    display: flex;
    align-items: center;
    width: 100%;
    margin: 10px 0;
    padding: 15px 20px;
    background: rgba(218, 165, 32, 0.1);
    border: 2px solid var(--magic-accent);
    border-radius: 10px;
    color: var(--magic-light);
    font-size: 16px;
    cursor: pointer;
    transition: all 0.3s ease;
}

.choice-btn:hover {
    background: rgba(218, 165, 32, 0.3);
    transform: translateY(-2px);
    box-shadow: 0 5px 20px rgba(218, 165, 32, 0.4);
}

.choice-letter {
    display: inline-block;
    width: 30px;
    height: 30px;
    background: var(--magic-accent);
    color: var(--magic-dark);
    text-align: center;
    line-height: 30px;
    border-radius: 50%;
    margin-right: 15px;
    font-weight: bold;
}

/* 响应式设计 */
@media (max-width: 768px) {
    .task-container {
        margin: 10px;
        padding: 20px;
    }
    
    .choice-btn {
        padding: 12px 15px;
        font-size: 14px;
    }
}
```

## 6. AI服务集成

### 6.1 OpenRouter API集成架构

```mermaid
graph TB
    A[Flask应用] --> B[AI服务管理器]
    B --> C[API密钥管理]
    B --> D[请求队列管理]
    B --> E[响应处理器]
    
    C --> F[加密存储]
    D --> G[请求限流]
    D --> H[重试机制]
    
    E --> I[JSON解析]
    E --> J[错误处理]
    E --> K[响应验证]
    
    L[OpenRouter API] --> B
```

### 6.2 AI服务接口设计

```python
import aiohttp
import asyncio
import json
from typing import Dict, List, Optional

class AIService:
    def __init__(self, api_key: str, base_url: str = "https://openrouter.ai/api/v1"):
        self.api_key = api_key
        self.base_url = base_url
        self.default_model = "openai/gpt-3.5-turbo"
        self.session = None
    
    async def initialize(self):
        """初始化异步会话"""
        self.session = aiohttp.ClientSession()
    
    async def generate_task(self, 
                          character_background: str,
                          chat_history: List[Dict],
                          current_stage: int) -> Dict:
        """生成冒险任务"""
        prompt = self._build_task_prompt(character_background, chat_history, current_stage)
        response = await self._call_api(prompt)
        return self._parse_task_response(response)
    
    async def generate_portrait(self, character_description: str) -> str:
        """生成角色立绘"""
        prompt = self._build_portrait_prompt(character_description)
        response = await self._call_api(prompt, model="dall-e-3")
        return response.get("image_url", "")
    
    async def judge_character_consistency(self,
                                        background: str,
                                        decisions: List[Dict]) -> Dict:
        """判断角色行为一致性"""
        prompt = self._build_judgment_prompt(background, decisions)
        response = await self._call_api(prompt)
        return self._parse_judgment_response(response)
    
    async def generate_battle_story(self,
                                  character_a: Dict,
                                  character_b: Dict) -> Dict:
        """生成对战故事"""
        prompt = self._build_battle_prompt(character_a, character_b)
        response = await self._call_api(prompt)
        return self._parse_battle_response(response)
    
    async def chat_with_character(self,
                                character_prompt: str,
                                user_message: str,
                                chat_history: List[Dict]) -> str:
        """与觉醒角色对话"""
        messages = self._build_chat_messages(character_prompt, user_message, chat_history)
        response = await self._call_api(messages)
        return response.get("content", "")
    
    async def _call_api(self, prompt: str, model: str = None) -> Dict:
        """调用OpenRouter API"""
        if not self.session:
            await self.initialize()
        
        headers = {
            "Authorization": f"Bearer {self.api_key}",
            "Content-Type": "application/json",
            "HTTP-Referer": "http://localhost:5000",
            "X-Title": "AI异世界冒险游戏"
        }
        
        data = {
            "model": model or self.default_model,
            "messages": [{"role": "user", "content": prompt}],
            "temperature": 0.7,
            "max_tokens": 2000
        }
        
        try:
            async with self.session.post(
                f"{self.base_url}/chat/completions",
                headers=headers,
                json=data
            ) as response:
                if response.status == 200:
                    result = await response.json()
                    return result["choices"][0]["message"]
                else:
                    raise APIError(f"API调用失败: {response.status}")
        except Exception as e:
            raise APIError(f"网络请求失败: {str(e)}")
    
    def _build_task_prompt(self, background: str, history: List[Dict], stage: int) -> str:
        """构建任务生成Prompt"""
        return f"""
        请你扮演一个专业的游戏主持人，与我进行一场沉浸式的、多选择的文字冒险游戏。

        游戏核心设定：
        - 游戏名称：《重生到哈利波特的魔法世界》
        - 世界观：我（主角）是一个失忆的、玩家自创的角色
        - 主角设定：穿越到魔法世界的失忆者

        当前游戏状态：
        - 角色背景：{background}
        - 当前关卡：{stage}/15
        - 对话历史：{json.dumps(history, ensure_ascii=False)}

        请生成下一个任务，返回JSON格式：
        {{
            "stage": {stage},
            "title": "任务标题",
            "scenario": "场景描述",
            "task": "任务内容",
            "type": "choice" 或 "open",
            "options": ["选项A", "选项B", "选项C", "选项D"] (仅choice类型)
        }}
        """
    
    async def close(self):
        """关闭会话"""
        if self.session:
            await self.session.close()

class APIError(Exception):
    """API异常类"""
    pass
```

### 6.3 错误处理与重试机制

```mermaid
flowchart TD
    A[API调用] --> B{调用成功?}
    B -->|是| C[解析响应]
    B -->|否| D[错误类型判断]
    D --> E{网络错误?}
    D --> F{API限额?}
    D --> G{认证错误?}
    D --> H{其他错误?}
    
    E -->|是| I[指数退避重试]
    F -->|是| J[显示限额提示]
    G -->|是| K[提示检查API Key]
    H -->|是| L[记录错误日志]
    
    I --> M{重试次数<3?}
    M -->|是| A
    M -->|否| N[返回错误]
    
    J --> O[等待重置时间]
    K --> P[跳转设置页面]
    L --> N
```

## 7. 服务层设计

### 7.1 角色管理服务

```python
import os
import json
import uuid
from datetime import datetime
from PIL import Image
from models.character import Character
from models.database import db
from services.ai_service import AIService
from utils.validators import validate_image, validate_text

class CharacterService:
    def __init__(self, ai_service: AIService):
        self.ai_service = ai_service
        self.upload_path = "static/uploads/characters"
        self.allowed_extensions = {'png', 'jpg', 'jpeg', 'gif'}
    
    async def create_character(self, character_data: Dict, image_file) -> Character:
        """创建新角色"""
        # 验证输入数据
        self._validate_character_data(character_data)
        
        # 处理角色图片
        image_path = await self._save_character_image(image_file)
        
        # 生成角色立绘（如果选择AI生成）
        portrait_path = None
        if character_data.get('generate_portrait'):
            portrait_path = await self._generate_character_portrait(
                character_data['name'], 
                character_data['background_story'],
                image_path
            )
        elif character_data.get('portrait_file'):
            portrait_path = await self._save_portrait_image(character_data['portrait_file'])
        
        # 创建角色记录
        character = Character(
            name=character_data['name'],
            image_path=image_path,
            portrait_path=portrait_path,
            background_story=character_data['background_story'],
            personality_settings=character_data['personality_settings'],
            is_awakened=False,
            created_at=datetime.now()
        )
        
        db.session.add(character)
        db.session.commit()
        
        return character
    
    async def _save_character_image(self, image_file) -> str:
        """保存角色图片"""
        if not image_file or not self._allowed_file(image_file.filename):
            raise ValueError("无效的图片文件")
        
        # 生成唯一文件名
        file_id = str(uuid.uuid4())
        filename = f"{file_id}.jpg"
        file_path = os.path.join(self.upload_path, filename)
        
        # 确保目录存在
        os.makedirs(os.path.dirname(file_path), exist_ok=True)
        
        # 压缩并保存图片
        image = Image.open(image_file)
        image = image.convert('RGB')
        image.thumbnail((800, 800), Image.Resampling.LANCZOS)
        image.save(file_path, 'JPEG', quality=85)
        
        return file_path
    
    async def _generate_character_portrait(self, name: str, background: str, image_path: str) -> str:
        """AI生成角色立绘"""
        try:
            portrait_description = f"角色名称：{name}\n背景设定：{background}"
            portrait_url = await self.ai_service.generate_portrait(portrait_description)
            
            if portrait_url:
                # 下载并保存生成的立绘
                portrait_path = await self._download_and_save_portrait(portrait_url, name)
                return portrait_path
        except Exception as e:
            print(f"立绘生成失败: {e}")
        
        return None
    
    def get_character_library(self, user_id: int = None) -> List[Character]:
        """获取角色库"""
        query = Character.query.filter_by(is_awakened=True)
        if user_id:
            query = query.filter_by(user_id=user_id)
        return query.order_by(Character.created_at.desc()).all()
    
    def get_character_by_id(self, character_id: int) -> Character:
        """根据ID获取角色"""
        return Character.query.get_or_404(character_id)
    
    def _validate_character_data(self, data: Dict):
        """验证角色数据"""
        required_fields = ['name', 'background_story', 'personality_settings']
        for field in required_fields:
            if not data.get(field):
                raise ValueError(f"缺少必填字段: {field}")
        
        if len(data['name']) > 50:
            raise ValueError("角色名称过长")
        
        if len(data['background_story']) > 2000:
            raise ValueError("背景故事过长")
    
    def _allowed_file(self, filename: str) -> bool:
        """检查文件扩展名"""
        return '.' in filename and \
               filename.rsplit('.', 1)[1].lower() in self.allowed_extensions
```

### 7.2 冒险流程服务

```python
import json
from typing import Dict, List
from datetime import datetime
from models.adventure import AdventureLog
from models.character import Character
from models.database import db
from services.ai_service import AIService

class AdventureService:
    def __init__(self, ai_service: AIService):
        self.ai_service = ai_service
        self.max_stages = 15
        self.worlds = {
            'harry_potter': '哈利波特魔法世界'
        }
    
    async def start_adventure(self, character_id: int, world_name: str) -> AdventureLog:
        """开始冒险"""
        character = Character.query.get_or_404(character_id)
        
        # 创建冒险记录
        adventure = AdventureLog(
            character_id=character_id,
            world_name=world_name,
            chat_history="[]",
            decisions_log="[]",
            start_time=datetime.now(),
            is_completed=False,
            is_successful=False
        )
        
        db.session.add(adventure)
        db.session.commit()
        
        return adventure
    
    async def get_next_task(self, adventure_id: int, current_stage: int = 1) -> Dict:
        """获取下一个任务"""
        adventure = AdventureLog.query.get_or_404(adventure_id)
        character = Character.query.get(adventure.character_id)
        
        # 解析历史记录
        chat_history = json.loads(adventure.chat_history or "[]")
        
        # 调用AI生成任务
        task = await self.ai_service.generate_task(
            character_background=character.background_story,
            chat_history=chat_history,
            current_stage=current_stage
        )
        
        return task
    
    async def submit_decision(self, adventure_id: int, stage: int, 
                            decision_type: str, decision_content: str) -> bool:
        """提交决策"""
        adventure = AdventureLog.query.get_or_404(adventure_id)
        
        # 更新决策记录
        decisions = json.loads(adventure.decisions_log or "[]")
        decisions.append({
            "stage": stage,
            "type": decision_type,
            "content": decision_content,
            "timestamp": datetime.now().isoformat()
        })
        adventure.decisions_log = json.dumps(decisions, ensure_ascii=False)
        
        # 更新对话历史
        chat_history = json.loads(adventure.chat_history or "[]")
        chat_history.append({
            "role": "user",
            "content": decision_content,
            "stage": stage
        })
        adventure.chat_history = json.dumps(chat_history, ensure_ascii=False)
        
        db.session.commit()
        
        # 检查是否完成所有关卡
        if stage >= self.max_stages:
            return await self._complete_adventure(adventure_id)
        
        return True
    
    async def _complete_adventure(self, adventure_id: int) -> bool:
        """完成冒险并判断觉醒"""
        adventure = AdventureLog.query.get_or_404(adventure_id)
        character = Character.query.get(adventure.character_id)
        
        # 调用AI判断角色一致性
        decisions = json.loads(adventure.decisions_log)
        judgment = await self.ai_service.judge_character_consistency(
            background=character.background_story,
            decisions=decisions
        )
        
        # 更新冒险记录
        adventure.is_completed = True
        adventure.is_successful = judgment.get('is_consistent', False)
        adventure.consistency_score = judgment.get('consistency_score', 0.0)
        adventure.end_time = datetime.now()
        
        # 如果觉醒成功，更新角色状态并生成system prompt
        if adventure.is_successful:
            character.is_awakened = True
            character.system_prompt = self._generate_character_prompt(
                character, adventure, judgment
            )
        
        db.session.commit()
        
        return adventure.is_successful
    
    def _generate_character_prompt(self, character: Character, 
                                 adventure: AdventureLog, judgment: Dict) -> str:
        """生成觉醒角色的system prompt"""
        decisions = json.loads(adventure.decisions_log)
        adventure_summary = self._summarize_adventure(decisions)
        
        prompt = f"""
        你是{character.name}，一个刚刚在哈利波特魔法世界中觉醒记忆的角色。

        角色背景：
        {character.background_story}

        性格特点：
        {character.personality_settings}

        冒险经历概要：
        {adventure_summary}

        觉醒分析：
        {judgment.get('feedback', '')}

        当前状态：
        - 刚刚觉醒，对玩家充满感激
        - 保留了在魔法世界的所有记忆
        - 可以回忆和讨论冒险中的具体经历
        - 展现符合背景设定的知识和价值观

        对话要求：
        1. 始终保持角色设定的一致性
        2. 感谢玩家帮助觉醒记忆
        3. 可以分享冒险中的感受和思考
        4. 表达对未来的期待
        5. 语言风格符合角色背景
        """
        
        return prompt.strip()
    
    def _summarize_adventure(self, decisions: List[Dict]) -> str:
        """总结冒险经历"""
        summary_parts = []
        for decision in decisions:
            stage = decision.get('stage', 0)
            content = decision.get('content', '')
            summary_parts.append(f"第{stage}关：{content[:100]}...")
        
        return "\n".join(summary_parts)
    
    def get_adventure_by_id(self, adventure_id: int) -> AdventureLog:
        """根据ID获取冒险记录"""
        return AdventureLog.query.get_or_404(adventure_id)
    
    def get_character_adventures(self, character_id: int) -> List[AdventureLog]:
        """获取角色的冒险历史"""
        return AdventureLog.query.filter_by(character_id=character_id)\
                                .order_by(AdventureLog.start_time.desc()).all()
```

## 8. 配置与安全

### 8.1 应用配置管理

```python
import os
from cryptography.fernet import Fernet

class Config:
    # Flask基础配置
    SECRET_KEY = os.environ.get('SECRET_KEY') or 'your-secret-key-here'
    
    # 数据库配置
    SQLALCHEMY_DATABASE_URI = 'sqlite:///data/game.db'
    SQLALCHEMY_TRACK_MODIFICATIONS = False
    
    # 文件上传配置
    UPLOAD_FOLDER = 'static/uploads'
    MAX_CONTENT_LENGTH = 16 * 1024 * 1024  # 16MB
    ALLOWED_EXTENSIONS = {'png', 'jpg', 'jpeg', 'gif'}
    
    # AI服务配置
    OPENROUTER_API_URL = 'https://openrouter.ai/api/v1'
    DEFAULT_MODEL = 'openai/gpt-3.5-turbo'
    MAX_RETRIES = 3
    RETRY_DELAY = 1.0
    
    # 游戏配置
    MAX_ADVENTURE_STAGES = 15
    SESSION_TIMEOUT = 3600  # 1小时
    
    # 安全配置
    ENCRYPTION_KEY = os.environ.get('ENCRYPTION_KEY') or Fernet.generate_key()

class DevelopmentConfig(Config):
    DEBUG = True
    
class ProductionConfig(Config):
    DEBUG = False

config = {
    'development': DevelopmentConfig,
    'production': ProductionConfig,
    'default': DevelopmentConfig
}
```

### 8.2 API密钥安全存储

```python
from cryptography.fernet import Fernet
from models.user_config import UserConfig
from models.database import db

class SecurityService:
    def __init__(self, encryption_key: bytes):
        self.cipher_suite = Fernet(encryption_key)
    
    def encrypt_api_key(self, api_key: str) -> str:
        """加密API密钥"""
        encrypted_key = self.cipher_suite.encrypt(api_key.encode())
        return encrypted_key.decode()
    
    def decrypt_api_key(self, encrypted_key: str) -> str:
        """解密API密钥"""
        decrypted_key = self.cipher_suite.decrypt(encrypted_key.encode())
        return decrypted_key.decode()
    
    def save_user_config(self, api_key: str, model: str = None) -> UserConfig:
        """保存用户配置"""
        encrypted_key = self.encrypt_api_key(api_key)
        
        # 检查是否已存在配置
        config = UserConfig.query.first()
        if config:
            config.api_key = encrypted_key
            if model:
                config.preferred_model = model
        else:
            config = UserConfig(
                api_key=encrypted_key,
                preferred_model=model or 'openai/gpt-3.5-turbo'
            )
            db.session.add(config)
        
        db.session.commit()
        return config
    
    def get_user_config(self) -> UserConfig:
        """获取用户配置"""
        return UserConfig.query.first()
    
    def get_decrypted_api_key(self) -> str:
        """获取解密后的API密钥"""
        config = self.get_user_config()
        if config and config.api_key:
            return self.decrypt_api_key(config.api_key)
        return None
```

### 8.3 输入验证与过滤

```python
import re
import html
from typing import Tuple

class ValidationService:
    # 最大输入长度限制
    MAX_LENGTHS = {
        'character_name': 50,
        'background_story': 2000,
        'personality_settings': 1000,
        'user_response': 500,
        'api_key': 200
    }
    
    # 敏感词列表（示例）
    SENSITIVE_WORDS = [
        '政治敏感词', '暴力词汇', '不当内容'
    ]
    
    @classmethod
    def validate_character_name(cls, name: str) -> Tuple[bool, str]:
        """验证角色名称"""
        if not name or not name.strip():
            return False, "角色名称不能为空"
        
        name = name.strip()
        if len(name) > cls.MAX_LENGTHS['character_name']:
            return False, f"角色名称长度不能超过{cls.MAX_LENGTHS['character_name']}字符"
        
        # 检查特殊字符
        if not re.match(r'^[a-zA-Z0-9\u4e00-\u9fff\s_-]+$', name):
            return False, "角色名称包含非法字符"
        
        return True, name
    
    @classmethod
    def validate_background_story(cls, story: str) -> Tuple[bool, str]:
        """验证背景故事"""
        if not story or not story.strip():
            return False, "背景故事不能为空"
        
        story = story.strip()
        if len(story) > cls.MAX_LENGTHS['background_story']:
            return False, f"背景故事长度不能超过{cls.MAX_LENGTHS['background_story']}字符"
        
        # 敏感词检查
        if cls._contains_sensitive_words(story):
            return False, "背景故事包含不当内容"
        
        # HTML标签过滤
        cleaned_story = html.escape(story)
        
        return True, cleaned_story
    
    @classmethod
    def validate_user_response(cls, response: str) -> Tuple[bool, str]:
        """验证用户回答"""
        if not response or not response.strip():
            return False, "回答不能为空"
        
        response = response.strip()
        if len(response) > cls.MAX_LENGTHS['user_response']:
            return False, f"回答长度不能超过{cls.MAX_LENGTHS['user_response']}字符"
        
        # 敏感词检查
        if cls._contains_sensitive_words(response):
            return False, "回答包含不当内容"
        
        # HTML标签过滤
        cleaned_response = html.escape(response)
        
        return True, cleaned_response
    
    @classmethod
    def validate_api_key(cls, api_key: str) -> Tuple[bool, str]:
        """验证API密钥"""
        if not api_key or not api_key.strip():
            return False, "API密钥不能为空"
        
        api_key = api_key.strip()
        if len(api_key) > cls.MAX_LENGTHS['api_key']:
            return False, "API密钥格式错误"
        
        # 基本格式检查
        if not re.match(r'^[a-zA-Z0-9._-]+$', api_key):
            return False, "API密钥格式错误"
        
        return True, api_key
    
    @classmethod
    def _contains_sensitive_words(cls, text: str) -> bool:
        """检查是否包含敏感词"""
        text_lower = text.lower()
        for word in cls.SENSITIVE_WORDS:
            if word.lower() in text_lower:
                return True
        return False
    
    @classmethod
    def sanitize_filename(cls, filename: str) -> str:
        """清理文件名"""
        # 移除路径分隔符和特殊字符
        filename = re.sub(r'[^\w\s.-]', '', filename)
        filename = re.sub(r'[-\s]+', '-', filename)
        return filename[:100]  # 限制文件名长度
```

## 9. 测试策略

### 9.1 单元测试设计

```python
import unittest
import asyncio
from unittest.mock import patch, Mock
from services.ai_service import AIService
from services.character_service import CharacterService
from services.adventure_service import AdventureService

class TestAIService(unittest.TestCase):
    def setUp(self):
        self.ai_service = AIService("test_api_key")
    
    @patch('aiohttp.ClientSession.post')
    async def test_generate_task_success(self, mock_post):
        """测试任务生成成功"""
        # 模拟API响应
        mock_response = Mock()
        mock_response.status = 200
        mock_response.json = Mock(return_value={
            "choices": [{
                "message": {
                    "content": '{"stage": 1, "title": "测试任务", "type": "choice"}'
                }
            }]
        })
        mock_post.return_value.__aenter__.return_value = mock_response
        
        result = await self.ai_service.generate_task(
            character_background="测试背景",
            chat_history=[],
            current_stage=1
        )
        
        self.assertEqual(result["stage"], 1)
        self.assertEqual(result["title"], "测试任务")
    
    async def test_api_error_handling(self):
        """测试API错误处理"""
        with patch('aiohttp.ClientSession.post') as mock_post:
            mock_response = Mock()
            mock_response.status = 429  # 限流错误
            mock_post.return_value.__aenter__.return_value = mock_response
            
            with self.assertRaises(Exception):
                await self.ai_service.generate_task("", [], 1)

class TestCharacterService(unittest.TestCase):
    def setUp(self):
        self.ai_service = Mock()
        self.character_service = CharacterService(self.ai_service)
    
    def test_validate_character_data_success(self):
        """测试角色数据验证成功"""
        valid_data = {
            "name": "测试角色",
            "background_story": "这是一个测试角色的背景故事",
            "personality_settings": "开朗、勇敢"
        }
        
        # 应该不抛出异常
        self.character_service._validate_character_data(valid_data)
    
    def test_validate_character_data_missing_fields(self):
        """测试角色数据验证缺少字段"""
        invalid_data = {
            "name": "测试角色"
            # 缺少必填字段
        }
        
        with self.assertRaises(ValueError):
            self.character_service._validate_character_data(invalid_data)
    
    def test_allowed_file_extensions(self):
        """测试文件扩展名检查"""
        self.assertTrue(self.character_service._allowed_file("test.jpg"))
        self.assertTrue(self.character_service._allowed_file("test.png"))
        self.assertFalse(self.character_service._allowed_file("test.txt"))
        self.assertFalse(self.character_service._allowed_file("test"))

class TestValidationService(unittest.TestCase):
    def test_character_name_validation(self):
        """测试角色名称验证"""
        # 有效名称
        valid, result = ValidationService.validate_character_name("哈利波特")
        self.assertTrue(valid)
        self.assertEqual(result, "哈利波特")
        
        # 空名称
        valid, result = ValidationService.validate_character_name("")
        self.assertFalse(valid)
        
        # 过长名称
        long_name = "a" * 100
        valid, result = ValidationService.validate_character_name(long_name)
        self.assertFalse(valid)
    
    def test_background_story_validation(self):
        """测试背景故事验证"""
        # 有效故事
        valid_story = "这是一个有趣的角色背景故事"
        valid, result = ValidationService.validate_background_story(valid_story)
        self.assertTrue(valid)
        
        # 空故事
        valid, result = ValidationService.validate_background_story("")
        self.assertFalse(valid)

if __name__ == '__main__':
    # 运行异步测试
    def run_async_test(test_func):
        loop = asyncio.get_event_loop()
        loop.run_until_complete(test_func())
    
    unittest.main()
```

## 10. 部署与运行

### 10.1 一键启动脚本

```python
# run_game.py
import os
import sys
import subprocess
import webbrowser
import time
import threading
from pathlib import Path

def check_python_version():
    """检查Python版本"""
    if sys.version_info < (3, 8):
        print("❌ 需要Python 3.8或更高版本")
        print(f"当前版本: {sys.version}")
        input("按回车键退出...")
        sys.exit(1)
    print(f"✅ Python版本检查通过: {sys.version}")

def install_dependencies():
    """安装依赖包"""
    try:
        import flask, requests, Pillow, cryptography
        print("✅ 依赖包检查通过")
    except ImportError:
        print("📦 正在安装依赖包...")
        try:
            subprocess.run([
                sys.executable, "-m", "pip", "install", "-r", "requirements.txt"
            ], check=True, capture_output=True)
            print("✅ 依赖包安装成功")
        except subprocess.CalledProcessError as e:
            print(f"❌ 依赖包安装失败: {e}")
            input("按回车键退出...")
            sys.exit(1)

def initialize_database():
    """初始化数据库"""
    if not Path("data/game.db").exists():
        print("🗄️ 正在创建数据库...")
        try:
            from models.database import init_db
            init_db()
            print("✅ 数据库创建成功")
        except Exception as e:
            print(f"❌ 数据库创建失败: {e}")
            input("按回车键退出...")
            sys.exit(1)
    else:
        print("✅ 数据库已存在")

def create_directories():
    """创建必要目录"""
    directories = [
        "static/uploads/characters",
        "static/uploads/portraits",
        "data",
        "logs"
    ]
    
    for directory in directories:
        Path(directory).mkdir(parents=True, exist_ok=True)
    
    print("✅ 目录结构创建完成")

def open_browser():
    """延迟打开浏览器"""
    time.sleep(2)
    webbrowser.open('http://localhost:5000')

def print_welcome():
    """打印欢迎信息"""
    print("\n" + "="*60)
    print("🎮 AI异世界冒险游戏")
    print("="*60)
    print("🌐 游戏地址: http://localhost:5000")
    print("⚙️  首次使用请在设置中配置OpenRouter API Key")
    print("📱 支持Chrome、Firefox、Edge等现代浏览器")
    print("🛑 按Ctrl+C停止游戏服务器")
    print("="*60)

def start_server():
    """启动Flask服务器"""
    try:
        from app import create_app
        app = create_app()
        
        # 在新线程中打开浏览器
        threading.Thread(target=open_browser, daemon=True).start()
        
        # 启动Flask应用
        app.run(host='localhost', port=5000, debug=False, use_reloader=False)
    
    except Exception as e:
        print(f"❌ 服务器启动失败: {e}")
        input("按回车键退出...")

def main():
    """主函数"""
    try:
        print("🚀 正在启动AI异世界冒险游戏...")
        
        # 系统检查
        check_python_version()
        create_directories()
        install_dependencies()
        initialize_database()
        
        # 启动游戏
        print_welcome()
        start_server()
        
    except KeyboardInterrupt:
        print("\n👋 游戏服务器已停止，感谢游玩！")
    except Exception as e:
        print(f"❌ 程序运行出错: {e}")
        input("按回车键退出...")

if __name__ == '__main__':
    main()
```

### 10.2 依赖包配置

```txt
# requirements.txt
Flask==2.3.3
Flask-SQLAlchemy==3.0.5
requests==2.31.0
aiohttp==3.8.5
Pillow==10.0.0
cryptography==41.0.4
python-dotenv==1.0.0
Jinja2==3.1.2
Werkzeug==2.3.7
click==8.1.7
MarkupSafe==2.1.3
```

### 10.3 应用入口文件

```python
# app.py
import os
import asyncio
from flask import Flask, render_template, request, jsonify, redirect, url_for, flash
from flask_sqlalchemy import SQLAlchemy
from config import config
from models.database import init_db, db
from services.ai_service import AIService
from services.character_service import CharacterService
from services.adventure_service import AdventureService
from services.security_service import SecurityService
from utils.validators import ValidationService

def create_app(config_name='default'):
    """应用工厂函数"""
    app = Flask(__name__)
    app.config.from_object(config[config_name])
    
    # 初始化数据库
    db.init_app(app)
    
    # 创建应用上下文
    with app.app_context():
        init_db()
    
    # 初始化服务
    security_service = SecurityService(app.config['ENCRYPTION_KEY'])
    
    @app.route('/')
    def index():
        """主页"""
        return render_template('index.html')
    
    @app.route('/character/create', methods=['GET', 'POST'])
    def create_character():
        """创建角色"""
        if request.method == 'POST':
            try:
                # 获取表单数据
                character_data = {
                    'name': request.form.get('name'),
                    'background_story': request.form.get('background_story'),
                    'personality_settings': request.form.get('personality_settings'),
                    'generate_portrait': request.form.get('generate_portrait') == 'on'
                }
                
                # 验证数据
                for field in ['name', 'background_story', 'personality_settings']:
                    validator_method = getattr(ValidationService, f'validate_{field}')
                    valid, result = validator_method(character_data[field])
                    if not valid:
                        flash(result, 'error')
                        return render_template('character/create.html')
                    character_data[field] = result
                
                # 获取上传的图片
                image_file = request.files.get('character_image')
                if not image_file or image_file.filename == '':
                    flash('请上传角色图片', 'error')
                    return render_template('character/create.html')
                
                # 获取AI服务
                api_key = security_service.get_decrypted_api_key()
                if not api_key:
                    flash('请先在设置中配置API Key', 'error')
                    return redirect(url_for('settings'))
                
                ai_service = AIService(api_key)
                character_service = CharacterService(ai_service)
                
                # 异步创建角色
                loop = asyncio.new_event_loop()
                asyncio.set_event_loop(loop)
                character = loop.run_until_complete(
                    character_service.create_character(character_data, image_file)
                )
                loop.close()
                
                flash('角色创建成功！', 'success')
                return redirect(url_for('select_world', character_id=character.id))
                
            except Exception as e:
                flash(f'角色创建失败: {str(e)}', 'error')
                return render_template('character/create.html')
        
        return render_template('character/create.html')
    
    @app.route('/character/library')
    def character_library():
        """角色库"""
        character_service = CharacterService(None)
        characters = character_service.get_character_library()
        return render_template('character/library.html', characters=characters)
    
    @app.route('/adventure/select_world/<int:character_id>')
    def select_world(character_id):
        """选择世界"""
        character_service = CharacterService(None)
        character = character_service.get_character_by_id(character_id)
        return render_template('adventure/world_select.html', character=character)
    
    @app.route('/adventure/start/<int:character_id>/<world_name>')
    async def start_adventure(character_id, world_name):
        """开始冒险"""
        try:
            # 获取AI服务
            api_key = security_service.get_decrypted_api_key()
            if not api_key:
                flash('请先配置API Key', 'error')
                return redirect(url_for('settings'))
            
            ai_service = AIService(api_key)
            adventure_service = AdventureService(ai_service)
            
            # 开始冒险
            adventure = await adventure_service.start_adventure(character_id, world_name)
            
            return redirect(url_for('adventure_task', 
                                  adventure_id=adventure.id, stage=1))
        
        except Exception as e:
            flash(f'冒险启动失败: {str(e)}', 'error')
            return redirect(url_for('character_library'))
    
    @app.route('/adventure/<int:adventure_id>/stage/<int:stage>')
    async def adventure_task(adventure_id, stage):
        """冒险任务"""
        try:
            # 获取AI服务
            api_key = security_service.get_decrypted_api_key()
            ai_service = AIService(api_key)
            adventure_service = AdventureService(ai_service)
            
            # 获取任务
            task = await adventure_service.get_next_task(adventure_id, stage)
            
            # 根据任务类型选择模板
            if task.get('type') == 'choice':
                template = 'adventure/choice_task.html'
            else:
                template = 'adventure/open_task.html'
            
            return render_template(template, 
                                 task=task, 
                                 adventure_id=adventure_id,
                                 stage=stage)
        
        except Exception as e:
            flash(f'任务加载失败: {str(e)}', 'error')
            return redirect(url_for('character_library'))
    
    @app.route('/settings', methods=['GET', 'POST'])
    def settings():
        """设置页面"""
        if request.method == 'POST':
            api_key = request.form.get('api_key')
            model = request.form.get('model', 'openai/gpt-3.5-turbo')
            
            # 验证API Key
            valid, result = ValidationService.validate_api_key(api_key)
            if not valid:
                flash(result, 'error')
                return render_template('settings/config.html')
            
            try:
                security_service.save_user_config(api_key, model)
                flash('设置保存成功！', 'success')
            except Exception as e:
                flash(f'设置保存失败: {str(e)}', 'error')
        
        # 获取当前配置
        config = security_service.get_user_config()
        return render_template('settings/config.html', config=config)
    
    @app.errorhandler(404)
    def not_found_error(error):
        return render_template('errors/404.html'), 404
    
    @app.errorhandler(500)
    def internal_error(error):
        return render_template('errors/500.html'), 500
    
    return app

if __name__ == '__main__':
    app = create_app()
    app.run(debug=True)
```

游戏设计文档已经完成！这是一个完整的AI异世界冒险游戏开发设计，包含了角色创建、冒险系统、AI集成、安全配置和部署方案等所有核心模块。