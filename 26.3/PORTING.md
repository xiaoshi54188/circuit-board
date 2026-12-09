# 26.2 → 26.3 移植记录

26.3 是**独立工程**：源码从 `../26.2` 整体复制过来，再按 Minecraft 26.3 / NeoForge 26.3.0.119 的真实 API 修改。JDK 仍是 25，Gradle Wrapper 沿用 9.5.1。

MDK 来源：官方 Mod Generator 模板 [`NeoForgeMDKs/MDK-26.3-ModDevGradle`](https://github.com/NeoForgeMDKs/MDK-26.3-ModDevGradle)，下载包 `D:\MDK-26.3-ModDevGradle.zip`，解压于 `D:\MDK-26.3-ModDevGradle-src\`。模板给出的关键版本是 ModDev 2.0.149 / NeoForge 26.3.0.119 / Java 25，本工程按此对齐。

## 改动清单（共 8 个文件，其它源码逐字未动）

| 位置 | 26.2 | 26.3 | 依据 |
| --- | --- | --- | --- |
| `build.gradle` | `net.neoforged.moddev` 2.0.146 | 2.0.149 | 官方 26.3 MDK |
| `gradle.properties` | `minecraft_version=26.2`、`minecraft_version_range=[26.2]`、`neo_version=26.2.0.76` | `26.3`、`[26.3]`、`26.3.0.119` | 官方 26.3 MDK |
| `META-INF/neoforge.mods.toml` | NeoForge 依赖 `[26.2,)` | `[26.3,)` | 模组不得装在 26.2 上 |
| `pack.mcmeta` | 资源格式 88 | `pack_format: 97`，`min_format: [97,0]`，`max_format: [97,1]` | 26.3 资源包格式为 97.1；数据包格式为 121.0 |
| `CopyBoardItem.java:79` | `player.drop(copyStack, false)` | `player.drop(copyStack, false, Prediction.SERVER_ONLY)`，并 `import net.minecraft.util.Prediction` | 26.3 中 `ServerPlayer.drop` 增加第三参 `Prediction` |
| `ModRegistry.java:33,130` | `PushReaction.DESTROY` | `PushReaction.POPPED` | 26.3 枚举改名，枚举值语义仍是「活塞推时破坏」 |
| `client/BoardScreen.java` | 直接按 GLFW 习惯判断 `event.button()`（左 0 / 右 1） | 新增 `legacyButton()` 把 SDL 1/3 换成 0/1 | 26.3 输入后端改为 SDL3，`MouseButtonInfo.button()` 直接取 `SDL_MouseButtonEvent.button()` |
| `client/TerminalScreen.java` | 同上 | 同上 | 同上 |

## 编译证据

第一次 `compileJava` 的真实报错只有 3 处（上面两个 Java 改动点）：

```
CopyBoardItem.java:79: 错误: 对于drop(ItemStack,boolean), 找不到合适的方法
    方法 ServerPlayer.drop(ItemStack,boolean,Prediction)不适用
ModRegistry.java:33: 错误: 找不到符号  符号: 变量 DESTROY 位置: 类 PushReaction
ModRegistry.java:130: 同上
```

用 `javap` 对 26.3 已映射的 `minecraft_26.3_client.jar` 核对（observed）：

```
public net.minecraft.world.entity.item.ItemEntity drop(net.minecraft.world.item.ItemStack, boolean, net.minecraft.util.Prediction);
net.minecraft.util.Prediction: PREDICTED, SERVER_ONLY
net.minecraft.world.level.material.PushReaction: PUSH_PULL, PUSH, POPPED, IMMOVEABLE, IGNORE_ENTITY
```

`PistonStructureResolver` 字节码中 `PushReaction.POPPED` 分支会向 `toDestroy` 列表加入方块，确认 `POPPED` 就是旧 `DESTROY`。`AdvancementRewards` 在服务端发奖励物品时用 `Prediction.SERVER_ONLY`，与本模组「服务器把复制品掉在地上」的语义一致，故取 `SERVER_ONLY`。

修复后：

```
> Task :build
BUILD SUCCESSFUL in 7s
```

产物：`build/libs/circuit_board-1.0.0-r31.jar`。已解包校验 `neoforge.mods.toml` 中依赖范围为 `[26.3,)` / `[26.3]`，`pack.mcmeta` 为 97.1。

## 本机构建备注

当前环境的代理无法访问 `maven.neoforged.net`，且 Java 默认不信任代理证书。本机验证时使用本地镜像重写脚本 `D:\neoforge-mirror.init.gradle`，把官方 Maven 域名改写到 `neoforged.forgecdn.net`，并用 Windows 根证书链：

```bash
cd /d/circuit-board/26.3
JAVA_TOOL_OPTIONS='-Djavax.net.ssl.trustStoreType=WINDOWS-ROOT' \
  ./gradlew -I D:/neoforge-mirror.init.gradle build --no-daemon
```

脚本不进仓库；换到网络正常的机器上直接 `./gradlew build` 即可。

启动客户端时 `downloadAssets` 任务还要求 JDK 21 工具链（游戏本体仍是 JDK 25）。本机已把 Temurin 21 解压到 `D:\jdk21\jdk-21.0.13.1+2`，启动命令：

```bash
cd /d/circuit-board/26.3
JAVA_TOOL_OPTIONS='-Djavax.net.ssl.trustStoreType=WINDOWS-ROOT' \
  ./gradlew -I D:/neoforge-mirror.init.gradle \
  -Porg.gradle.java.installations.paths=D:/jdk21/jdk-21.0.13.1+2 \
  runClient --no-daemon
```

## 运行时验证

- `runClient` 已启动到标题画面。日志中 Mod List 含 `红石电路板 1.0.0-r31 (circuit_board)`，资源管理器含 `mod/circuit_board`，无 ERROR / Exception / 崩溃。
- 图形后端：OpenGL 3.3.0，Intel Arc B580；声音引擎、纹理图集均正常加载。
- 首次进世界实测发现 GUI 按钮全部点不动、板面左键画不出线。根因不是渲染，而是输入：26.3 用 SDL3 后端，`MouseButtonInfo.button()` 直接取 `SDL_MouseButtonEvent.button()`；左键 = 1、右键 = 3，而面板逻辑沿用 26.2 的 GLFW 习惯（左 0、右 1）。结果是左键被当成右键擦除 / 消费，右键落到 `super.mouseClicked` 被忽略。
- 已在 `BoardScreen` / `TerminalScreen` 加 `legacyButton()` 归一化按钮码后重建，`build` 成功，客户端重启无异常。请重新进世界实测左键画线、工具按钮、右键关闭面板。
- 26.3 的 NeoForge 更新日志中 `网络包方向/长度限制`、`BlockItemTagId` 等改动未触及本模组使用的 API（编译期无报错），但连线 / 拆线等交互仍需实测。
