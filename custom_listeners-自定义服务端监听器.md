> 启用此项需使用启动方式2  
> 可把此页发送给AI，让AI生成  

# 规则配置说明

## 基础规则参数解释

| 参数 | 说明 |
|------|------|
| `name` | 规则唯一标识符（用于日志记录和管理） |
| `description` | 规则的详细描述 |
| `enabled` | 是否启用此规则 (true/false) |
| `pattern` | Python正则表达式 |
| `qq_message` | 匹配时向QQ群发送的消息 |
| `server_command` | 匹配时向服务端执行的指令 |

## 高级规则参数解释

| 参数 | 说明 | 默认值 |
|------|------|--------|
| `case_sensitive` | 是否大小写敏感 | false |
| `trigger_limit` | 触发次数限制 (0=无限制) | 0 |
| `trigger_cooldown` | 冷却时间(秒) (0=无冷却) | 0 |
| `daily_limit` | 每日触发限制 (0=无限制) | 0 |
| `conditions` | 执行条件列表 | - |

## 限制说明

- `qq_message` 和 `server_command` 至少需要配置一个（不能同时为空）
- `pattern` 是必需的，且必须是有效的正则表达式
- 支持无限个规则

---

## 占位符系统说明

### 基础占位符

在消息和指令中使用：

| 占位符 | 说明 |
|--------|------|
| `{match}` | 完整匹配内容 |
| `{group1}` | 正则中第1个 `(...)` 捕获的内容 |
| `{group2}` | 正则中第2个 `(...)` 捕获的内容 |
| `{group3}` | 依此类推... |
| `{match_full}` | 同 `{match}` |

### 系统信息占位符

| 占位符 | 说明 |
|--------|------|
| `{timestamp}` | 当前完整时间 (格式: YYYY-MM-DD HH:MM:SS) |
| `{date}` | 当前日期 (格式: YYYY-MM-DD) |
| `{time}` | 当前时间 (格式: HH:MM:SS) |
| `{weekday}` | 星期几 (周一-周日) |
| `{server_tps}` | 服务器TPS (每秒刻数) |
| `{player_count}` | 在线玩家数量 |
| `{memory_usage}` | 内存使用率百分比 |
| `{rule_name}` | 当前规则名称 |
| `{match_count}` | 该规则的总匹配次数 |
| `{trigger_today}` | 该规则今天的触发次数 |
| `{prev_match_time}` | 上次匹配时间 |

### 函数式占位符

支持嵌套和复杂逻辑：

| 函数 | 说明 |
|------|------|
| `{upper(text)}` | 将文本转换为大写 |
| `{lower(text)}` | 将文本转换为小写 |
| `{substr(text, start, end)}` | 截取文本子串 (从start到end) |
| `{repeat(text, count)}` | 重复文本指定次数 |
| `{replace(text, old, new)}` | 替换文本中的内容 |
| `{length(text)}` | 获取文本长度 |
| `{trim(text)}` | 去除文本首尾空格 |
| `{contains(text, substr)}` | 检查文本是否包含子串 |
| `{startsWith(text, prefix)}` | 检查文本是否以指定前缀开头 |
| `{endsWith(text, suffix)}` | 检查文本是否以指定后缀结尾 |
| `{if(cond, true, false)}` | 条件判断 (cond为真返回true，否则返回false) |
| `{split(text, sep)}` | 按分隔符分割文本 |
| `{join(sep, list)}` | 用分隔符连接列表 |

---

## 条件配置说明

### 配置格式

```yaml
conditions:
  - type: "条件类型"
    params:
      参数1: 值1
      参数2: 值2
```

### 支持的条件类型

#### 1. 时间范围条件 (time_range)

**作用**: 只在指定时间范围内触发规则

**参数**:
- `start`: "HH:MM"  # 开始时间 (24小时制)
- `end`: "HH:MM"    # 结束时间 (24小时制)

**示例**:
```yaml
- type: "time_range"
  params:
    start: "08:00"
    end: "22:00"
```

#### 2. 玩家在线条件 (player_online)

**作用**: 根据玩家在线状态决定是否触发

**参数**:
- `require`: true/false  # true=需要玩家在线, false=需要无玩家在线

**示例**:
```yaml
- type: "player_online"
  params:
    require: true
```

#### 3. 服务器TPS条件 (server_tps)

**作用**: 根据服务器TPS性能决定是否触发

**参数**:
- `min_tps`: 数值  # 最小TPS值
- `max_tps`: 数值  # 最大TPS值

**示例**:
```yaml
- type: "server_tps"
  params:
    min_tps: 10.0
    max_tps: 20.0
```

#### 4. 内存使用条件 (memory_usage)

**作用**: 根据内存使用率决定是否触发

**参数**:
- `max_usage`: 数值  # 最大内存使用率百分比

**示例**:
```yaml
- type: "memory_usage"
  params:
    max_usage: 80.0
```

#### 5. 重复间隔条件 (repeat_interval)

**作用**: 防止规则频繁触发

**参数**:
- `interval`: 秒数  # 最小触发间隔

**示例**:
```yaml
- type: "repeat_interval"
  params:
    interval: 300  # 5分钟
```

#### 6. 星期几条件 (weekday)

**作用**: 只在特定日期触发

**参数**:
- `weekdays`: [0,1,2,3,4]  # 0=周一, 6=周日

**示例**:
```yaml
- type: "weekday"
  params:
    weekdays: [0, 1, 2, 3, 4]  # 周一到周五
```

---

## 正则表达式说明

### 常用元字符

| 元字符 | 说明 |
|--------|------|
| `\\w` | 单词字符 [a-zA-Z0-9_] |
| `\\d` | 数字 [0-9] |
| `\\s` | 空白字符 (空格、制表符、换行等) |
| `\\S` | 非空白字符 |
| `.` | 任意单个字符 (除了换行符) |
| `.*` | 任意字符序列 (0个或多个) |
| `.+` | 任意字符序列 (1个或多个) |
| `.?` | 任意字符序列 (0个或1个) |

### 分组和捕获

| 语法 | 说明 |
|------|------|
| `(...)` | 捕获分组 (可在占位符中使用 {group1} 等引用) |
| `(?:...)` | 非捕获分组 (不保存匹配内容) |
| `\|` | 或关系 |

### 数量限定

| 限定符 | 说明 |
|--------|------|
| `*` | 0次或多次 |
| `+` | 1次或多次 |
| `?` | 0次或1次 |
| `{n}` | 恰好n次 |
| `{n,}` | 至少n次 |
| `{n,m}` | n到m次 |