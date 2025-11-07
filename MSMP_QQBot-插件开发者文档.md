# MSMP_QQBot 插件开发者文档

**版本**: 1.2.6+  
**最后更新**: 2025-11-7  

---

## 目录

1. [快速开始](#快速开始)
2. [插件基础](#插件基础)
3. [核心接口 - PluginManager](#核心接口---pluginmanager)
4. [命令系统](#命令系统)
5. [事件系统](#事件系统)
6. [日志访问](#日志访问)
7. [服务器交互](#服务器交互)
8. [插件查询与管理](#插件查询与管理)
9. [配置与状态管理](#配置与状态管理)
10. [最佳实践](#最佳实践)
11. [完整示例](#完整示例)
12. [常见问题](#常见问题)

---

## 快速开始

### 插件目录结构

```
plugins/
├── my_plugin/
│   ├── __init__.py           # 可选
│   └── my_plugin.py          # 主文件
└── simple_plugin.py          # 或直接在plugins目录下
```

### 最简单的插件

```python
from plugin_manager import BotPlugin

class MyPlugin(BotPlugin):
    name = "我的第一个插件"
    version = "1.0.0"
    author = "你的名字"
    description = "一个简单的测试插件"
    
    async def on_load(self, plugin_manager):
        """插件加载时调用"""
        self.logger.info(f"{self.name} 已加载!")
        return True
    
    async def on_unload(self):
        """插件卸载时调用"""
        self.logger.info(f"{self.name} 已卸载!")
```

---

## 插件基础

### 插件类定义

所有插件都必须继承 `BotPlugin` 类并实现必要的方法。

```python
from plugin_manager import BotPlugin

class MyPlugin(BotPlugin):
    # 必须定义的元数据
    name = "插件显示名称"
    version = "1.0.0"
    author = "作者名字"
    description = "插件描述"
    
    def __init__(self, logger):
        super().__init__(logger)
        self.dependencies = []  # 依赖的其他插件
        self.config = {}        # 插件配置
        self.enabled = True     # 是否启用
```

### 必实现的方法

#### `async def on_load(plugin_manager) -> bool`

**调用时机**: 插件加载时  
**参数**: 
- `plugin_manager`: 插件管理器实例
**返回值**: True 表示加载成功，False 表示加载失败
**用途**: 初始化插件，注册命令和事件

```python
async def on_load(self, plugin_manager):
    self.logger.info("正在初始化插件...")
    
    try:
        # 初始化你的插件
        self.plugin_manager = plugin_manager
        
        # 注册命令
        plugin_manager.register_command(
            command_name="mycommand",
            handler=self.handle_my_command,
            names=["mycommand", "mc"],
            description="我的命令",
            admin_only=False
        )
        
        self.logger.info("插件初始化完成!")
        return True
    except Exception as e:
        self.logger.error(f"插件初始化失败: {e}")
        return False
```

#### `async def on_unload()`

**调用时机**: 插件卸载时  
**用途**: 清理资源、关闭连接等

```python
async def on_unload(self):
    self.logger.info("正在清理插件资源...")
    
    # 关闭数据库连接、文件句柄等
    if hasattr(self, 'db_connection'):
        await self.db_connection.close()
    
    self.logger.info("插件资源清理完成!")
```

### 可选的方法

#### `async def on_reload()`

**调用时机**: 插件热重载时  
**用途**: 重新初始化插件，恢复状态

```python
async def on_reload(self):
    self.logger.info("正在重新加载插件...")
    # 重新初始化必要的资源
```

#### `async def on_config_reload(old_config, new_config)`

**调用时机**: 配置文件重新加载时  
**参数**:
- `old_config`: 旧配置字典
- `new_config`: 新配置字典
**用途**: 更新插件配置，无需重启插件

```python
async def on_config_reload(self, old_config, new_config):
    self.logger.info("配置已更新")
    # 更新插件配置
    if 'my_plugin' in new_config:
        self.config.update(new_config['my_plugin'])
```

#### `def get_plugin_help() -> str`

**用途**: 提供插件的帮助信息（显示在全局 help 命令中）
**返回值**: 帮助文本字符串

```python
def get_plugin_help(self) -> str:
    return """
【我的插件】v1.0.0
作者: 你的名字
说明: 这是我的插件

命令列表:
• /mycommand - 执行我的命令
  用法: /mycommand <参数>
    """
```

---

## 核心接口 - PluginManager

PluginManager 是插件与系统交互的主要接口。在 `on_load` 中接收的 `plugin_manager` 对象提供以下接口。

### 命令注册接口

#### `register_command(command_name, handler, names=None, admin_only=False, description="", usage="", cooldown=0, command_key="")`

**功能**: 注册一个新命令  
**参数**:
- `command_name` (str): 命令的唯一标识符
- `handler` (Callable): 命令处理函数（必须是异步函数）
- `names` (List[str]): 命令的别名列表，默认为 [command_name]
- `admin_only` (bool): 是否仅限管理员使用，默认 False
- `description` (str): 命令描述，会显示在 help 中
- `usage` (str): 命令使用说明示例
- `cooldown` (int): 冷却时间（秒），0 表示无冷却
- `command_key` (str): 命令键，用于配置管理

**返回值**: 无  
**示例**:
```python
plugin_manager.register_command(
    command_name="weather",
    handler=self.handle_weather,
    names=["天气", "weather", "w"],
    description="查询天气信息",
    usage="/天气 <城市>",
    cooldown=5
)
```

#### `unregister_command(command_name) -> bool`

**功能**: 注销已注册的命令  
**参数**:
- `command_name` (str): 要注销的命令唯一标识符

**返回值**: 注销是否成功 (bool)  
**示例**:
```python
if plugin_manager.unregister_command("weather"):
    print("命令已注销")
```

#### `update_command(command_name, **updates) -> bool`

**功能**: 更新命令的属性  
**参数**:
- `command_name` (str): 命令标识符
- `**updates`: 要更新的属性（如 description, cooldown 等）

**返回值**: 更新是否成功 (bool)  
**示例**:
```python
plugin_manager.update_command(
    "weather",
    cooldown=10,
    description="查询任意城市的天气信息"
)
```

#### `get_registered_commands() -> Dict[str, Dict[str, Any]]`

**功能**: 获取所有已注册的命令  
**返回值**: 命令字典，键为命令名，值为命令信息
```python
{
    "weather": {
        "names": ["天气", "weather"],
        "admin_only": False,
        "description": "查询天气",
        "cooldown": 5
    }
}
```

**示例**:
```python
all_commands = plugin_manager.get_registered_commands()
for cmd_name, cmd_info in all_commands.items():
    print(f"命令: {cmd_name}, 别名: {cmd_info['names']}")
```

### 事件管理接口

#### `register_event_listener(event_name, listener)`

**功能**: 注册事件监听器  
**参数**:
- `event_name` (str): 事件名称
- `listener` (Callable): 事件处理函数（可以是异步或同步函数）

**返回值**: 无  
**示例**:
```python
plugin_manager.register_event_listener("server_started", self.on_server_start)
plugin_manager.register_event_listener("player_join", self.on_player_join)
```

#### `remove_event_listener(event_name, listener) -> bool`

**功能**: 移除指定事件的监听器  
**参数**:
- `event_name` (str): 事件名称
- `listener` (Callable): 要移除的监听器函数

**返回值**: 移除是否成功 (bool)  
**示例**:
```python
plugin_manager.remove_event_listener("server_started", self.on_server_start)
```

#### `has_event_listener(event_name) -> bool`

**功能**: 检查是否有指定事件的监听器  
**参数**:
- `event_name` (str): 事件名称

**返回值**: 是否有监听器 (bool)  
**示例**:
```python
if plugin_manager.has_event_listener("server_started"):
    print("已注册监听器")
```

#### `async trigger_event(event_name, *args, **kwargs)`

**功能**: 触发自定义事件，调用所有监听该事件的处理函数  
**参数**:
- `event_name` (str): 事件名称
- `*args`: 位置参数，会传递给监听器
- `**kwargs`: 关键字参数，会传递给监听器

**返回值**: 无  
**示例**:
```python
await plugin_manager.trigger_event(
    "custom_event",
    "参数1",
    player_name="Steve",
    action="special"
)
```

#### `get_registered_events() -> Dict[str, int]`

**功能**: 获取所有已注册的事件及其监听器数量  
**返回值**: 字典，键为事件名，值为监听器数量
```python
{
    "server_started": 3,
    "player_join": 2,
    "custom_event": 1
}
```

**示例**:
```python
events = plugin_manager.get_registered_events()
for event_name, count in events.items():
    print(f"事件 {event_name} 有 {count} 个监听器")
```

### 插件查询接口

#### `get_plugin(plugin_name) -> Optional[BotPlugin]`

**功能**: 获取指定插件实例  
**参数**:
- `plugin_name` (str): 插件模块名（如 "plugin_name" 或 "subfolder.plugin_name"）

**返回值**: 插件实例或 None  
**示例**:
```python
weather_plugin = plugin_manager.get_plugin("weather_plugin")
if weather_plugin:
    print(f"找到插件: {weather_plugin.name}")
```

#### `get_all_plugins() -> Dict[str, BotPlugin]`

**功能**: 获取所有已加载的插件  
**返回值**: 字典，键为插件模块名，值为插件实例  
**示例**:
```python
all_plugins = plugin_manager.get_all_plugins()
for module_name, plugin in all_plugins.items():
    print(f"{module_name}: {plugin.name} v{plugin.version}")
```

#### `find_plugin_by_name(search_name) -> Optional[BotPlugin]`

**功能**: 通过插件显示名称或模块名查找插件（支持模糊匹配）  
**参数**:
- `search_name` (str): 搜索名称

**返回值**: 找到的插件实例或 None  
**搜索规则**:
1. 精确匹配模块名
2. 包含匹配显示名称
3. 模糊匹配

**示例**:
```python
# 精确匹配
plugin = plugin_manager.find_plugin_by_name("weather_plugin")

# 按显示名称查找
plugin = plugin_manager.find_plugin_by_name("天气")

# 模糊查找
plugin = plugin_manager.find_plugin_by_name("天")
```

#### `get_plugin_search_hints(search_name) -> List[str]`

**功能**: 获取插件搜索建议列表  
**参数**:
- `search_name` (str): 搜索关键词

**返回值**: 匹配的插件显示名称列表  
**示例**:
```python
hints = plugin_manager.get_plugin_search_hints("天")
# 返回: ["天气查询 (文件名: weather_plugin)", "天聊 (文件名: chat_plugin)"]
```

#### `get_plugin_info(plugin_name) -> Optional[Dict[str, Any]]`

**功能**: 获取插件的详细信息  
**参数**:
- `plugin_name` (str): 插件模块名

**返回值**: 包含插件信息的字典或 None
```python
{
    "name": "天气查询",
    "version": "1.0.0",
    "author": "开发者",
    "description": "查询天气信息",
    "enabled": True,
    "dependencies": []
}
```

**示例**:
```python
info = plugin_manager.get_plugin_info("weather_plugin")
print(f"插件名: {info['name']}")
print(f"版本: {info['version']}")
```

#### `list_plugins() -> List[Dict[str, Any]]`

**功能**: 列出所有已加载插件的信息  
**返回值**: 插件信息字典列表  
**示例**:
```python
plugins_list = plugin_manager.list_plugins()
for plugin_info in plugins_list:
    print(f"{plugin_info['name']} - {plugin_info['author']}")
```

#### `search_plugins_by_author(author) -> List[BotPlugin]`

**功能**: 按作者名称搜索插件  
**参数**:
- `author` (str): 作者名称

**返回值**: 匹配的插件实例列表  
**示例**:
```python
plugins = plugin_manager.search_plugins_by_author("官方")
for plugin in plugins:
    print(f"{plugin.name} - {plugin.author}")
```

#### `get_plugin_dependencies(plugin_name) -> List[str]`

**功能**: 获取插件的依赖插件列表  
**参数**:
- `plugin_name` (str): 插件模块名

**返回值**: 依赖的插件模块名列表  
**示例**:
```python
deps = plugin_manager.get_plugin_dependencies("advanced_plugin")
print(f"依赖: {', '.join(deps)}")
```

#### `get_all_plugin_info() -> List[Dict[str, Any]]`

**功能**: 获取所有插件的完整信息  
**返回值**: 包含所有插件详细信息的列表
```python
[
    {
        "file_name": "weather_plugin",
        "name": "天气查询",
        "version": "1.0.0",
        "author": "开发者",
        "description": "查询天气",
        "enabled": True,
        "dependencies": [],
        "config": {}
    },
    ...
]
```

#### `get_plugin_status() -> str`

**功能**: 获取插件系统的整体状态信息  
**返回值**: 格式化的状态字符串  
**示例**:
```python
status = plugin_manager.get_plugin_status()
print(status)
# 输出:
# 插件系统状态
# ====================
# 已加载插件: 5
# 注册命令: 20
# 事件监听器: 15
# 
# 已加载插件列表:
#   • 天气查询 v1.0.0 - 开发者
#     描述: 查询天气信息
#     状态: 可用
```

---

## 命令系统

### 创建命令处理函数

命令处理函数必须是异步函数，接收特定参数。

```python
async def handle_my_command(self, 
                           user_id: int,
                           group_id: int,
                           command_text: str,
                           **kwargs) -> Optional[str]:
    """
    命令处理函数
    
    Args:
        user_id: 执行命令的用户ID
        group_id: 执行命令的群组ID（私聊时为0）
        command_text: 命令参数（不包括命令名）
        **kwargs: 其他参数（如 websocket, is_private 等）
    
    Returns:
        返回要发送给用户的消息，或 None 表示不回复
    """
    self.logger.info(f"用户 {user_id} 执行了命令，参数: {command_text}")
    
    # 处理命令
    if not command_text:
        return "请提供参数"
    
    # 返回响应
    return f"你输入了: {command_text}"
```

### 注册命令

```python
async def on_load(self, plugin_manager):
    # 基础命令
    plugin_manager.register_command(
        command_name="hello",
        handler=self.handle_hello,
        names=["hello", "hi", "你好"],
        description="问候命令",
        usage="/hello <名字>"
    )
    
    # 管理员命令（仅限管理员使用）
    plugin_manager.register_command(
        command_name="admin_action",
        handler=self.handle_admin_action,
        names=["admin"],
        admin_only=True,
        description="管理员操作",
        cooldown=10
    )
    
    return True

async def handle_hello(self, user_id: int, group_id: int, command_text: str, **kwargs):
    name = command_text or "访客"
    return f"你好, {name}! 👋"
```

### 命令最佳实践

```python
async def handle_command(self, user_id: int, group_id: int, 
                        command_text: str, **kwargs) -> Optional[str]:
    try:
        # 1. 参数检验
        if not command_text:
            return "请输入参数: /cmd <参数>"
        
        # 2. 权限检查（如果需要）
        # if user_id not in allowed_users:
        #     return "你没有权限执行此命令"
        
        # 3. 参数解析
        args = command_text.split()
        
        # 4. 执行业务逻辑
        result = await self.do_something(args)
        
        # 5. 返回结果
        return f"执行成功: {result}"
        
    except ValueError as e:
        return f"参数错误: {e}"
    except Exception as e:
        self.logger.error(f"执行命令失败: {e}", exc_info=True)
        return f"执行失败: {e}"
```

---

## 事件系统

### 内置事件

| 事件名 | 参数 | 说明 |
|------|------|------|
| `server_started` | 无 | 服务器启动完成 |
| `server_stopping` | 无 | 服务器正在停止 |
| `player_join` | player_name: str | 玩家加入 |
| `player_leave` | player_name: str | 玩家离开 |

### 监听事件

```python
async def on_load(self, plugin_manager):
    # 注册事件监听器
    plugin_manager.register_event_listener("server_started", self.on_server_start)
    plugin_manager.register_event_listener("player_join", self.on_player_join)
    
    return True

async def on_server_start(self):
    self.logger.info("服务器已启动!")

async def on_player_join(self, player_name):
    self.logger.info(f"玩家 {player_name} 加入了游戏")
    # 可以在这里发送欢迎消息等
```

### 触发自定义事件

```python
async def some_method(self):
    # 触发自定义事件
    await self.plugin_manager.trigger_event(
        "custom_event",
        player_name="Steve",
        action="special_action"
    )
```

---

## 日志访问

### 访问服务器日志

插件可以访问 Minecraft 服务器的实时日志。

#### `get_server_logs(lines=50) -> List[str]`

**功能**: 获取最近的服务器日志行  
**参数**:
- `lines` (int): 获取的日志行数，默认 50 行

**返回值**: 日志行列表，最新的日志在后  
**示例**:
```python
recent_logs = self.plugin_manager.get_server_logs(20)
for log in recent_logs:
    print(log)
```

#### `get_latest_server_log() -> Optional[str]`

**功能**: 获取最新的一行服务器日志  
**返回值**: 最新的日志行，如果无日志返回 None  
**示例**:
```python
latest = self.plugin_manager.get_latest_server_log()
if latest:
    print(f"最新日志: {latest}")
```

#### `search_server_logs(keyword, lines=100) -> List[str]`

**功能**: 搜索包含特定关键字的日志  
**参数**:
- `keyword` (str): 搜索关键字
- `lines` (int): 搜索范围（最近 N 行日志），默认 100 行

**返回值**: 匹配的日志行列表  
**示例**:
```python
error_logs = self.plugin_manager.search_server_logs("ERROR", lines=100)
for log in error_logs:
    print(log)
```

#### `get_server_logs_info() -> Dict[str, Any]`

**功能**: 获取服务器日志系统的详细信息  
**返回值**: 包含日志统计信息的字典
```python
{
    'current_lines': 150,      # 当前日志行数
    'max_lines': 1000,         # 最大容量
    'usage_percent': 15.0,     # 使用百分比
    'memory_usage_kb': 22.5,   # 内存使用量
    'status': 'running'        # 服务器状态
}
```

**示例**:
```python
info = self.plugin_manager.get_server_logs_info()
print(f"日志使用率: {info['usage_percent']:.1f}%")
print(f"内存占用: {info['memory_usage_kb']:.2f}KB")
```

#### `clear_server_logs() -> bool`

**功能**: 清空内存中的日志缓冲区  
**返回值**: 清空是否成功 (bool)  
**注意**: 这只清空内存中的日志，不影响磁盘上的日志文件  
**示例**:
```python
if self.plugin_manager.clear_server_logs():
    print("日志已清空")
```

### 使用自己的日志

```python
# 使用插件专属的日志记录器
self.logger.debug("调试信息")
self.logger.info("普通信息")
self.logger.warning("警告信息")
self.logger.error("错误信息")
self.logger.exception("异常信息")  # 自动记录堆栈跟踪
```

---

## 服务器交互

### 获取服务器状态

#### `get_server_status() -> Dict[str, Any]`

**功能**: 获取 Minecraft 服务器的详细运行状态  
**返回值**: 包含服务器状态信息的字典
```python
{
    'is_running': True,         # 服务器是否正在运行
    'pid': 12345,               # 进程 ID（运行中时有值）
    'return_code': None,        # 返回码（已停止时有值）
    'log_file': '/path/to/log', # 日志文件路径
    'is_stopping': False        # 是否正在停止中
}
```

**示例**:
```python
status = self.plugin_manager.get_server_status()
if status['is_running']:
    print(f"服务器运行中，PID: {status['pid']}")
else:
    print(f"服务器已停止，返回码: {status['return_code']}")
```

#### `is_server_running() -> bool`

**功能**: 快速检查服务器是否正在运行  
**返回值**: 服务器是否正在运行 (bool)  
**示例**:
```python
if self.plugin_manager.is_server_running():
    print("服务器正在运行")
else:
    print("服务器未运行")
```

---

## 插件查询与管理

### 检查依赖

```python
class MyPlugin(BotPlugin):
    def __init__(self, logger):
        super().__init__(logger)
        self.dependencies = ['base_plugin', 'utils_plugin']
    
    async def on_load(self, plugin_manager):
        # 检查所有依赖
        for dep in self.dependencies:
            if not plugin_manager.get_plugin(dep):
                self.logger.error(f"依赖插件 {dep} 未找到")
                return False
        
        return True
```

### 与其他插件交互

```python
async def on_load(self, plugin_manager):
    # 获取其他插件
    base_plugin = plugin_manager.find_plugin_by_name("base_plugin")
    
    if base_plugin and hasattr(base_plugin, 'do_something'):
        # 直接调用其他插件的方法
        result = await base_plugin.do_something("参数")
    
    # 或者使用通用方法
    result = plugin_manager.call_plugin_method(
        "base_plugin",
        "do_something",
        "参数"
    )
```

---

## 配置与状态管理

### 保存插件配置

```python
class MyPlugin(BotPlugin):
    async def on_load(self, plugin_manager):
        self.plugin_manager = plugin_manager
        
        # 从配置加载设置
        config = plugin_manager.get_plugin_config("my_plugin")
        if config:
            self.timeout = config.get('timeout', 30)
            self.retry_count = config.get('retry_count', 3)
        else:
            # 使用默认配置
            self.timeout = 30
            self.retry_count = 3
            
            # 保存默认配置
            plugin_manager.set_plugin_config("my_plugin", {
                'timeout': self.timeout,
                'retry_count': self.retry_count
            })
        
        return True
```

### 配置热更新处理

```python
async def on_config_reload(self, old_config, new_config):
    """配置重新加载时调用"""
    try:
        # 获取新的插件配置
        new_plugin_config = new_config.get('my_plugin', {})
        
        if not new_plugin_config:
            self.logger.warning("配置中未找到插件配置")
            return
        
        # 更新插件状态
        if 'timeout' in new_plugin_config:
            self.timeout = new_plugin_config['timeout']
            self.logger.info(f"已更新超时时间: {self.timeout}秒")
        
        if 'retry_count' in new_plugin_config:
            self.retry_count = new_plugin_config['retry_count']
            self.logger.info(f"已更新重试次数: {self.retry_count}次")
        
        self.logger.info("插件配置已成功更新")
        
    except Exception as e:
        self.logger.error(f"配置更新失败: {e}")
```

---

## 最佳实践

### 错误处理

```python
async def handle_my_command(self, user_id: int, group_id: int, 
                           command_text: str, **kwargs) -> Optional[str]:
    """包含完善错误处理的命令处理函数"""
    try:
        # 1. 输入验证
        if not command_text:
            return "请提供参数"
        
        # 2. 权限检查
        if user_id not in allowed_users:
            return "权限不足"
        
        # 3. 参数解析
        try:
            args = command_text.split()
            if len(args) < 2:
                return "参数数量不足"
        except ValueError as e:
            return f"参数解析失败: {e}"
        
        # 4. 执行业务逻辑
        try:
            result = await asyncio.wait_for(
                self._do_business_logic(args),
                timeout=30.0
            )
        except asyncio.TimeoutError:
            return "操作超时，请稍后重试"
        except ValueError as e:
            return f"业务逻辑错误: {e}"
        
        # 5. 返回结果
        return f"操作成功: {result}"
    
    except KeyError as e:
        self.logger.error(f"缺少必要的配置: {e}")
        return "系统配置错误，请联系管理员"
    
    except Exception as e:
        # 记录完整的错误堆栈信息
        self.logger.error(f"命令执行异常: {e}", exc_info=True)
        return "发生未预期的错误，请查看日志"

### 日志记录

```python
# 根据日志级别记录
self.logger.debug("调试信息，通常在开发时使用")
self.logger.info("普通信息，记录重要的事件")
self.logger.warning("警告信息，可能的问题")
self.logger.error("错误信息，发生了问题但程序继续运行")
self.logger.exception("异常信息，自动包含堆栈跟踪")

# 推荐做法
try:
    result = do_something()
except SpecificError as e:
    self.logger.error(f"处理失败 [用户:{user_id}]: {e}")
except Exception as e:
    # 仅在必要时使用 exception
    self.logger.exception("发生意外异常")
```

### 资源管理

```python
class ResourcePlugin(BotPlugin):
    async def on_load(self, plugin_manager):
        # 初始化资源
        self.file_handle = open('data.txt', 'r')
        self.database = await initialize_db()
        return True
    
    async def on_unload(self):
        """确保所有资源都被正确释放"""
        # 1. 关闭文件
        if self.file_handle:
            self.file_handle.close()
        
        # 2. 关闭数据库
        if self.database:
            await self.database.close()
        
        # 3. 取消异步任务
        if hasattr(self, 'bg_task') and self.bg_task:
            self.bg_task.cancel()
        
        self.logger.info("所有资源已正确释放")
```

### 异步操作

```python
import aiohttp
import asyncio

class AsyncPlugin(BotPlugin):
    async def on_load(self, plugin_manager):
        self.session = aiohttp.ClientSession()
        return True
    
    async def on_unload(self):
        await self.session.close()
    
    async def fetch_data(self, url):
        """异步获取数据"""
        try:
            async with self.session.get(url, timeout=aiohttp.ClientTimeout(total=10)) as response:
                if response.status == 200:
                    return await response.json()
                else:
                    self.logger.error(f"请求失败: {response.status}")
                    return None
        except asyncio.TimeoutError:
            self.logger.error("请求超时")
            return None
        except Exception as e:
            self.logger.error(f"获取数据失败: {e}")
            return None
```

---

## 完整示例

### 天气查询插件

```python
from plugin_manager import BotPlugin
import aiohttp
import asyncio
import time

class WeatherPlugin(BotPlugin):
    name = "天气查询"
    version = "1.0.0"
    author = "插件开发者"
    description = "查询城市天气信息"
    
    def __init__(self, logger):
        super().__init__(logger)
        self.config = {
            'api_url': 'https://api.weatherapi.com/v1/current.json',
            'timeout': 10,
            'cache_ttl': 3600
        }
        self.session = None
        self.cache = {}
    
    async def on_load(self, plugin_manager):
        """插件加载"""
        self.plugin_manager = plugin_manager
        
        # 创建 HTTP 会话
        self.session = aiohttp.ClientSession()
        
        # 注册命令
        plugin_manager.register_command(
            command_name="weather",
            handler=self.handle_weather,
            names=["天气", "weather", "w"],
            description="查询城市天气",
            usage="/天气 <城市名>",
            cooldown=5
        )
        
        self.logger.info("天气查询插件已加载")
        return True
    
    async def on_unload(self):
        """插件卸载"""
        if self.session:
            await self.session.close()
        self.logger.info("天气查询插件已卸载")
    
    async def handle_weather(self, user_id: int, group_id: int, 
                            command_text: str, **kwargs) -> str:
        """处理天气查询命令"""
        if not command_text:
            return "请指定城市名，例如: /天气 北京"
        
        city = command_text.strip()
        
        try:
            # 检查缓存
            if city in self.cache:
                cached_time, cached_data = self.cache[city]
                if time.time() - cached_time < self.config['cache_ttl']:
                    return cached_data
            
            # 获取天气数据
            weather_data = await self.fetch_weather(city)
            
            if not weather_data:
                return f"无法获取 {city} 的天气信息"
            
            # 格式化响应
            response = self._format_weather(weather_data)
            
            # 缓存结果
            self.cache[city] = (time.time(), response)
            
            return response
        
        except asyncio.TimeoutError:
            return "天气查询超时，请稍后重试"
        except Exception as e:
            self.logger.error(f"天气查询失败: {e}")
            return "天气查询出错，请稍后重试"
    
    async def fetch_weather(self, city: str):
        """从 API 获取天气数据"""
        try:
            params = {
                'q': city,
                'lang': 'zh',
                'aqi': 'no'
            }
            
            async with self.session.get(
                self.config['api_url'],
                params=params,
                timeout=aiohttp.ClientTimeout(total=self.config['timeout'])
            ) as response:
                if response.status == 200:
                    return await response.json()
                else:
                    self.logger.warning(f"API 返回状态码: {response.status}")
                    return None
        
        except Exception as e:
            self.logger.error(f"获取天气数据失败: {e}")
            return None
    
    def _format_weather(self, data):
        """格式化天气数据"""
        try:
            current = data.get('current', {})
            location = data.get('location', {})
            
            city = location.get('name', '未知')
            temp = current.get('temp_c', 'N/A')
            condition = current.get('condition', {}).get('text', 'N/A')
            humidity = current.get('humidity', 'N/A')
            wind_speed = current.get('wind_kph', 'N/A')
            
            return (
                f"【{city}天气】\n"
                f"温度: {temp}°C\n"
                f"天气: {condition}\n"
                f"湿度: {humidity}%\n"
                f"风速: {wind_speed} km/h"
            )
        except Exception as e:
            self.logger.error(f"格式化天气数据失败: {e}")
            return "天气数据格式化失败"
    
    def get_plugin_help(self) -> str:
        """获取插件帮助"""
        return """
【天气查询】v1.0.0
作者: 插件开发者
说明: 实时查询任意城市的天气信息

命令列表:
• /天气 <城市> - 查询天气
• /w <城市> - 简写形式
• /weather <city> - 英文形式

用法示例:
  /天气 北京
  /w 上海
  /weather London

冷却时间: 5 秒
支持缓存: 3600 秒内相同城市的查询结果会被缓存
        """
```

---

## 常见问题

### Q: 如何在插件中访问 QQ 群消息？

**A:** 您不能直接访问 QQ 群消息，但可以通过事件系统接收通知。系统会自动触发相关事件。

### Q: 如何让插件之间共享数据？

**A:** 使用插件管理器或直接访问其他插件实例：

```python
# 方法1：通过插件管理器
data = plugin_manager.call_plugin_method("other_plugin", "get_data")

# 方法2：直接访问（需要知道模块名）
other_plugin = plugin_manager.get_plugin("other_plugin")
if other_plugin:
    data = other_plugin.shared_data
```

### Q: 如何处理长时间运行的操作？

**A:** 使用 asyncio 和适当的超时：

```python
async def handle_long_task(self, **kwargs) -> str:
    try:
        # 设置合理的超时时间
        result = await asyncio.wait_for(
            self._long_running_operation(),
            timeout=60.0  # 60秒超时
        )
        return f"完成: {result}"
    except asyncio.TimeoutError:
        return "操作超时，请稍后重试"
```

### Q: 如何安全地存储敏感信息（如密码）？

**A:** 不要在代码中硬编码密码，使用配置文件和环境变量：

```python
async def on_load(self, plugin_manager):
    config = plugin_manager.get_plugin_config("my_plugin")
    
    # 从环境变量读取敏感信息
    import os
    api_key = os.environ.get('API_KEY')
    
    if not api_key:
        self.logger.error("缺少必要的 API_KEY 环境变量")
        return False
    
    self.api_key = api_key
    return True
```

### Q: 如何调试插件？

**A:** 启用调试日志并使用日志记录：

```python
# 在 config.yml 中启用调试模式
debug: true

# 在插件中
if self.logger.isEnabledFor(logging.DEBUG):
    self.logger.debug(f"调试信息: {variable_value}")

# 或使用条件日志
self.logger.debug(f"处理用户输入: user_id={user_id}, input={command_text}")
```

### Q: 插件文件在哪里？

**A:** 插件文件放在 `plugins/` 目录下。可以是：
- `plugins/my_plugin.py` - 单文件插件
- `plugins/my_plugin/my_plugin.py` - 文件夹插件

### Q: 如何热重载插件？

**A:** 使用 `#reload_plugin <插件名>` 命令（管理员命令）：

```
#reload_plugin weather_plugin
```

### Q: 如何获取配置信息？

**A:** 在 `config.yml` 中添加插件配置，然后在插件中读取：

```yaml
# config.yml
plugins:
  my_plugin:
    setting1: value1
    setting2: value2
```

```python
async def on_load(self, plugin_manager):
    config = plugin_manager.get_plugin_config("my_plugin")
    self.setting1 = config.get('setting1', 'default')
```

### Q: 如何定时执行某个任务？

**A:** 使用 asyncio 创建后台任务：

```python
async def on_load(self, plugin_manager):
    self.running = True
    asyncio.create_task(self._background_task())
    return True

async def _background_task(self):
    while self.running:
        try:
            # 执行任务
            await self.do_work()
            # 等待一段时间
            await asyncio.sleep(60)
        except Exception as e:
            self.logger.error(f"后台任务异常: {e}")
```

---
```

