## 目录

- [快速开始](#快速开始)
- [插件生命周期](#插件生命周期)
- [BotPlugin 基类 API](#botplugin-基类-api)
- [PluginManager API](#pluginmanager-api)
- [命令系统 API](#命令系统-api)
- [配置管理器 API](#配置管理器-api)
- [连接管理器 API](#连接管理器-api)
- [RCON 客户端 API](#rcon-客户端-api)
- [MSMP 客户端 API](#msmp-客户端-api)
- [日志系统 API](#日志系统-api)
- [事件系统 API](#事件系统-api)
- [高级功能](#高级功能)
- [完整示例](#完整示例)
- [最佳实践](#最佳实践)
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

#### `async def on_load(self, plugin_manager: PluginManager) -> bool`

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
    self.enabled = False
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
    for key in new_config:
        if old_config.get(key) != new_config.get(key):
            self.logger.info(f"配置已变更: {key}")
```

#### `def get_plugin_help(self) -> str`

**描述**: 获取插件帮助信息（在 help 命令中显示）

**参数**: 无

**返回值**: `str` - 帮助文本

**示例**:
```python
def get_plugin_help(self) -> str:
    """返回插件帮助信息"""
    return f"""
    {self.name} v{self.version}
    作者: {self.author}
    {self.description}
    
    命令列表:
    • mycommand - 执行我的命令
    • status - 查看插件状态
    """
```

---

## PluginManager API

### 命令注册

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
    user_id: int,              # 执行命令的用户ID
    group_id: int,             # 执行命令的群组ID（私聊为0）
    command_text: str,         # 命令参数部分
    websocket = None,          # WebSocket连接
    config_manager = None,     # 配置管理器
    rcon_client = None,        # RCON客户端
    msmp_client = None,        # MSMP客户端
    connection_manager = None, # 连接管理器
    plugin_manager = None,     # 插件管理器
    **kwargs
) -> Optional[str]:
    """
    返回值会自动发送给用户，None 表示不发送消息
    """
    pass
```

**完整示例**:
```python
async def on_load(self, plugin_manager):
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
        result = eval(command_text.strip())
        return f"计算结果: {command_text} = {result}"
    except Exception as e:
        return f"计算出错: {str(e)}"
```

### 事件系统

#### `register_event_listener(event_name, listener)`

**描述**: 注册事件监听器

**参数**:
- `event_name` (str) **必须**: 事件名称
- `listener` (Callable) **必须**: 监听函数（async）

**返回值**: 无

**示例**:
```python
async def on_load(self, plugin_manager):
    plugin_manager.register_event_listener("server_started", self.on_server_started)
    plugin_manager.register_event_listener("player_joined", self.on_player_joined)
    return True

async def on_server_started(self):
    """服务器启动事件"""
    self.logger.info("服务器已启动")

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
await self.plugin_manager.trigger_event("my_event", arg1, arg2, kwarg1=value1)
```

## PluginManager 私聊消息处理 API

### 注册私聊消息处理器

#### `register_private_message_handler(handler: Callable)`

**描述**: 注册一个处理私聊消息的处理器

**参数**:
- `handler` (Callable): 异步处理函数

**处理器签名**:
```python
async def handler(user_id: int, message: str, **kwargs) -> Optional[str]:
    """
    处理私聊消息
    
    Args:
        user_id: 用户ID
        message: 消息内容
        **kwargs: 其他参数（如 websocket, config_manager 等）
    
    Returns:
        str: 要回复的消息内容
        None: 表示不处理，继续传递给其他处理器
    """
    pass
```

**示例**:
```python
async def on_load(self, plugin_manager):
    # 注册私聊处理器
    plugin_manager.register_private_message_handler(self.handle_private_message)
    return True

async def handle_private_message(self, user_id: int, message: str, **kwargs) -> Optional[str]:
    """处理用户私聊"""
    msg = message.lower().strip()
    
    if msg == "help":
        return "这是帮助信息"
    elif msg.startswith("echo "):
        return message[5:]
    
    # 返回 None 让其他处理器继续处理
    return None
```

### 处理私聊消息

#### `await process_private_message(user_id: int, message: str, **kwargs) -> Optional[str]`

**描述**: 触发所有已注册的私聊处理器

**参数**:
- `user_id` (int): 用户ID
- `message` (str): 消息内容
- `**kwargs`: 其他参数

**返回值**: str 或 None - 第一个非 None 的返回值

**说明**: 
- 处理器按注册顺序依次执行
- 第一个返回非 None 的处理器会停止链传递
- 返回 None 的处理器会继续传递给下一个处理器

### 完整示例

```python
class PrivateChatPlugin(BotPlugin):
    name = "私聊助手"
    version = "1.0.0"
    author = "Developer"
    description = "处理用户私聊消息"
    
    async def on_load(self, plugin_manager):
        """注册私聊处理器"""
        plugin_manager.register_private_message_handler(self.handle_private_message)
        self.logger.info(f"{self.name} 已加载")
        return True
    
    async def on_unload(self):
        """卸载"""
        self.logger.info(f"{self.name} 已卸载")
    
    async def handle_private_message(self, user_id: int, message: str, **kwargs) -> Optional[str]:
        """处理私聊"""
        try:
            msg_lower = message.lower().strip()
            
            # 查询用户权限
            config_manager = kwargs.get('config_manager')
            is_admin = config_manager.is_admin(user_id) if config_manager else False
            
            if msg_lower == "status":
                return f"您的ID: {user_id}\n权限: {'管理员' if is_admin else '普通用户'}"
            
            if msg_lower == "help":
                return "可用命令:\n• status - 查看状态\n• help - 显示帮助"
            
            # 不处理的消息返回 None
            return None
        
        except Exception as e:
            self.logger.error(f"处理私聊失败: {e}", exc_info=True)
            return f"处理失败: {str(e)}"
```

### 最佳实践

**1. 优先级设计**
```python
# 管理员命令优先级最高
plugin_manager.register_private_message_handler(self.admin_handler)
# 普通命令
plugin_manager.register_private_message_handler(self.normal_handler)
# 备用处理器（总是返回某个值）
plugin_manager.register_private_message_handler(self.fallback_handler)
```

**2. 错误处理**
```python
async def handle_private_message(self, user_id: int, message: str, **kwargs) -> Optional[str]:
    try:
        # 处理逻辑
        pass
    except Exception as e:
        self.logger.error(f"错误 (用户 {user_id}): {e}", exc_info=True)
        return "处理失败，请稍后重试"
```

**3. 消息长度限制**
```python
MAX_LENGTH = 2000

response = await self._generate_response(user_id, message)
if response and len(response) > MAX_LENGTH:
    # 只返回截断的部分
    return response[:MAX_LENGTH] + "..."
return response
```

**4. 异步超时处理**
```python
import asyncio

try:
    result = await asyncio.wait_for(
        self._async_operation(user_id, message),
        timeout=10.0
    )
    return result
except asyncio.TimeoutError:
    return "处理超时"
```

### 插件查询

#### `get_plugin(plugin_name) -> Optional[BotPlugin]`

**描述**: 获取指定插件实例

**参数**:
- `plugin_name` (str): 插件名称（文件名，不含.py）

**返回值**: `BotPlugin` 实例或 `None`

**示例**:
```python
other_plugin = self.plugin_manager.get_plugin("other_plugin")
if other_plugin:
    self.logger.info(f"找到插件: {other_plugin.name}")
```

#### `get_all_plugins() -> Dict[str, BotPlugin]`

**描述**: 获取所有已加载的插件

**参数**: 无

**返回值**: `Dict[str, BotPlugin]` - 插件名称到实例的映射

#### `get_plugin_info(plugin_name) -> Optional[Dict]`

**描述**: 获取插件的元数据

**参数**:
- `plugin_name` (str): 插件名称

**返回值**: 包含 name, version, author, description, enabled 的字典

#### `list_plugins() -> List[Dict]`

**描述**: 列出所有插件的元数据

**参数**: 无

**返回值**: 插件信息字典列表

#### `get_plugin_status() -> str`

**描述**: 获取插件系统状态信息

**参数**: 无

**返回值**: `str` - 状态信息字符串

### 插件管理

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
```

#### `await unload_plugin(plugin_name) -> bool`

**描述**: 卸载指定插件

**参数**:
- `plugin_name` (str): 插件名称

**返回值**: `bool` - 卸载是否成功

#### `await load_plugin(plugin_name) -> bool`

**描述**: 加载指定插件

**参数**:
- `plugin_name` (str): 插件名称（文件名，不含.py）

**返回值**: `bool` - 加载是否成功

#### `await scan_and_reload_changed() -> Dict[str, bool]`

**描述**: 扫描插件目录并重载改动的插件

**参数**: 无

**返回值**: `Dict[str, bool]` - 插件名称到重载结果的映射

---

## 配置管理器 API

### ConfigManager 完整 API

#### 权限检查

```python
# 获取管理员列表
admins: List[int] = config_manager.get_qq_admins()

# 获取群组列表
groups: List[int] = config_manager.get_qq_groups()

# 检查用户是否为管理员
is_admin: bool = config_manager.is_admin(user_id)

# 检查用户是否可以使用命令
can_use: bool = config_manager.can_use_command(user_id, "list", is_admin_command=False)
```

#### MSMP 连接配置

```python
# 检查MSMP是否启用
is_enabled: bool = config_manager.is_msmp_enabled()

# 获取MSMP主机和端口
host: str = config_manager.get_msmp_host()  # 默认: localhost
port: int = config_manager.get_msmp_port()  # 默认: 21111
password: str = config_manager.get_msmp_password()
```

#### RCON 连接配置

```python
# 检查RCON是否启用
is_enabled: bool = config_manager.is_rcon_enabled()

# 获取RCON主机和端口
host: str = config_manager.get_rcon_host()  # 默认: localhost
port: int = config_manager.get_rcon_port()  # 默认: 25575
password: str = config_manager.get_rcon_password()
```

#### WebSocket 配置

```python
# 获取WebSocket端口
port: int = config_manager.get_ws_port()  # 默认: 8080

# 获取WebSocket认证令牌
token: str = config_manager.get_websocket_token()

# 检查WebSocket认证是否启用
auth_enabled: bool = config_manager.is_websocket_auth_enabled()
```

#### 服务器配置

```python
# 获取服务器启动脚本路径
script: str = config_manager.get_server_start_script()

# 获取服务器工作目录
work_dir: str = config_manager.get_server_working_directory()

# 获取服务器启动超时时间（秒）
timeout: int = config_manager.get_server_startup_timeout()  # 默认: 300
```

#### 命令配置

```python
# 获取TPS命令
tps_cmd: str = config_manager.get_tps_command()  # 默认: "tps"

# 获取TPS正则表达式
regex: str = config_manager.get_tps_regex()

# 获取TPS捕获组索引
group_idx: int = config_manager.get_tps_group_index()  # 默认: 1

# 检查是否显示原始TPS输出
raw_output: bool = config_manager.is_tps_raw_output_enabled()

# 获取命令冷却时间（秒）
cooldown: int = config_manager.get_command_cooldown()  # 默认: 3

# 获取最大消息长度
max_len: int = config_manager.get_max_message_length()  # 默认: 2500

# 获取最大服务器日志行数
max_logs: int = config_manager.get_max_server_logs()  # 默认: 100

# 获取玩家列表缓存TTL（秒）
cache_ttl: int = config_manager.get_player_list_cache_ttl()  # 默认: 5
```

#### 命令启用状态

```python
# 检查基础命令是否启用
enabled: bool = config_manager.is_command_enabled("list")

# 检查管理员命令是否启用
enabled: bool = config_manager.is_admin_command_enabled("start")

# 获取所有启用的命令
cmds: Dict[str, bool] = config_manager.get_enabled_commands()

# 获取所有启用的管理员命令
admin_cmds: Dict[str, bool] = config_manager.get_enabled_admin_commands()
```

#### 功能启用状态

```python
# 检查自定义命令是否启用
enabled: bool = config_manager.is_custom_commands_enabled()

# 检查自定义监听是否启用
enabled: bool = config_manager.is_custom_listeners_enabled()

# 检查定时任务是否启用
enabled: bool = config_manager.is_scheduled_tasks_enabled()

# 检查服务器事件通知是否启用
enabled: bool = config_manager.is_server_event_notify_enabled()

# 检查玩家事件通知是否启用
enabled: bool = config_manager.is_player_event_notify_enabled()

# 检查区块监控是否启用
enabled: bool = config_manager.is_chunk_monitor_enabled()

# 获取区块监控配置
config: Dict = config_manager.get_chunk_monitor_config()

# 检查是否通知管理员区块监控
notify: bool = config_manager.should_notify_admins_on_chunk_monitor()

# 检查是否通知群组区块监控
notify: bool = config_manager.should_notify_groups_on_chunk_monitor()
```

#### 日志消息

```python
# 检查是否记录消息日志
enabled: bool = config_manager.is_log_messages_enabled()

# 获取欢迎新成员是否启用
enabled: bool = config_manager.is_welcome_new_members_enabled()

# 获取欢迎消息
message: str = config_manager.get_welcome_message()
```

#### 高级配置

```python
# 获取重新连接间隔（秒）
interval: int = config_manager.get_reconnect_interval()  # 默认: 300

# 获取心跳间隔（秒）
interval: int = config_manager.get_heartbeat_interval()  # 默认: 30

# 检查调试模式
is_debug: bool = config_manager.is_debug_mode()
```

#### 定时任务配置

```python
# 获取自动启动配置
config: Dict = config_manager.get_auto_start_config()
# 返回: {'enabled': bool, 'times': List[str], 'weekdays': List[int], ...}

# 获取自动停止配置
config: Dict = config_manager.get_auto_stop_config()

# 获取自动重启配置
config: Dict = config_manager.get_auto_restart_config()

# 检查自动启动是否启用
enabled: bool = config_manager.is_auto_start_enabled()

# 检查自动停止是否启用
enabled: bool = config_manager.is_auto_stop_enabled()

# 检查自动重启是否启用
enabled: bool = config_manager.is_auto_restart_enabled()
```

#### 自定义命令/监听

```python
# 获取自定义命令规则列表
rules: List[Dict] = config_manager.get_custom_command_rules()

# 获取指定名称的自定义命令规则
rule: Optional[Dict] = config_manager.get_custom_command_rule("rule_name")

# 获取自定义监听规则列表
rules: List[Dict] = config_manager.get_custom_listener_rules()

# 获取指定名称的自定义监听规则
rule: Optional[Dict] = config_manager.get_custom_listener_rule("rule_name")
```

#### 配置文件操作

```python
# 重新加载配置文件
success: bool = config_manager.reload(notify_callbacks=True)

# 保存配置到文件
config_manager.save_config()

# 获取配置字典（隐藏敏感信息）
config_dict: Dict = config_manager.to_dict()

# 获取配置状态信息
status: str = config_manager.get_config_status()

# 获取默认配置
default: Dict = config_manager.get_default_config()

# 验证配置
errors: List[str] = config_manager.validate_config()
```

#### 配置热更新

```python
# 注册配置重新加载回调
def on_config_reload(old_config, new_config):
    # 处理配置更新
    pass

config_manager.register_reload_callback(on_config_reload)

# 反注册回调
config_manager.unregister_reload_callback(on_config_reload)

# 启动文件监控
config_manager.start_file_monitor(check_interval=2)

# 停止文件监控
config_manager.stop_file_monitor()
```

---

## 连接管理器 API

### ConnectionManager 完整 API

#### 连接状态查询

```python
# 检查MSMP是否已连接
connected: bool = await connection_manager.is_msmp_connected()

# 检查RCON是否已连接
connected: bool = await connection_manager.is_rcon_connected()

# 检查是否有任何连接可用
any_connected: bool = await connection_manager.is_any_connected()

# 获取完整的连接状态
status: Dict = await connection_manager.get_connection_status()
# 返回: {
#     'msmp_enabled': bool,
#     'msmp_connected': bool,
#     'msmp_authenticated': bool,
#     'rcon_enabled': bool,
#     'rcon_connected': bool,
#     'rcon_authenticated': bool,
#     'shutdown_mode': bool
# }

# 获取详细的连接状态
detailed: Dict = await connection_manager.get_detailed_status()
```

#### 客户端获取

```python
# 获取优先客户端（MSMP优先于RCON）
client_type: str, client = await connection_manager.get_preferred_client()
# 返回: ('msmp'|'rcon'|None, client_instance|None)

# 为指定命令获取合适的客户端
client_type: str, client = await connection_manager.get_client_for_command("tps")

# 确保至少有一个可用的连接
client_type: str, client = await connection_manager.ensure_connected()
```

#### 连接操作

```python
# 连接所有启用的服务
results: Dict[str, bool] = await connection_manager.connect_all()
# 返回: {'msmp': bool, 'rcon': bool}

# 断开所有连接
await connection_manager.disconnect_all()

# 立即关闭所有连接
await connection_manager.immediate_shutdown()
```

#### 重新连接

```python
# 重新连接所有服务
results: Dict[str, bool] = await connection_manager.reconnect_all()

# 重新连接MSMP
success: bool = await connection_manager.reconnect_msmp()

# 重新连接RCON
success: bool = await connection_manager.reconnect_rcon()

# 服务器启动后连接
results: Dict[str, bool] = await connection_manager.connect_after_server_start(delay=5)
```

#### 关闭模式管理

```python
# 设置关闭模式（停止所有活动连接）
await connection_manager.set_shutdown_mode()

# 重置关闭模式（恢复正常操作）
await connection_manager.reset_shutdown_mode()

# 清除所有缓存
await connection_manager.invalidate_all_caches()
```

---

## RCON 客户端 API

### RCONClient 完整 API

#### 连接管理

```python
# 连接到RCON服务器
success: bool = rcon_client.connect()

# 检查是否已连接
is_conn: bool = rcon_client.is_connected()

# 关闭连接
rcon_client.close()

# 上下文管理器支持
async with RCONClient(host, port, password, logger) as client:
    # 在这里使用client
    pass
```

#### 命令执行

```python
# 执行单个命令
result: str = rcon_client.execute_command("list")

# 执行stop命令
success: bool = rcon_client.stop_server()
```

#### 玩家查询

```python
# 获取玩家列表
player_info: PlayerListInfo = rcon_client.get_player_list()

# PlayerListInfo 包含以下属性:
# - current_players: int  # 当前在线玩家数
# - max_players: int      # 最大玩家数
# - player_names: List[str]  # 玩家名称列表

# 使用示例
if player_info:
    print(f"在线: {player_info.current_players}/{player_info.max_players}")
    print(f"玩家: {', '.join(player_info.player_names)}")
```

#### 连接信息

```python
# 获取连接状态字符串
status: str = rcon_client.get_connection_status()
# 返回: "已连接" | "未连接" | "未认证" | "连接已关闭"

# 获取主机和端口
host: str = rcon_client.host
port: int = rcon_client.port
timeout: int = rcon_client.timeout
```

---

## MSMP 客户端 API

### MSMPClient 完整 API

#### 连接管理

```python
# 异步连接
await msmp_client.connect()

# 同步连接（在后台线程中运行）
msmp_client.connect_sync()

# 检查连接状态
is_connected: bool = msmp_client.is_connected()

# 检查认证状态
is_auth: bool = msmp_client.is_authenticated()

# 关闭连接
await msmp_client.close()

# 同步关闭
msmp_client.close_sync()

# 获取连接状态
status: str = msmp_client.get_connection_status()
```

#### 命令执行

```python
# 执行JSON-RPC请求
result: Dict = await msmp_client.send_request("players")

# 执行服务器命令
result: Dict = await msmp_client.execute_command("say Hello World")

# 同步执行命令
result: Dict = msmp_client.execute_command_sync("list")

# 停止服务器
result: Dict = await msmp_client.execute_command("server/stop")
```

#### 信息查询

```python
# 获取服务器状态
status: Dict = await msmp_client.get_server_status()
# 返回包含 version, motd, players 等信息

# 同步获取服务器状态
status: Dict = msmp_client.get_server_status_sync()

# 获取玩家列表
player_info: PlayerListInfo = await msmp_client.get_player_list()

# 同步获取玩家列表
player_info: PlayerListInfo = msmp_client.get_player_list_sync()

# 获取游戏规则
rules: Dict = await msmp_client.get_game_rules()
```

#### 事件处理

```python
# 设置事件监听器
class MyListener(ServerEventListener):
    def on_server_started(self, params):
        print("服务器已启动")
    
    def on_server_stopping(self, params):
        print("服务器正在停止")
    
    def on_player_join(self, params):
        print(f"玩家加入: {params.get('name')}")
    
    def on_player_leave(self, params):
        print(f"玩家离开: {params.get('name')}")

msmp_client.set_event_listener(MyListener())

# 启动后台事件循环
msmp_client.start_background_loop()

# 设置关闭模式
msmp_client.set_shutdown_mode()
```

#### 心跳和超时

```python
# 心跳间隔（秒）
msmp_client.heartbeat_interval = 30

# 心跳超时（秒）
msmp_client.heartbeat_timeout = 90
```

---

## 日志系统 API

### Logger 使用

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

# 格式化日志
self.logger.info(f"用户 {user_id} 执行了操作: {action}")

# 日志输出位置
# - 控制台输出
# - logs/msmp_qqbot.log (主日志)
# - logs/error.log (错误日志)
# - logs/runtime.log (运行日志)
```

### LogManager API（在命令中访问）

```python
# 在命令处理函数中通过qq_server访问

# 获取日志状态
status: Dict = qq_server.log_manager.get_log_status()

# 切换MC服务器日志
enabled: bool = qq_server.log_manager.toggle_mc_server_log()

# 切换机器人日志
enabled: bool = qq_server.log_manager.toggle_bot_log()

# 禁用特定关键字的日志
success: bool = qq_server.log_manager.mute_keyword("sensitive_keyword")

# 启用特定关键字的日志
success: bool = qq_server.log_manager.unmute_keyword("sensitive_keyword")

# 获取日志文件信息
info: str = qq_server.log_manager.get_logs_info()

# 执行日志归档
result: Dict = await qq_server.log_manager.archive_logs()

# 获取归档统计
stats: Dict = qq_server.log_manager.get_archive_stats()

# 清理过期归档
result: Dict = await qq_server.log_manager.cleanup_archives(days=30)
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
    self.logger.info("服务器已启动")
    self.state["server_running"] = True

async def on_player_join(self, player_name: str):
    """处理玩家加入事件"""
    self.logger.info(f"玩家 {player_name} 已加入")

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
```

---

## QQ 机器人服务器 API

### QQBotWebSocketServer 在命令中的访问

虽然在插件中无法直接访问 `QQBotWebSocketServer`，但可以通过 `websocket` 参数进行消息通信：

```python
async def my_command(self, user_id, group_id, command_text, websocket=None, **kwargs):
    """通过websocket发送消息"""
    
    if websocket and not websocket.closed:
        # 发送群组消息
        await send_group_message(websocket, group_id, "消息内容")
        
        # 发送私聊消息
        await send_private_message(websocket, user_id, "私聊消息")
```

### 系统监控 API

在命令中通过访问 `SystemMonitor` 的功能：

```python
from system_monitor import SystemMonitor

async def sysinfo_command(self, user_id, group_id, command_text, **kwargs):
    """获取系统信息"""
    
    monitor = SystemMonitor(self.logger)
    
    # 获取系统统计
    stats = monitor.get_system_stats()
    if stats:
        info = monitor.format_system_info(stats)
        return info
    
    # 获取进程信息
    proc_info = monitor.get_process_info("java")
    return proc_info
    
    # 获取磁盘信息
    disk_info = monitor.get_disk_info("/")
    return disk_info
    
    # 获取网络信息
    net_info = monitor.get_network_info()
    return net_info
```

#### SystemMonitor 完整 API

```python
# 获取系统统计信息
stats: SystemStats = monitor.get_system_stats()
# 返回: CPU, 内存, 磁盘, 网络等统计

# 获取当天网络使用量
sent, recv = monitor.get_daily_network_usage()

# 格式化字节为可读格式
readable: str = monitor.format_bytes(1024*1024)  # "1.00 MB"

# 格式化网络速度
speed_str: str = monitor.format_speed(2.5)  # "2.50 MB/s"

# 获取详细CPU信息
cpu_info: Dict = monitor.get_detailed_cpu_info()

# 获取系统运行时间字符串
uptime: str = monitor.get_uptime_string(boot_time)

# 格式化系统信息
info: str = monitor.format_system_info(stats)

# 获取进程信息（如java进程）
proc_info: str = monitor.get_process_info("java")

# 获取磁盘信息
disk_info: str = monitor.get_disk_info("/")

# 获取网络信息
net_info: str = monitor.get_network_info()
```

---

## 高级功能

### 1. 插件间通信

```python
# 插件 A：触发事件
async def notify_plugin_b(self, user_id, group_id, command_text, **kwargs):
    """通知插件 B"""
    await self.plugin_manager.trigger_event(
        "plugin_a_event",
        message="Hello from A",
        timestamp=time.time()
    )
    return "事件已发送"

# 插件 B：监听事件
async def on_load(self, plugin_manager):
    plugin_manager.register_event_listener(
        "plugin_a_event",
        self.on_event_from_a
    )
    return True

async def on_event_from_a(self, message: str, timestamp: float):
    self.logger.info(f"收到消息: {message}")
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
        self.state = self._load_state()
        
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
        
        return {"counter": 0, "users": {}}
    
    def _save_state(self):
        """保存状态到文件"""
        try:
            with open(self.STATE_FILE, 'w') as f:
                json.dump(self.state, f, indent=2, ensure_ascii=False)
        except Exception as e:
            self.logger.error(f"保存状态失败: {e}")
    
    async def on_unload(self):
        """卸载前保存状态"""
        self._save_state()
    
    async def handle_state(self, user_id, group_id, command_text, **kwargs):
        """操作状态的命令"""
        parts = command_text.split()
        
        if not parts:
            return f"当前计数: {self.state['counter']}"
        
        if parts[0] == "inc":
            self.state['counter'] += 1
            self._save_state()
            return f"计数已增加: {self.state['counter']}"
        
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
        plugin_manager.register_command(
            command_name="async",
            handler=self.handle_async_command,
            cooldown=5
        )
        return True
    
    async def handle_async_command(self, user_id, group_id, command_text, **kwargs):
        """演示长时间运行的异步操作"""
        try:
            result = await asyncio.wait_for(
                self.long_running_operation(command_text),
                timeout=15.0
            )
            return f"操作完成: {result}"
        
        except asyncio.TimeoutError:
            return "操作超时，请稍后重试"
        except Exception as e:
            self.logger.error(f"异步操作失败: {e}", exc_info=True)
            return f"操作失败: {str(e)}"
    
    async def long_running_operation(self, param: str):
        """长时间运行的操作"""
        for i in range(10):
            await asyncio.sleep(1)
            self.logger.debug(f"进度: {i+1}/10")
        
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
            player_info = rcon_client.get_player_list()
            
            lines = [
                "服务器信息",
                "=" * 20,
                f"在线玩家: {player_info.current_players}/{player_info.max_players}",
            ]
            
            if player_info.player_names:
                lines.append(f"玩家: {', '.join(player_info.player_names)}")
            else:
                lines.append("暂无玩家在线")
            
            return "\n".join(lines)
        
        except Exception as e:
            self.logger.error(f"查询失败: {e}")
            return f"查询失败: {str(e)}"
```

### 5. 访问配置信息

```python
async def config_aware_command(self, user_id, group_id, command_text,
                              config_manager=None, **kwargs):
    """访问配置信息的命令"""
    
    if config_manager is None:
        return "配置管理器不可用"
    
    # 检查权限
    is_admin = config_manager.is_admin(user_id)
    
    # 获取服务器信息
    timeout = config_manager.get_server_startup_timeout()
    
    # 检查功能启用状态
    msmp_enabled = config_manager.is_msmp_enabled()
    rcon_enabled = config_manager.is_rcon_enabled()
    
    # 检查命令启用状态
    list_enabled = config_manager.is_command_enabled("list")
    
    return f"管理员: {is_admin}, MSMP: {msmp_enabled}, RCON: {rcon_enabled}"
```

---

## 最佳实践

### 错误处理

```python
class RobustPlugin(BotPlugin):
    name = "Robust Plugin"
    version = "1.0.0"
    author = "Developer"
    description = "展示错误处理最佳实践"
    
    async def on_load(self, plugin_manager):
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
            self.logger.debug(f"开始执行 {operation}")
            
            # 验证输入
            if not command_text or len(command_text) > 1000:
                self.logger.warning(f"{operation} 输入验证失败")
                return "输入无效"
            
            # 执行操作
            result = await self.perform_operation(command_text)
            
            self.logger.info(f"{operation} 执行成功")
            return result
        
        except ValueError as e:
            self.logger.warning(f"{operation} 数据错误: {e}")
            return f"数据错误: {str(e)}"
        
        except TimeoutError:
            self.logger.warning(f"{operation} 超时")
            return "操作超时"
        
        except Exception as e:
            self.logger.error(
                f"{operation} 出现意外错误: {e}",
                exc_info=True
            )
            return f"操作失败: {str(e)}"
    
    async def perform_operation(self, param: str):
        """执行具体操作"""
        await asyncio.sleep(0.5)
        return f"操作完成: {param}"
```

### 资源清理

```python
class ResourcePlugin(BotPlugin):
    name = "Resource Plugin"
    version = "1.0.0"
    author = "Developer"
    description = "演示资源管理"
    
    async def on_load(self, plugin_manager):
        self.resources = []
        
        plugin_manager.register_command(
            command_name="resource",
            handler=self.handle_resource
        )
        return True
    
    async def on_unload(self):
        """清理所有资源"""
        for resource in self.resources:
            try:
                if hasattr(resource, 'close'):
                    await resource.close()
                elif hasattr(resource, '__aenter__'):
                    await resource.__aexit__(None, None, None)
            except Exception as e:
                self.logger.error(f"清理资源失败: {e}")
        
        self.resources.clear()
    
    async def handle_resource(self, user_id, group_id, command_text, **kwargs):
        """使用资源的命令"""
        try:
            # 创建资源
            resource = await self.create_resource(command_text)
            self.resources.append(resource)
            
            return "资源已创建"
        
        except Exception as e:
            self.logger.error(f"创建资源失败: {e}", exc_info=True)
            return f"失败: {str(e)}"
    
    async def create_resource(self, param: str):
        """创建资源"""
        # 实现资源创建逻辑
        pass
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
            self._load_history()
            self.plugin_manager = plugin_manager
            
            # 注册多个命令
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
                description="显示计算历史"
            )
            
            plugin_manager.register_command(
                command_name="calc_clear",
                handler=self.clear_history,
                names=["calc_clear"],
                description="清除计算历史",
                admin_only=True
            )
            
            # 注册事件监听
            plugin_manager.register_event_listener(
                "server_started",
                self.on_server_started
            )
            
            self.logger.info(
                f"{self.name} v{self.version} 已加载，"
                f"历史记录数: {len(self.history)}"
            )
            return True
        
        except Exception as e:
            self.logger.error(f"加载插件失败: {e}", exc_info=True)
            return False
    
    async def on_unload(self):
        """卸载插件"""
        self._save_history()
        self.logger.info("插件已卸载")
    
    async def calculate(self, user_id, group_id, command_text, **kwargs):
        """处理计算命令"""
        try:
            if not command_text.strip():
                return "请输入数学表达式"
            
            expression = command_text.strip()
            
            if not self._validate_expression(expression):
                return "表达式包含非法字符"
            
            result = eval(expression)
            self._add_to_history(expression, result, user_id)
            
            return f"计算结果: {expression} = {result}"
        
        except ZeroDivisionError:
            return "错误: 除以零"
        except SyntaxError:
            return "错误: 表达式语法错误"
        except Exception as e:
            return f"计算失败: {str(e)}"
    
    async def show_history(self, user_id, group_id, command_text, **kwargs):
        """显示计算历史"""
        if not self.history:
            return "历史记录为空"
        
        count = 10
        if command_text.strip():
            try:
                count = min(int(command_text.strip()), 50)
            except ValueError:
                return "请输入有效的数字"
        
        recent = self.history[-count:]
        lines = ["最近计算结果:", "-" * 40]
        
        for i, record in enumerate(recent, 1):
            time_str = record['time'].split('T')[1][:8]
            lines.append(
                f"{i}. [{time_str}] {record['expression']} = {record['result']}"
            )
        
        return "\n".join(lines)
    
    async def clear_history(self, user_id, group_id, command_text, **kwargs):
        """清除计算历史"""
        old_count = len(self.history)
        self.history.clear()
        self._save_history()
        
        return f"已清除 {old_count} 条记录"
    
    async def on_server_started(self):
        """服务器启动时调用"""
        self.logger.info("服务器已启动")
    
    def _validate_expression(self, expr: str) -> bool:
        """验证表达式是否安全"""
        allowed = set("0123456789+-*/() .")
        return all(c in allowed for c in expr)
    
    def _add_to_history(self, expression: str, result, user_id: int):
        """添加到历史记录"""
        self.history.append({
            "expression": expression,
            "result": result,
            "user_id": user_id,
            "time": datetime.now().isoformat()
        })
        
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

### Q2: 如何访问配置信息?

```python
async def my_command(self, user_id, group_id, command_text, 
                    config_manager=None, **kwargs):
    if config_manager:
        is_admin = config_manager.is_admin(user_id)
        admins = config_manager.get_qq_admins()
        return f"您是管理员: {is_admin}"
```

### Q3: 插件热重载有什么注意事项?

- 避免在全局作用域存储重要状态
- 在 `on_unload` 中保存状态
- 在 `on_load` 中恢复状态
- 避免循环导入

### Q4: 如何调试插件?

```python
# 使用日志记录不同级别的信息
self.logger.debug("详细调试信息")
self.logger.info("一般信息")
self.logger.warning("警告信息")
self.logger.error("错误信息", exc_info=True)

# 查看日志文件
# logs/msmp_qqbot.log - 主日志
# logs/error.log - 错误日志
```

### Q5: 如何与其他插件通信?

```python
# 发送事件
await self.plugin_manager.trigger_event("my_event", data)

# 监听事件
plugin_manager.register_event_listener("other_event", self.handler)

# 获取其他插件
other_plugin = self.plugin_manager.get_plugin("other_plugin_name")
if other_plugin:
    # 调用其他插件的方法
    pass
```

### Q6: 如何处理异步操作超时?

```python
import asyncio

try:
    result = await asyncio.wait_for(
        self.long_operation(),
        timeout=30.0  # 30秒超时
    )
except asyncio.TimeoutError:
    return "操作超时"
except Exception as e:
    self.logger.error(f"操作失败: {e}", exc_info=True)
    return f"失败: {str(e)}"
```

### Q7: 插件文件放在哪里?

所有插件文件应该放在项目根目录的 `plugins/` 文件夹中，每个插件对应一个 `.py` 文件。

### Q8: 如何测试插件?

1. 将插件文件放在 `plugins/` 文件夹
2. 启动机器人，机器人会自动加载插件
3. 使用 `#plugins` 命令查看已加载的插件
4. 使用 `#reload_plugin <plugin_name>` 进行热重载
5. 查看日志文件查看调试信息

### Q9: 插件可以访问服务器日志吗?

```python
# 在命令处理函数中，可以通过以下方式获取日志
# 但需要访问qq_server对象，通常不直接提供给插件
# 可以通过其他手段（如配置文件、事件监听）来实现相关功能
```

### Q10: 如何实现插件配置?

```python
# 在 on_load 中设置默认配置
async def on_load(self, plugin_manager):
    self.config = {
        "timeout": 30,
        "retries": 3,
        "enabled_features": ["feature1", "feature2"]
    }
    # 可以从配置文件加载配置
    return True
```

---

## 文档更新日期

最后更新: 2025.10.27
支持版本: MSMP_QQBot-v1.2.1+