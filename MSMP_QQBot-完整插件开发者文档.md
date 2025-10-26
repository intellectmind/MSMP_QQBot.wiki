# MSMP_QQBot 完整插件开发者文档

## 目录
1. [快速开始](#快速开始)
2. [插件结构](#插件结构)
3. [核心类 API](#核心类-api)
4. [PluginManager API](#pluginmanager-api)
5. [命令处理](#命令处理)
6. [事件系统](#事件系统)
7. [日志记录](#日志记录)
8. [上下文参数](#上下文参数)
9. [最佳实践](#最佳实践)
10. [完整示例](#完整示例)
11. [常见问题](#常见问题)

---

## 快速开始

### 最小可运行示例

创建 `plugins/hello.py`：

```python
from plugin_manager import BotPlugin

class HelloPlugin(BotPlugin):
    name = "Hello 插件"
    version = "1.0.0"
    author = "你"
    description = "一个简单的问候插件"
    
    async def on_load(self, plugin_manager):
        """插件加载时调用"""
        plugin_manager.register_command(
            command_name="hello",
            handler=self.handle_hello,
            names=["hello", "你好"],
            description="发送问候"
        )
        self.logger.info(f"{self.name} 已加载")
        return True
    
    async def on_unload(self):
        """插件卸载时调用"""
        self.logger.info(f"{self.name} 已卸载")
    
    async def handle_hello(self, **kwargs) -> str:
        """处理 hello 命令"""
        return "👋 你好！"
```

重启机器人后使用 `#hello` 命令。

---

## 插件结构

### 文件组织

```
plugins/
├── simple_plugin.py           # 单文件插件
├── complex_package/           # 多文件插件包
│   ├── __init__.py
│   ├── plugin.py              # 主插件文件
│   ├── utils.py               # 工具函数
│   ├── handlers.py            # 命令处理器
│   └── data/
│       └── config.json        # 配置文件
└── README.md                  # 说明文档
```

### 命名规范

- 使用小写和下划线: `player_coordinates.py`
- 避免中文文件名
- 有意义的命名: `server_monitor.py`、`economy_system.py`
- 主类名使用 PascalCase: `PlayerCoordinatesPlugin`

### 最小文件大小

单个插件文件通常包含：
- 1 个 BotPlugin 子类
- 2-10 个命令处理方法
- 必要的工具函数

---

## 核心类 API

### BotPlugin 类

所有插件必须继承此类。

#### 类属性

```python
class MyPlugin(BotPlugin):
    # 必需：插件元数据
    name: str = "插件名称"              # 用户可读的插件名
    version: str = "1.0.0"              # 语义版本号
    author: str = "作者名"              # 插件作者
    description: str = "插件描述"       # 简短描述
    
    # 自动提供（继承自 BotPlugin）
    logger: logging.Logger              # 日志对象
    config: dict = {}                   # 配置字典
    enabled: bool = True                # 插件启用状态
```

#### 实例方法

```python
class BotPlugin:
    
    def __init__(self, logger: logging.Logger):
        """
        初始化插件
        
        Args:
            logger: logging.Logger 日志对象
        """
        pass
    
    async def on_load(self, plugin_manager: 'PluginManager') -> bool:
        """
        插件加载时调用（必实现）
        
        在此方法中：
        - 初始化插件资源
        - 注册命令
        - 注册事件监听器
        - 加载配置
        
        Args:
            plugin_manager: PluginManager 实例
            
        Returns:
            bool: True 表示加载成功，False 表示加载失败
            
        Example:
            async def on_load(self, pm):
                pm.register_command(
                    "cmd",
                    self.handle_cmd,
                    names=["cmd"]
                )
                return True
        """
        pass
    
    async def on_unload(self):
        """
        插件卸载时调用（必实现）
        
        在此方法中：
        - 关闭数据库连接
        - 关闭文件句柄
        - 停止定时任务
        - 清理缓存
        
        Example:
            async def on_unload(self):
                if self.db:
                    self.db.close()
                self.logger.info("已清理资源")
        """
        pass
    
    async def on_config_reload(self, old_config: dict, new_config: dict):
        """
        配置文件重新加载时调用（可选实现）
        
        当配置文件更新时自动调用
        
        Args:
            old_config: 旧配置字典
            new_config: 新配置字典
            
        Example:
            async def on_config_reload(self, old, new):
                self.config.update(new.get('plugins', {}).get(self.name, {}))
                self.logger.info("配置已更新")
        """
        pass
```

---

## PluginManager API

### 主要接口

```python
class PluginManager:
    """插件管理器 - 在 on_load 中作为参数接收"""
    
    def register_command(
        self,
        command_name: str,                  # 命令内部标识（唯一）
        handler: Callable,                  # 异步处理函数
        names: List[str] = None,           # 命令名和别名列表
        admin_only: bool = False,          # 仅管理员可用
        description: str = "",             # 命令描述
        usage: str = "",                   # 使用说明
        cooldown: int = 0,                 # 冷却时间（秒）
        command_key: str = ""              # 配置键（可选）
    ) -> None:
        """
        注册命令
        
        Args:
            command_name: 命令的唯一标识符，用于内部引用
            handler: 异步处理函数，签名见下文
            names: 命令的所有别名，第一个作为主名称
            admin_only: True 时仅管理员可用
            description: 在 #help 中显示
            usage: 命令用法，如 "cmd <参数>"
            cooldown: 命令冷却时间，0 表示无冷却
            command_key: 用于配置文件禁用命令
        
        Example:
            pm.register_command(
                command_name="calc",
                handler=self.handle_calc,
                names=["calc", "计算"],
                description="计算两个数的和",
                usage="calc <num1> <num2>",
                cooldown=5
            )
        
        Raises:
            ValueError: 如果命令已存在
        """
        pass
    
    def register_event_listener(
        self,
        event_name: str,                    # 事件名称
        listener: Callable                  # 事件处理函数
    ) -> None:
        """
        注册事件监听器
        
        Args:
            event_name: 事件名称（见下文事件列表）
            listener: 事件处理函数，支持异步和同步
        
        Example:
            pm.register_event_listener("player_joined", self.on_player_join)
            
            async def on_player_join(self, player_name):
                self.logger.info(f"{player_name} 加入了游戏")
        """
        pass
    
    async def trigger_event(
        self,
        event_name: str,
        *args,
        **kwargs
    ) -> None:
        """
        触发事件（通常由系统调用，插件不需要调用）
        
        Args:
            event_name: 事件名称
            *args: 位置参数
            **kwargs: 关键字参数
        
        Example:
            await pm.trigger_event("custom_event", data=some_data)
        """
        pass
    
    def get_plugin(
        self,
        plugin_name: str
    ) -> Optional['BotPlugin']:
        """
        获取指定插件实例
        
        Args:
            plugin_name: 插件文件名（不含.py）
            
        Returns:
            BotPlugin 实例或 None
        
        Example:
            other_plugin = pm.get_plugin("player_coordinates")
            if other_plugin:
                data = other_plugin.some_shared_data
        """
        pass
    
    def get_all_plugins(self) -> Dict[str, 'BotPlugin']:
        """
        获取所有已加载的插件
        
        Returns:
            {插件名: 插件实例} 的字典
        
        Example:
            for name, plugin in pm.get_all_plugins().items():
                print(f"插件: {name} - {plugin.name}")
        """
        pass
    
    def get_plugin_info(
        self,
        plugin_name: str
    ) -> Optional[Dict[str, Any]]:
        """
        获取插件信息
        
        Args:
            plugin_name: 插件文件名
            
        Returns:
            {
                'name': '插件名称',
                'version': '1.0.0',
                'author': '作者',
                'description': '描述',
                'enabled': True
            }
        
        Example:
            info = pm.get_plugin_info("my_plugin")
            print(f"版本: {info['version']}")
        """
        pass
    
    def list_plugins(self) -> List[Dict[str, Any]]:
        """
        列出所有插件信息
        
        Returns:
            插件信息字典列表
        
        Example:
            for info in pm.list_plugins():
                print(info['name'], info['version'])
        """
        pass
```

---

## 命令处理

### 命令处理函数签名

```python
async def handle_command(
    self,
    # 基本参数
    command_text: str = "",             # 命令参数字符串，如 "arg1 arg2"
    user_id: int = 0,                   # 发送命令的 QQ 号
    group_id: int = 0,                  # 群组 ID（私聊时为 0）
    
    # 连接参数
    websocket = None,                   # WebSocket 连接对象
    is_private: bool = False,           # 是否是私聊
    
    # 上下文参数（可选）
    config_manager = None,              # 配置管理器
    rcon_client = None,                 # RCON 客户端
    msmp_client = None,                 # MSMP 客户端
    plugin_manager = None,              # 插件管理器
    connection_manager = None,          # 连接管理器
    
    **kwargs                            # 其他参数
) -> str:
    """
    返回要发送给用户的消息字符串
    返回 None 表示不回复
    """
    pass
```

### 完整的命令处理示例

```python
async def handle_calculate(
    self,
    command_text: str = "",
    user_id: int = 0,
    group_id: int = 0,
    config_manager = None,
    **kwargs
) -> str:
    """
    处理计算命令：calc <num1> <num2>
    """
    try:
        # 1. 输入验证
        parts = command_text.strip().split()
        if len(parts) < 2:
            return "❌ 用法: calc <数字1> <数字2>"
        
        # 2. 参数解析
        try:
            num1 = float(parts[0])
            num2 = float(parts[1])
        except ValueError:
            return "❌ 参数必须是数字"
        
        # 3. 权限检查
        if not config_manager.is_admin(user_id):
            return "❌ 权限不足：仅管理员可用"
        
        # 4. 执行业务逻辑
        result = num1 + num2
        
        # 5. 返回结果
        return f"✓ {num1} + {num2} = {result}"
    
    except Exception as e:
        self.logger.error(f"计算命令错误: {e}", exc_info=True)
        return f"❌ 发生错误: {e}"
```

---

## 事件系统

### 预定义事件

| 事件名 | 参数 | 说明 |
|------|------|------|
| `server_started` | 无 | 服务器启动完成 |
| `server_stopping` | 无 | 服务器停止 |
| `player_joined` | `player_name` | 玩家加入 |
| `player_left` | `player_name` | 玩家离开 |
| `config_reloaded` | `old_config`, `new_config` | 配置重新加载 |

### 事件监听示例

```python
async def on_load(self, plugin_manager):
    """注册事件监听器"""
    
    # 注册多个监听器
    plugin_manager.register_event_listener("player_joined", self.on_player_join)
    plugin_manager.register_event_listener("server_started", self.on_server_start)
    plugin_manager.register_event_listener("config_reloaded", self.on_config_reload)
    
    return True

async def on_player_join(self, player_name):
    """玩家加入事件"""
    self.logger.info(f"玩家 {player_name} 加入游戏")
    # 可在此执行欢迎逻辑

async def on_server_start(self):
    """服务器启动事件"""
    self.logger.info("服务器已启动")
    # 可在此执行初始化逻辑

async def on_config_reload(self, old_config, new_config):
    """配置重新加载事件"""
    self.config.update(new_config.get('plugins', {}).get(self.name, {}))
```

---

## 日志记录

### 使用 self.logger

```python
# 调试信息（仅在调试模式显示）
self.logger.debug("这是调试信息")

# 普通信息
self.logger.info("插件已启动")

# 警告信息
self.logger.warning("这是一个警告")

# 错误信息
self.logger.error("发生了错误")

# 错误信息（包含完整堆栈跟踪）
try:
    risky_operation()
except Exception as e:
    self.logger.error(f"操作失败: {e}", exc_info=True)

# 条件日志
if self.logger.isEnabledFor(logging.DEBUG):
    self.logger.debug("详细调试信息")
```

### 日志输出格式

```
2025-10-26 12:34:56,789 - INFO - 插件名: 消息内容
2025-10-26 12:34:56,789 - ERROR - 插件名: 错误信息
```

---

## 上下文参数

### config_manager - 配置管理器

```python
# 获取配置值
port = config_manager.get_rcon_port()
host = config_manager.get_rcon_host()
groups = config_manager.get_qq_groups()
admins = config_manager.get_qq_admins()

# 检查功能启用状态
if config_manager.is_rcon_enabled():
    # RCON 已启用
    pass

if config_manager.is_msmp_enabled():
    # MSMP 已启用
    pass

# 检查权限
if config_manager.is_admin(user_id):
    # 用户是管理员
    pass

# 获取其他配置
max_msg_len = config_manager.get_max_message_length()
debug_mode = config_manager.is_debug_mode()
```

### rcon_client - RCON 客户端

```python
# 检查连接状态
if rcon_client and rcon_client.is_connected():
    
    # 执行命令
    result = rcon_client.execute_command("list")
    
    # 获取玩家列表
    players = rcon_client.get_player_list()
    current = players.current_players
    maximum = players.max_players
    names = players.player_names  # ['Steve', 'Alex']
    
    # 停止服务器
    success = rcon_client.stop_server()

# 关闭连接
rcon_client.close()
```

### msmp_client - MSMP 客户端

```python
# 检查连接状态
if msmp_client and msmp_client.is_connected():
    
    # 执行异步操作
    try:
        # 获取服务器状态
        status = await msmp_client.get_server_status()
        version = status.get('version', {})
        
        # 获取玩家列表
        players = await msmp_client.get_player_list()
        
        # 执行命令
        result = await msmp_client.execute_command("say Hello")
        
        # 获取游戏规则
        rules = await msmp_client.get_game_rules()
        
    except Exception as e:
        self.logger.error(f"MSMP 操作失败: {e}")
```

### connection_manager - 连接管理器

```python
# 获取连接状态
status = await connection_manager.get_connection_status()
# {
#     'msmp_enabled': True,
#     'msmp_connected': True,
#     'rcon_enabled': True,
#     'rcon_connected': False,
#     'shutdown_mode': False
# }

# 获取优先客户端
client_type, client = await connection_manager.get_preferred_client()
# client_type: 'msmp' 或 'rcon'
# client: 对应的客户端实例

# 检查任一连接是否可用
is_any_connected = await connection_manager.is_any_connected()

# 执行命令（自动选择最佳客户端）
client_type, client = await connection_manager.ensure_connected()
if client:
    if client_type == 'rcon':
        result = client.execute_command("list")
    else:
        result = await client.execute_command("list")
```

### plugin_manager - 插件管理器

```python
# 获取其他插件（与插件间通信）
other = plugin_manager.get_plugin("player_coordinates")
if other:
    # 访问其他插件的公开属性
    shared_data = other.some_shared_data

# 列出所有插件
for info in plugin_manager.list_plugins():
    print(f"{info['name']} v{info['version']}")

# 触发自定义事件
await plugin_manager.trigger_event("my_event", arg1, arg2)
```

---

## 最佳实践

### 1. 错误处理

```python
async def handle_command(self, command_text: str = "", **kwargs) -> str:
    """总是处理异常"""
    try:
        # 命令逻辑
        return "✓ 成功"
    except ValueError as e:
        return f"❌ 参数错误: {e}"
    except PermissionError:
        return "❌ 权限不足"
    except Exception as e:
        self.logger.error(f"命令执行失败: {e}", exc_info=True)
        return "❌ 发生错误，请查看日志"
```

### 2. 输入验证

```python
def validate_command_input(self, command_text: str, min_args: int = 0, max_args: int = None):
    """验证命令输入"""
    parts = command_text.strip().split()
    
    if len(parts) < min_args:
        return None, f"❌ 参数不足，需要至少 {min_args} 个"
    
    if max_args and len(parts) > max_args:
        return None, f"❌ 参数过多，最多 {max_args} 个"
    
    return parts, None
```

### 3. 响应格式

统一使用以下格式：

```python
# 成功
return "✓ 操作成功\n详细信息..."

# 失败
return "❌ 操作失败\n原因..."

# 信息
return "ℹ️ 信息\n内容..."

# 警告
return "⚠️ 警告\n内容..."

# 提示
return "💡 提示\n内容..."
```

### 4. 资源管理

```python
async def on_load(self, plugin_manager):
    """初始化资源"""
    self.db = await self.init_database()
    self.timer = asyncio.create_task(self.background_task())
    return True

async def on_unload(self):
    """清理资源"""
    # 停止定时任务
    if self.timer:
        self.timer.cancel()
    
    # 关闭数据库
    if self.db:
        await self.db.close()
    
    # 清空缓存
    if hasattr(self, 'cache'):
        self.cache.clear()
    
    self.logger.info("资源已清理")
```

### 5. 配置支持

```python
async def on_config_reload(self, old_config, new_config):
    """支持配置热更新"""
    try:
        # 获取本插件的配置
        plugin_cfg = new_config.get('plugins', {}).get(self.name, {})
        self.config.update(plugin_cfg)
        
        # 应用新配置
        if 'debug' in self.config:
            self.debug_mode = self.config['debug']
        
        self.logger.info(f"{self.name} 配置已更新")
    except Exception as e:
        self.logger.error(f"配置更新失败: {e}")
```

### 6. 权限检查

```python
async def handle_admin_command(self, user_id: int = 0, config_manager = None, **kwargs) -> str:
    """检查管理员权限"""
    if not config_manager.is_admin(user_id):
        return "❌ 权限不足：仅管理员可用"
    
    # 执行管理员操作
    return "✓ 操作完成"
```

### 7. 异步操作

```python
async def handle_command(self, msmp_client = None, **kwargs) -> str:
    """处理异步操作"""
    if not msmp_client or not msmp_client.is_connected():
        return "❌ MSMP 未连接"
    
    try:
        # 使用 await 调用异步方法
        players = await msmp_client.get_player_list()
        return f"在线玩家: {players.current_players}"
    except Exception as e:
        self.logger.error(f"MSMP 操作失败: {e}")
        return f"❌ 操作失败: {e}"
```

---

## 完整示例

### 示例 1：计数器插件

```python
from plugin_manager import BotPlugin

class CounterPlugin(BotPlugin):
    name = "计数器"
    version = "1.0.0"
    author = "示例"
    description = "每个用户的计数器"
    
    async def on_load(self, plugin_manager):
        self.counters = {}
        
        plugin_manager.register_command(
            command_name="count",
            handler=self.handle_count,
            names=["count", "计数"],
            description="增加你的计数",
            usage="count"
        )
        
        plugin_manager.register_command(
            command_name="reset",
            handler=self.handle_reset,
            names=["reset", "重置"],
            admin_only=True,
            description="重置用户计数"
        )
        
        self.logger.info("计数器插件已加载")
        return True
    
    async def on_unload(self):
        self.counters.clear()
        self.logger.info("计数器插件已卸载")
    
    async def handle_count(self, user_id: int = 0, **kwargs) -> str:
        if user_id not in self.counters:
            self.counters[user_id] = 0
        
        self.counters[user_id] += 1
        return f"✓ 你的计数: {self.counters[user_id]}"
    
    async def handle_reset(self, command_text: str = "", config_manager = None, **kwargs) -> str:
        parts = command_text.strip().split()
        
        if not parts:
            self.counters.clear()
            return "✓ 已重置所有用户的计数"
        
        # 可以扩展为重置指定用户
        return "✓ 已重置"
```

### 示例 2：服务器监控插件

```python
import asyncio
from plugin_manager import BotPlugin

class ServerMonitorPlugin(BotPlugin):
    name = "服务器监控"
    version = "1.0.0"
    author = "示例"
    description = "定时监控服务器状态"
    
    async def on_load(self, plugin_manager):
        self.plugin_manager = plugin_manager
        self.running = True
        
        # 启动监控任务
        asyncio.create_task(self.monitor_loop())
        
        # 注册查询命令
        plugin_manager.register_command(
            command_name="status",
            handler=self.handle_status,
            names=["status", "状态"],
            description="获取服务器状态"
        )
        
        self.logger.info("服务器监控已启动")
        return True
    
    async def on_unload(self):
        self.running = False
        self.logger.info("服务器监控已停止")
    
    async def monitor_loop(self):
        """定时监控服务器"""
        while self.running:
            try:
                await asyncio.sleep(300)  # 每 5 分钟检查一次
                
                # 检查连接状态
                if self.plugin_manager:
                    await self.plugin_manager.trigger_event(
                        "server_check",
                        timestamp=asyncio.get_event_loop().time()
                    )
                    
            except Exception as e:
                self.logger.error(f"监控错误: {e}")
    
    async def handle_status(self, rcon_client = None, msmp_client = None, **kwargs) -> str:
        """获取服务器状态"""
        try:
            if rcon_client and rcon_client.is_connected():
                players = rcon_client.get_player_list()
                return f"✓ 在线玩家: {players.current_players}/{players.max_players}"
            
            if msmp_client and msmp_client.is_connected():
                status = await msmp_client.get_server_status()
                return "✓ MSMP 已连接"
            
            return "❌ 服务器未连接"
        except Exception as e:
            return f"❌ 查询失败: {e}"
```