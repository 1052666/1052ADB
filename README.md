# ADB Android 自动化模块 (1052)

这是一个独立的 Python 模块，封装了 ADB (Android Debug Bridge) 的常用功能，用于实现 Android 设备的自动化控制。该模块整合了连接管理、设备操作、文本输入和屏幕截图等功能。

## 目录结构

*   `connection.py`: 管理 ADB 连接（USB、WiFi、Remote），设备列表获取。
*   `device.py`: 提供设备控制核心方法（点击、滑动、长按、Home 键、Back 键、启动应用等）。
*   `input.py`: 处理文本输入（支持中文，需配合 ADB Keyboard）和键盘切换。
*   `screenshot.py`: 获取设备屏幕截图并转换为 Base64 编码。
*   `timing.py`: 定义操作的延迟配置（如点击后等待时间）。
*   `apps.py`: 应用名称到包名的映射配置。
*   `__init__.py`: 导出主要接口，方便统一调用。
*   `pipeline.py`: 视觉优先编排（先视觉识别元素与坐标，再交给语言模型生成动作计划）。

## 前置要求

1.  **系统环境**: 确保电脑已安装 `adb` 工具，并已将其添加到系统的 PATH 环境变量中。
    *   验证方法：在终端运行 `adb version`，应输出版本信息。
2.  **Python 环境**: 需要安装 `Pillow` 库用于处理截图。
    ```bash
    pip install Pillow
    ```
3.  **设备准备**:
    *   手机开启“开发者选项”和“USB 调试”。
    *   若要使用 `type_text` 输入中文，建议在手机上安装 [ADB Keyboard](https://github.com/nicnocquee/AdbKeyboard)。

## 快速开始

### 1. 导入模块

确保 `1052` 文件夹在你的 Python 路径中，或者直接在父目录下运行。

```python
# 假设你在 1052 的父目录
import sys
import os
sys.path.append("1052")  # 如果需要的话

from 1052 import ADBConnection, tap, swipe, type_text, get_screenshot, launch_app
```

*注意：如果直接在 `1052` 文件夹内写脚本，可以直接 `import device` 等。*

### 2. 连接设备

```python
from connection import ADBConnection

# 初始化连接管理器
conn = ADBConnection()

# 获取已连接设备列表
devices = conn.list_devices()
print(f"当前设备: {devices}")

# 如果是远程调试 (WiFi)
# conn.connect("192.168.1.100:5555")
```

### 3. 基本操作示例

```python
from device import tap, swipe, home, back, launch_app
from input import type_text
import time

# 1. 启动应用 (需要先在 apps.py 中配置应用名和包名)
# 默认支持：微信, 淘宝, 抖音, 设置, Chrome 等
launch_app("Chrome")

# 2. 点击屏幕 (x, y)
tap(500, 1000)

# 3. 滑动屏幕 (start_x, start_y, end_x, end_y)
# 例如：向上滑动浏览
swipe(500, 1500, 500, 500)

# 4. 输入文本
# 注意：需要设备安装 ADB Keyboard 才能支持更好的输入体验
type_text("Hello World")

# 5. 导航键
back()  # 返回
time.sleep(1)
home()  # 回到桌面
```

### 4. 获取截图

```python
from screenshot import get_screenshot
import base64

# 获取截图对象
shot = get_screenshot()

# shot.base64_data 包含图片的 base64 字符串
print(f"截图大小: {shot.width}x{shot.height}")

# 如果需要保存为文件
with open("capture.png", "wb") as f:
    f.write(base64.b64decode(shot.base64_data))
```

## 配置说明

### 修改应用映射 (`apps.py`)
如果你需要支持新的 APP，可以在 `apps.py` 的 `APP_PACKAGES` 字典中添加：

```python
APP_PACKAGES = {
    # ... 原有内容 ...
    "我的应用": "com.example.myapp",
}
```

### 修改操作延迟 (`timing.py`)
如果觉得操作太快导致不稳定，或者太慢影响效率，可以在 `timing.py` 中调整默认延迟，或者通过环境变量覆盖。

```python
@dataclass
class DeviceTimingConfig:
    default_tap_delay: float = 1.0  # 点击后等待 1 秒
    # ...
```

## 常见问题

1.  **输入中文乱码或无效**：
    *   请确保手机安装了 ADB Keyboard，并且 `input.py` 中的 `detect_and_set_adb_keyboard()` 会尝试自动切换输入法。
2.  **找不到设备**：
    *   检查 USB 连接，运行 `adb devices` 查看系统是否识别。
    *   如果是 WiFi 连接，确保手机和电脑在同一局域网。


## 视觉优先流程（先视觉，后语言）

如果你希望“先让视觉模型识别页面元素和坐标，再把结构化结果发给语言模型处理”，可以使用 `pipeline.py`：

```python
from pipeline import (
    UIElement,
    VisionAnalysis,
    LLMActionPlan,
    VisionFirstAutomationPipeline,
)


def my_vision_model(screenshot):
    # 这里接入你的视觉模型，输出元素+坐标
    elements = [
        UIElement(element_id="btn_checkout", label="去结算", bbox=(820, 2080, 1030, 2160), confidence=0.98),
        UIElement(element_id="input_search", label="搜索框", bbox=(80, 160, 1000, 250), confidence=0.95),
    ]
    return VisionAnalysis(
        screen_width=screenshot.width,
        screen_height=screenshot.height,
        elements=elements,
    )


def my_language_model(vision, task):
    # 这里接入你的语言模型，根据视觉结果决定动作
    actions = [
        {"action": "tap", "target_element_id": "btn_checkout", "x": 925, "y": 2120},
    ]
    return LLMActionPlan(goal=task, actions=actions, reasoning="识别到去结算按钮后点击")


pipeline = VisionFirstAutomationPipeline(
    vision_model=my_vision_model,
    language_model=my_language_model,
)

result = pipeline.run(task="点击去结算")
print(result.vision.elements)
print(result.plan.actions)
```

这样你的自动化链路会稳定保持为：`截图 -> 视觉识别 -> LLM决策`。
