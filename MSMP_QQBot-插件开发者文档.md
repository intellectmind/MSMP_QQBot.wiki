## 目录

- [快速开始](#快速开始)
- [插件生命周期](#插件生命周期)
- [BotPlugin 基类 API](#botplugin-基类-api)
- [PluginManager API](#pluginmanager-api)
- [命令系统 API](#命令系统-api)
- [事件系统 API](#事件系统-api)
- [配置系统 API](#配置系统-api)
- [日志系统 API](#日志系统-api)
- [高级功能](#高级功能)
- [完整示例](#完整示例)
- [常见问题](#常见问题)

---

## 快速开始

### 创建第一个插件

1. **在 `plugins/` 目录创建文件** `my_plugin.py`
2. **实现最小化插件**

```python
from plugin_manager import BotPlugin

class MyPlugin(BotPlugin):
    name = "My Plugin"
    version = "1.0.0"
    author = "Developer"
    description = "My first plugin"
    
    async def on_load(self, plugin_manager):
        """插件加载时调用"""
        self.logger.info(f"{self.name} 已加载")
        return True
    
    async def on_unload(self):
        """插件卸载时调用"""
        self.logger.info(f"{self.name} 已卸载")
```

3. **启动机器人** - 插件会自动加载

---

## 插件生命周期

```
创建插件文件
    ↓
on_load() → 初始化插件
    ↓
注册命令/事件
    ↓
插件运行中
    ↓
触发 on_config_reload() (可选)
    ↓
触发 on_reload() (热重载时)
    ↓
on_unload() → 清理资源
    ↓
卸载完成
```

---

## BotPlugin 基类 API

### 类属性

```python
class BotPlugin:
    # 插件元数据（所有属性都是必需的）
    name: str = "Plugin Name"              # 插件名称
    version: str = "1.0.0"                 # 版本号
    author: str = "Author"                 # 作者名
    description: str = "Description"       # 插件描述
    
    # 插件状态
    enabled: bool = True                   # 插件是否启用
    config: dict = {}                      # 插件配置字典
    logger: logging.Logger                 # 日志记录器（自动提供）
```

### 必需方法

#### `async def on_load(self, plugin_manager: 'PluginManager') -> bool`

**描述**: 插件加载时调用，用于初始化插件

**参数**:
- `plugin_manager` (PluginManager): 插件管理器实例

**返回值**:
- `bool`: 返回 `True` 表示加载成功，`False` 表示加载失败（会卸载该插件）

**示例**:
```python
async def on_load(self, plugin_manager):
    """插件加载时的初始化逻辑"""
    try:
        # 保存插件管理器引用
        self.plugin_manager = plugin_manager
        
        # 注册命令
        plugin_manager.register_command(
            command_name="mycommand",
            handler=self.handle_mycommand,
            names=["mycommand", "mc"]
        )
        
        # 初始化状态
        self.state = {"initialized": True}
        
        self.logger.info(f"{self.name} v{self.version} 已加载")
        return True
        
    except Exception as e:
        self.logger.error(f"加载插件失败: {e}", exc_info=True)
        return False
```

#### `async def on_unload(self) -> None`

**描述**: 插件卸载时调用，用于清理资源

**参数**: 无

**返回值**: 无

**示例**:
```python
async def on_unload(self):
    """插件卸载时的清理逻辑"""
    try:
        # 保存状态
        self.logger.info(f"保存状态: {self.state}")
        
        # 关闭连接
        if hasattr(self, 'connection'):
            await self.connection.close()
        
        self.logger.info(f"{self.name} 已卸载")
        
    except Exception as e:
        self.logger.error(f"卸载插件时出错: {e}", exc_info=True)
```

### 可选方法

#### `async def on_reload(self) -> None`

**描述**: 插件热重载时调用（在 `on_unload` 和 `on_load` 之间）

**参数**: 无

**返回值**: 无

**示例**:
```python
async def on_reload(self):
    """热重载时的处理逻辑"""
    self.logger.info("插件正在热重载...")
    
    # 暂停功能
    self.enabled = False
    
    # 等待所有进行中的操作完成
    await asyncio.sleep(0.5)
    
    self.logger.info("热重载准备完成")
```

#### `async def on_config_reload(self, old_config: dict, new_config: dict) -> None`

**描述**: 配置文件重新加载时调用

**参数**:
- `old_config` (dict): 旧配置
- `new_config` (dict): 新配置

**返回值**: 无

**示例**:
```python
async def on_config_reload(self, old_config, new_config):
    """配置变更时的处理"""
    self.logger.info("检测到配置文件变更")
    
    # 比较配置的变化
    for key in new_config:
        if old_config.get(key) != new_config.get(key):
            self.logger.info(f"配置已变更: {key}")
            # 更新插件配置
            if key == "plugin_timeout":
                self.timeout = new_config[key]
```

#### `def get_plugin_help(self) -> str`

**描述**: 获取插件帮助信息（在 help 命令中显示）

**参数**: 无

**返回值**: `str` - 帮助文本

**示例**:
```python
def get_plugin_help(self) -> str:
    """返回插件帮助信息"""
    help_text = f"""
    {self.name} v{self.version}
    作者: {self.author}
    {self.description}
    
    命令列表:
    • mycommand - 执行我的命令
    • status - 查看插件状态
    
    更多信息访问: https://example.com
    """
    return help_text
```

---

## PluginManager API

### 方法列表

#### `register_command(command_name, handler, names=None, admin_only=False, description="", usage="", cooldown=0)`

**描述**: 注册一个新命令

**参数**:
- `command_name` (str) **必须**: 命令唯一标识符
- `handler` (Callable) **必须**: 命令处理函数（async）
- `names` (List[str]) 可选: 命令别名，默认为 `[command_name]`
- `admin_only` (bool) 可选: 是否仅管理员可用，默认 `False`
- `description` (str) 可选: 命令描述，显示在帮助中
- `usage` (str) 可选: 使用说明，显示在帮助中
- `cooldown` (int) 可选: 冷却时间（秒），默认 `0`

**返回值**: 无

**处理函数签名**:
```python
async def command_handler(
    self,
    user_id: int,        # 执行命令的用户ID
    group_id: int,       # 执行命令的群组ID（私聊为0）
    command_text: str,   # 命令参数部分
    websocket = None,    # WebSocket连接
    **kwargs             # 其他参数
) -> Optional[str]:
    """
    命令处理函数
    返回值会自动发送给用户，None 表示不发送消息
    """
    pass
```

**完整示例**:
```python
async def on_load(self, plugin_manager):
    # 注册命令
    plugin_manager.register_command(
        command_name="calc",
        handler=self.handle_calc,
        names=["calc", "计算", "c"],
        admin_only=False,
        description="数学计算器",
        usage="calc <表达式>，例如: calc 2+2*5",
        cooldown=2
    )
    return True

async def handle_calc(self, user_id, group_id, command_text, **kwargs):
    """处理计算命令"""
    try:
        expression = command_text.strip()
        if not expression:
            return "请输入数学表达式"
        
        # 使用 eval（生产环境应该使用更安全的方式）
        result = eval(expression)
        return f"计算结果: {expression} = {result}"
    
    except Exception as e:
        return f"计算出错: {str(e)}"
```

#### `register_event_listener(event_name, listener)`

**描述**: 注册事件监听器

**参数**:
- `event_name` (str) **必须**: 事件名称
- `listener` (Callable) **必须**: 监听函数（async）

**返回值**: 无

**示例**:
```python
async def on_load(self, plugin_manager):
    # 注册多个事件监听
    plugin_manager.register_event_listener("server_started", self.on_server_started)
    plugin_manager.register_event_listener("server_stopped", self.on_server_stopped)
    plugin_manager.register_event_listener("player_joined", self.on_player_joined)
    return True

async def on_server_started(self):
    """服务器启动事件"""
    self.logger.info("服务器已启动")

async def on_server_stopped(self):
    """服务器停止事件"""
    self.logger.info("服务器已停止")

async def on_player_joined(self, player_name):
    """玩家加入事件"""
    self.logger.info(f"玩家 {player_name} 已加入")
```

#### `await trigger_event(event_name, *args, **kwargs)`

**描述**: 触发一个事件

**参数**:
- `event_name` (str) **必须**: 事件名称
- `*args`: 位置参数
- `**kwargs`: 关键字参数

**返回值**: 无

**示例**:
```python
# 触发自定义事件
await self.plugin_manager.trigger_event("my_event", arg1, arg2, kwarg1=value1)
```

#### `get_plugin(plugin_name) -> Optional[BotPlugin]`

**描述**: 获取指定插件实例

**参数**:
- `plugin_name` (str): 插件名称（文件名，不含.py）

**返回值**: `BotPlugin` 实例或 `None`

**示例**:
```python
# 获取其他插件
other_plugin = self.plugin_manager.get_plugin("other_plugin")
if other_plugin:
    self.logger.info(f"找到插件: {other_plugin.name}")
else:
    self.logger.warning("未找到指定插件")
```

#### `get_all_plugins() -> Dict[str, BotPlugin]`

**描述**: 获取所有已加载的插件

**参数**: 无

**返回值**: `Dict[str, BotPlugin]` - 插件名称到实例的映射

**示例**:
```python
# 列出所有插件
all_plugins = self.plugin_manager.get_all_plugins()
for plugin_name, plugin_instance in all_plugins.items():
    self.logger.info(f"{plugin_name}: {plugin_instance.name} v{plugin_instance.version}")
```

#### `get_plugin_info(plugin_name) -> Optional[Dict[str, Any]]`

**描述**: 获取插件的元数据

**参数**:
- `plugin_name` (str): 插件名称

**返回值**: 返回包含以下字段的字典：
```python
{
    "name": str,        # 插件名称
    "version": str,     # 版本号
    "author": str,      # 作者
    "description": str, # 描述
    "enabled": bool     # 是否启用
}
```

**示例**:
```python
info = self.plugin_manager.get_plugin_info("my_plugin")
if info:
    print(f"{info['name']} v{info['version']} by {info['author']}")
```

#### `list_plugins() -> List[Dict[str, Any]]`

**描述**: 列出所有插件的元数据

**参数**: 无

**返回值**: 插件信息字典列表

**示例**:
```python
plugins = self.plugin_manager.list_plugins()
for plugin_info in plugins:
    status = "✓" if plugin_info["enabled"] else "✗"
    print(f"{status} {plugin_info['name']}")
```

#### `await reload_plugin(plugin_name) -> bool`

**描述**: 热重载指定插件

**参数**:
- `plugin_name` (str): 插件名称（文件名，不含.py）

**返回值**: `bool` - 重载是否成功

**示例**:
```python
success = await self.plugin_manager.reload_plugin("my_plugin")
if success:
    self.logger.info("插件重载成功")
else:
    self.logger.error("插件重载失败")
```

#### `await unload_plugin(plugin_name) -> bool`

**描述**: 卸载指定插件

**参数**:
- `plugin_name` (str): 插件名称

**返回值**: `bool` - 卸载是否成功

**示例**:
```python
success = await self.plugin_manager.unload_plugin("my_plugin")
```

#### `await load_plugin(plugin_name) -> bool`

**描述**: 加载指定插件

**参数**:
- `plugin_name` (str): 插件名称（文件名，不含.py）

**返回值**: `bool` - 加载是否成功

**示例**:
```python
success = await self.plugin_manager.load_plugin("new_plugin")
```

#### `await scan_and_reload_changed() -> Dict[str, bool]`

**描述**: 扫描插件目录并重载改动的插件

**参数**: 无

**返回值**: `Dict[str, bool]` - 插件名称到重载结果的映射

**示例**:
```python
results = await self.plugin_manager.scan_and_reload_changed()
for plugin_name, success in results.items():
    status = "成功" if success else "失败"
    self.logger.info(f"{plugin_name}: {status}")
```

#### `get_plugin_status() -> str`

**描述**: 获取插件系统状态信息

**参数**: 无

**返回值**: `str` - 状态信息字符串

**示例**:
```python
status = self.plugin_manager.get_plugin_status()
print(status)
# 输出：
# 插件系统状态
# ====================
# 已加载插件: 5
# 注册命令: 12
# ...
```

#### `await reload_config(old_config, new_config)`

**描述**: 通知所有插件配置已重新加载

**参数**:
- `old_config` (dict): 旧配置
- `new_config` (dict): 新配置

**返回值**: 无

**示例**:
```python
await self.plugin_manager.reload_config(old_config, new_config)
```

---

## 命令系统 API

### 命令处理函数详细说明

#### 函数签名

```python
async def my_command_handler(
    self,
    user_id: int,
    group_id: int,
    command_text: str,
    websocket = None,
    config_manager = None,
    rcon_client = None,
    msmp_client = None,
    connection_manager = None,
    plugin_manager = None,
    **kwargs
) -> Optional[str]:
    """
    user_id: 执行命令的用户 QQ 号
    group_id: 群组 ID（私聊时为 0）
    command_text: 命令参数部分
    websocket: WebSocket 连接（可用于发送消息）
    config_manager: 配置管理器实例
    rcon_client: RCON 客户端
    msmp_client: MSMP 客户端
    connection_manager: 连接管理器
    plugin_manager: 插件管理器
    
    返回值应该是要发送给用户的消息字符串，或 None（不发送）
    """
    pass
```

#### 访问其他系统

```python
async def advanced_command(self, user_id, group_id, command_text, 
                          config_manager=None, rcon_client=None, 
                          websocket=None, **kwargs):
    """使用其他系统的命令示例"""
    
    # 1. 访问配置
    if config_manager:
        is_admin = config_manager.is_admin(user_id)
        max_timeout = config_manager.get_server_startup_timeout()
    
    # 2. 执行 RCON 命令
    if rcon_client and rcon_client.is_connected():
        result = rcon_client.execute_command("list")
        # result 是服务器返回的结果
    
    # 3. 发送异步消息
    if websocket and not websocket.closed:
        await self.send_message(websocket, group_id, "异步消息")
    
    return "命令执行完成"
```

### 命令参数解析

```python
async def parse_command(self, user_id, group_id, command_text, **kwargs):
    """解析命令参数的示例"""
    
    # 分割参数
    parts = command_text.split()
    
    if len(parts) == 0:
        return "请输入参数"
    
    action = parts[0]
    args = parts[1:] if len(parts) > 1 else []
    
    # 处理不同的操作
    if action == "add":
        return f"添加: {' '.join(args)}"
    elif action == "remove":
        return f"删除: {' '.join(args)}"
    elif action == "list":
        return "列表操作"
    else:
        return f"未知操作: {action}"
```

---

## 事件系统 API

### 预定义事件列表

| 事件名 | 参数 | 说明 |
|-------|------|------|
| `server_started` | 无 | 服务器启动完成 |
| `server_stopping` | 无 | 服务器正在停止 |
| `player_joined` | `player_name: str` | 玩家加入游戏 |
| `player_left` | `player_name: str` | 玩家离开游戏 |

### 事件监听最佳实践

```python
async def on_load(self, plugin_manager):
    """注册事件监听"""
    self.plugin_manager = plugin_manager
    
    # 注册系统事件
    plugin_manager.register_event_listener("server_started", self.on_server_start)
    plugin_manager.register_event_listener("player_joined", self.on_player_join)
    
    # 注册自定义事件
    plugin_manager.register_event_listener("custom_event", self.on_custom)
    
    return True

async def on_server_start(self):
    """处理服务器启动事件"""
    self.logger.info("服务器已启动，进行初始化...")
    self.state["server_running"] = True

async def on_player_join(self, player_name: str):
    """处理玩家加入事件"""
    self.logger.info(f"玩家 {player_name} 已加入")
    if not hasattr(self, 'player_count'):
        self.player_count = 0
    self.player_count += 1

async def on_custom(self, data: dict):
    """处理自定义事件"""
    self.logger.info(f"收到自定义事件: {data}")
```

### 触发自定义事件

```python
async def some_method(self):
    """在某个方法中触发自定义事件"""
    
    # 触发事件（不带参数）
    await self.plugin_manager.trigger_event("my_event")
    
    # 触发事件（带位置参数）
    await self.plugin_manager.trigger_event("data_updated", new_data, timestamp)
    
    # 触发事件（带关键字参数）
    await self.plugin_manager.trigger_event(
        "status_changed",
        old_status="running",
        new_status="paused"
    )
    
    # 混合参数
    await self.plugin_manager.trigger_event(
        "error_occurred",
        "critical",
        error_code=500,
        message="Internal error"
    )
```

---

## 配置系统 API

### 访问配置管理器

```python
async def on_load(self, plugin_manager):
    """在 on_load 中访问配置管理器"""
    # 配置管理器通常通过 kwargs 传递
    # 或者在命令处理函数中访问
    return True

async def command_with_config(self, user_id, group_id, command_text, 
                              config_manager=None, **kwargs):
    """在命令中使用配置管理器"""
    
    if config_manager is None:
        return "配置管理器不可用"
    
    # 获取管理员列表
    admins = config_manager.get_qq_admins()
    
    # 检查用户是否为管理员
    is_admin = config_manager.is_admin(user_id)
    
    # 获取其他配置
    timeout = config_manager.get_server_startup_timeout()
    groups = config_manager.get_qq_groups()
    
    return f"您是管理员: {is_admin}"
```

### ConfigManager 常用方法

```python
# 获取管理员和群组
admins = config_manager.get_qq_admins()  # 返回 List[int]
groups = config_manager.get_qq_groups()  # 返回 List[int]

# 检查权限
is_admin = config_manager.is_admin(user_id)  # 返回 bool

# 获取连接配置
msmp_host = config_manager.get_msmp_host()  # 返回 str
msmp_port = config_manager.get_msmp_port()  # 返回 int
rcon_host = config_manager.get_rcon_host()  # 返回 str
rcon_port = config_manager.get_rcon_port()  # 返回 int

# 获取服务器配置
start_script = config_manager.get_server_start_script()  # 返回 str
working_dir = config_manager.get_server_working_directory()  # 返回 str
timeout = config_manager.get_server_startup_timeout()  # 返回 int

# 获取命令配置
tps_command = config_manager.get_tps_command()  # 返回 str
cooldown = config_manager.get_command_cooldown()  # 返回 int
max_msg_len = config_manager.get_max_message_length()  # 返回 int

# 检查功能启用状态
is_msmp_enabled = config_manager.is_msmp_enabled()  # 返回 bool
is_rcon_enabled = config_manager.is_rcon_enabled()  # 返回 bool
is_debug = config_manager.is_debug_mode()  # 返回 bool

# 检查命令启用状态
is_list_cmd_enabled = config_manager.is_command_enabled("list")  # 返回 bool
is_admin_cmd_enabled = config_manager.is_admin_command_enabled("start")  # 返回 bool
```

---

## 日志系统 API

### 使用日志记录器

```python
# self.logger 自动提供，无需导入

# 不同级别的日志
self.logger.debug("调试信息 - 最详细的级别")
self.logger.info("信息 - 一般性信息")
self.logger.warning("警告 - 需要注意的信息")
self.logger.error("错误 - 程序出错")

# 带异常堆栈的错误日志
try:
    risky_operation()
except Exception as e:
    self.logger.error(f"操作失败: {e}", exc_info=True)
    # exc_info=True 会记录完整的堆栈跟踪

# 格式化日志
user_id = 123
action = "command_executed"
self.logger.info(f"用户 {user_id} 执行了操作: {action}")

# 日志输出到多个位置
# - 控制台输出
# - logs/msmp_qqbot.log (主日志)
# - logs/error.log (错误日志)
# - logs/runtime.log (运行日志)
```

### 日志最佳实践

```python
async def robust_operation(self):
    """展示日志的最佳实践"""
    
    operation_name = "database_sync"
    
    try:
        self.logger.info(f"开始执行 {operation_name}...")
        
        # 执行操作
        result = await self.expensive_operation()
        
        self.logger.info(f"{operation_name} 成功完成: {result}")
        
    except ValueError as e:
        # 预期可能的错误
        self.logger.warning(f"{operation_name} 输入错误: {e}")
        raise
        
    except Exception as e:
        # 意外错误需要记录堆栈
        self.logger.error(
            f"{operation_name} 出现意外错误: {e}",
            exc_info=True  # 记录完整堆栈
        )
        raise
    
    finally:
        self.logger.debug(f"{operation_name} 执行完成（可能成功或失败）")
```

---

## 高级功能

### 1. 插件间通信

```python
# 插件 A
async def on_load(self, plugin_manager):
    self.plugin_manager = plugin_manager
    plugin_manager.register_command(
        command_name="notify_b",
        handler=self.notify_plugin_b
    )
    return True

async def notify_plugin_b(self, user_id, group_id, command_text, **kwargs):
    """通知插件 B"""
    await self.plugin_manager.trigger_event(
        "plugin_a_event",
        message="Hello from A",
        timestamp=time.time()
    )
    return "事件已发送"

# 插件 B
async def on_load(self, plugin_manager):
    plugin_manager.register_event_listener(
        "plugin_a_event",
        self.on_event_from_a
    )
    return True

async def on_event_from_a(self, message: str, timestamp: float):
    """接收来自插件 A 的事件"""
    self.logger.info(f"收到消息: {message} (时间: {timestamp})")
```

### 2. 状态管理和持久化

```python
import json
import os

class StatefulPlugin(BotPlugin):
    name = "Stateful Plugin"
    version = "1.0.0"
    author = "Developer"
    description = "演示状态管理"
    
    STATE_FILE = "plugins/plugin_state.json"
    
    async def on_load(self, plugin_manager):
        """初始化或加载状态"""
        self.state = self._load_state()
        self.plugin_manager = plugin_manager
        
        plugin_manager.register_command(
            command_name="state",
            handler=self.handle_state
        )
        return True
    
    def _load_state(self):
        """从文件加载状态"""
        if os.path.exists(self.STATE_FILE):
            try:
                with open(self.STATE_FILE, 'r') as f:
                    return json.load(f)
            except Exception as e:
                self.logger.error(f"加载状态失败: {e}")
        
        return {
            "counter": 0,
            "users": {},
            "last_action": None
        }
    
    def _save_state(self):
        """保存状态到文件"""
        try:
            with open(self.STATE_FILE, 'w') as f:
                json.dump(self.state, f, indent=2, ensure_ascii=False)
            self.logger.debug("状态已保存")
        except Exception as e:
            self.logger.error(f"保存状态失败: {e}")
    
    async def on_reload(self):
        """热重载前保存状态"""
        self._save_state()
        self.logger.info("插件已准备重载")
    
    async def on_unload(self):
        """卸载前保存状态"""
        self._save_state()
    
    async def handle_state(self, user_id, group_id, command_text, **kwargs):
        """操作状态的命令"""
        parts = command_text.split()
        
        if not parts:
            return f"当前计数: {self.state['counter']}"
        
        action = parts[0]
        
        if action == "inc":
            self.state['counter'] += 1
            self._save_state()
            return f"计数已增加: {self.state['counter']}"
        
        elif action == "reset":
            self.state['counter'] = 0
            self._save_state()
            return "计数已重置"
        
        return "未知命令"
```

### 3. 异步操作和超时处理

```python
import asyncio

class AsyncPlugin(BotPlugin):
    name = "Async Plugin"
    version = "1.0.0"
    author = "Developer"
    description = "演示异步操作"
    
    async def on_load(self, plugin_manager):
        self.plugin_manager = plugin_manager
        
        plugin_manager.register_command(
            command_name="async",
            handler=self.handle_async_command,
            cooldown=5
        )
        return True
    
    async def handle_async_command(self, user_id, group_id, command_text, **kwargs):
        """演示长时间运行的异步操作"""
        try:
            # 执行可能需要较长时间的操作，并设置超时
            result = await asyncio.wait_for(
                self.long_running_operation(command_text),
                timeout=15.0  # 15秒超时
            )
            return f"操作完成: {result}"
        
        except asyncio.TimeoutError:
            return "操作超时，请稍后重试"
        except Exception as e:
            self.logger.error(f"异步操作失败: {e}", exc_info=True)
            return f"操作失败: {str(e)}"
    
    async def long_running_operation(self, param: str):
        """长时间运行的操作"""
        # 模拟长时间操作
        for i in range(10):
            await asyncio.sleep(1)
            self.logger.debug(f"正在处理... {i+1}/10")
        
        return f"处理结果: {param}"
```

### 4. 与服务器交互

```python
class ServerInteractionPlugin(BotPlugin):
    name = "Server Interaction"
    version = "1.0.0"
    author = "Developer"
    description = "与服务器交互的示例"
    
    async def on_load(self, plugin_manager):
        self.plugin_manager = plugin_manager
        
        plugin_manager.register_command(
            command_name="exec",
            handler=self.execute_server_command,
            admin_only=True
        )
        
        plugin_manager.register_command(
            command_name="query",
            handler=self.query_server_info
        )
        
        return True
    
    async def execute_server_command(self, user_id, group_id, command_text, 
                                    rcon_client=None, **kwargs):
        """通过 RCON 执行服务器命令"""
        if not rcon_client or not rcon_client.is_connected():
            return "RCON 连接不可用"
        
        if not command_text.strip():
            return "请输入要执行的命令"
        
        try:
            result = rcon_client.execute_command(command_text)
            if result:
                return f"命令结果:\n{result}"
            else:
                return "命令已执行，但无返回值"
        
        except Exception as e:
            self.logger.error(f"执行命令失败: {e}")
            return f"命令执行失败: {str(e)}"
    
    async def query_server_info(self, user_id, group_id, command_text,
                               rcon_client=None, **kwargs):
        """查询服务器信息"""
        if not rcon_client or not rcon_client.is_connected():
            return "服务器连接不可用"
        
        try:
            # 获取在线玩家
            player_info = rcon_client.get_player_list()
            
            info_lines = [
                "服务器信息",
                "=" * 20,
                f"在线玩家: {player_info.current_players}/{player_info.max_players}",
            ]
            
            if player_info.player_names:
                info_lines.append(f"玩家列表: {', '.join(player_info.player_names)}")
            else:
                info_lines.append("暂无玩家在线")
            
            info_lines.append("=" * 20)
            
            return "\n".join(info_lines)
        
        except Exception as e:
            self.logger.error(f"查询服务器信息失败: {e}")
            return f"查询失败: {str(e)}"
```

### 5. 错误处理和日志记录

```python
class RobustPlugin(BotPlugin):
    name = "Robust Plugin"
    version = "1.0.0"
    author = "Developer"
    description = "展示错误处理最佳实践"
    
    async def on_load(self, plugin_manager):
        self.plugin_manager = plugin_manager
        
        try:
            plugin_manager.register_command(
                command_name="robust",
                handler=self.robust_command
            )
            self.logger.info("插件初始化成功")
            return True
        
        except Exception as e:
            self.logger.error(f"插件初始化失败: {e}", exc_info=True)
            return False
    
    async def robust_command(self, user_id, group_id, command_text, **kwargs):
        """展示错误处理"""
        operation = "execute_command"
        
        try:
            self.logger.debug(f"开始执行 {operation}，参数: {command_text}")
            
            # 验证输入
            if not command_text or len(command_text) > 1000:
                self.logger.warning(f"{operation} 输入验证失败")
                return "输入无效或过长"
            
            # 执行操作
            result = await self.perform_operation(command_text)
            
            self.logger.info(f"{operation} 执行成功")
            return result
        
        except ValueError as e:
            # 可预期的错误
            self.logger.warning(f"{operation} 数据错误: {e}")
            return f"数据错误: {str(e)}"
        
        except TimeoutError as e:
            # 超时错误
            self.logger.warning(f"{operation} 超时")
            return "操作超时，请稍后重试"
        
        except Exception as e:
            # 意外错误
            self.logger.error(
                f"{operation} 出现意外错误: {e}",
                exc_info=True  # 记录完整堆栈
            )
            return f"操作失败: {str(e)}"
    
    async def perform_operation(self, param: str):
        """执行具体操作"""
        # 模拟操作
        await asyncio.sleep(0.5)
        return f"操作完成: {param}"
```

---

## 完整示例

### 完整的功能插件

```python
import asyncio
import json
import os
from datetime import datetime
from plugin_manager import BotPlugin


class CalculatorPlugin(BotPlugin):
    """高级计算器插件 - 展示完整的插件功能"""
    
    name = "Advanced Calculator"
    version = "2.0.0"
    author = "Developer"
    description = "支持历史记录和多种运算的计算器"
    
    HISTORY_FILE = "plugins/calculator_history.json"
    
    def __init__(self, logger):
        super().__init__(logger)
        self.history = []
        self.max_history = 100
    
    async def on_load(self, plugin_manager):
        """加载插件"""
        try:
            # 加载历史记录
            self._load_history()
            
            # 保存引用
            self.plugin_manager = plugin_manager
            
            # 注册命令
            plugin_manager.register_command(
                command_name="calc",
                handler=self.calculate,
                names=["calc", "计算", "c"],
                description="执行数学计算",
                usage="calc <表达式>，例如: calc 2+2*5",
                cooldown=1
            )
            
            plugin_manager.register_command(
                command_name="calc_history",
                handler=self.show_history,
                names=["calc_history", "calc_his"],
                description="显示计算历史",
                usage="calc_history [数量]"
            )
            
            plugin_manager.register_command(
                command_name="calc_clear",
                handler=self.clear_history,
                names=["calc_clear"],
                description="清除计算历史",
                admin_only=True
            )
            
            # 注册事件
            plugin_manager.register_event_listener(
                "server_started",
                self.on_server_started
            )
            
            self.logger.info(
                f"{self.name} v{self.version} 已加载，历史记录数: {len(self.history)}"
            )
            return True
        
        except Exception as e:
            self.logger.error(f"加载插件失败: {e}", exc_info=True)
            return False
    
    async def on_unload(self):
        """卸载插件"""
        self._save_history()
        self.logger.info("插件已卸载，历史记录已保存")
    
    async def on_reload(self):
        """热重载"""
        self._save_history()
        self.logger.info("插件正在热重载...")
    
    async def calculate(self, user_id, group_id, command_text, **kwargs):
        """处理计算命令"""
        try:
            if not command_text.strip():
                return "请输入数学表达式"
            
            expression = command_text.strip()
            
            # 基本的表达式验证
            if not self._validate_expression(expression):
                return "表达式包含非法字符"
            
            # 执行计算
            result = eval(expression)
            
            # 记录到历史
            self._add_to_history(expression, result, user_id)
            
            return f"计算结果: {expression} = {result}"
        
        except ZeroDivisionError:
            return "错误: 除以零"
        except SyntaxError:
            return "错误: 表达式语法错误"
        except Exception as e:
            self.logger.warning(f"计算失败: {e}")
            return f"计算失败: {str(e)}"
    
    async def show_history(self, user_id, group_id, command_text, **kwargs):
        """显示计算历史"""
        try:
            count = 10  # 默认显示最近10条
            
            if command_text.strip():
                try:
                    count = min(int(command_text.strip()), 50)
                except ValueError:
                    return "请输入有效的数字"
            
            if not self.history:
                return "历史记录为空"
            
            recent = self.history[-count:]
            lines = ["计算历史 (最近):", "-" * 40]
            
            for i, record in enumerate(recent, 1):
                time_str = datetime.fromisoformat(record['time']).strftime("%H:%M:%S")
                lines.append(
                    f"{i}. [{time_str}] {record['expression']} = {record['result']}"
                )
            
            lines.append("-" * 40)
            lines.append(f"共 {len(self.history)} 条记录")
            
            return "\n".join(lines)
        
        except Exception as e:
            self.logger.error(f"显示历史失败: {e}", exc_info=True)
            return f"显示历史失败: {str(e)}"
    
    async def clear_history(self, user_id, group_id, command_text, **kwargs):
        """清除计算历史"""
        try:
            old_count = len(self.history)
            self.history.clear()
            self._save_history()
            
            return f"已清除 {old_count} 条计算历史"
        
        except Exception as e:
            self.logger.error(f"清除历史失败: {e}", exc_info=True)
            return f"清除失败: {str(e)}"
    
    async def on_server_started(self):
        """服务器启动时调用"""
        self.logger.info("服务器已启动，计算器已准备就绪")
    
    def _validate_expression(self, expr: str) -> bool:
        """验证表达式是否安全"""
        # 允许的字符
        allowed_chars = set("0123456789+-*/(). ")
        
        return all(c in allowed_chars for c in expr)
    
    def _add_to_history(self, expression: str, result, user_id: int):
        """添加到历史记录"""
        record = {
            "expression": expression,
            "result": result,
            "user_id": user_id,
            "time": datetime.now().isoformat()
        }
        
        self.history.append(record)
        
        # 限制历史记录大小
        if len(self.history) > self.max_history:
            self.history = self.history[-self.max_history:]
    
    def _load_history(self):
        """从文件加载历史"""
        try:
            if os.path.exists(self.HISTORY_FILE):
                with open(self.HISTORY_FILE, 'r') as f:
                    self.history = json.load(f)
                    self.logger.info(f"加载了 {len(self.history)} 条历史记录")
        except Exception as e:
            self.logger.warning(f"加载历史失败: {e}")
            self.history = []
    
    def _save_history(self):
        """保存历史到文件"""
        try:
            os.makedirs(os.path.dirname(self.HISTORY_FILE), exist_ok=True)
            with open(self.HISTORY_FILE, 'w') as f:
                json.dump(self.history, f, indent=2, ensure_ascii=False)
        except Exception as e:
            self.logger.error(f"保存历史失败: {e}")
```

---

## 常见问题

### Q1: 如何在插件中使用 RCON?

```python
async def my_command(self, user_id, group_id, command_text, 
                    rcon_client=None, **kwargs):
    if not rcon_client:
        return "RCON 客户端不可用"
    
    if not rcon_client.is_connected():
        return "服务器未连接"
    
    result = rcon_client.execute_command("list")
    return result
```

### Q2: 如何获取配置信息?

```python
async def my_command(self, user_id, group_id, command_text, 
                    config_manager=None, **kwargs):
    if config_manager:
        is_admin = config_manager.is_admin(user_id)
        admins = config_manager.get_qq_admins()
```

### Q3: 插件热重载有什么注意事项?

- 避免在全局作用域存储重要状态
- 在 `on_unload` 中保存状态
- 在 `on_load` 中恢复状态
- 避免循环导入

### Q4: 如何调试插件?

使用日志记录不同级别的信息：
```python
self.logger.debug("详细调试信息")
self.logger.info("一般信息")
self.logger.warning("警告信息")
self.logger.error("错误信息", exc_info=True)
```

查看日志文件：
- `logs/msmp_qqbot.log` - 主日志
- `logs/error.log` - 错误日志

### Q5: 如何与其他插件通信?

使用事件系统：
```python
# 发送事件
await self.plugin_manager.trigger_event("my_event", data)

# 监听事件
plugin_manager.register_event_listener("other_event", self.handler)
```