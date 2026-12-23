# 海边小游戏 / Beach Games

两个可以在浏览器里直接玩的 3D 小游戏。纯 JavaScript 加自写的 WebGL2 着色器，没有游戏引擎、3D 库或外部模型。

Two 3D browser games in plain JavaScript with custom WebGL2 shaders. No engine, 3D library or external models.

## 潮汐沙堡 / Sandcastle (`sandcastle/`)

一片背靠丛林的热带海滩。挖沙、堆沙、放塔、砌城墙、种棕榈。沙子会塌，海水会流进护城河，海浪会冲垮城墙。

A tropical beach backed by jungle. Dig, pile, stamp towers and walls, plant palms, then watch the tide wear it all down.

**守旗子 / Keep the flag standing:** 三次涨潮，一次比一次高。挖沟引水，用挖出来的沙砌墙，别让旗子倒下。想慢慢玩，在菜单里选“自由堆沙”。

Three tides, each higher than the last. Dig to steer the water, build walls with the sand you dug, and keep the flag up. Pick free play from the menu to build at your own pace. Free play also has a rake for drawing lines in the sand; waves wash them away.

- 左键：使用工具 / Left drag: use the tool
- 右键拖动、滚轮：转视角、缩放 / Right drag, wheel: turn, zoom
- WASD：移动，Q / E：旋转 / Move, rotate
- 1–9、0：切换工具 / Switch tools
- H：隐藏界面 / Hide the interface
- Ctrl+Z：撤销 / Undo

## 追浪 / Surf (`surf/`)

沿着浪壁前进，别让身后的浪花追上你。

- ← 或 ↑：上浪 / Climb the wave
- → 或 ↓：下浪，加速 / Drop and speed up
- 空格：下蹲减速，钻浪管 / Space: crouch and slow down for the tube
- 冲出浪顶可以腾空，空中按左右转体 / Launch off the lip, then spin with left and right

## 运行 / Run

下载后双击 `index.html`。需要支持 WebGL2 的浏览器，比如新版 Chrome、Edge 或 Safari。

Download and open `index.html` in a browser with WebGL2.

Made with Claude.
