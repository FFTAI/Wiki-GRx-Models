简体中文 | [English](README.md)

# Wiki-GRx-Models

Fourier 人形机器人的 URDF、USD、外观贴图和碰撞几何。使用 MuJoCo 时，可直接打开 [Wiki-GRx-MJCF](https://github.com/FFTAI/Wiki-GRx-MJCF) 中的模型。

![五款人形机器人在 Isaac Sim 网格地面上合影，GR1 T2 和 GR3 挥手](pictures/supermodels-lineup-isaac.png)

Isaac Sim 渲染，从左到右依次为 [GR1 T2](GRX/GR1/gr1t2/)、[GR2 V3.8.7](GRX/GR2/gr2v3_8_7/)、[GR3 V2.2.4](GRX/GR3/gr3v2_2_4/)、[GR3 Mini V3.0.0](GRX/GR3MINI/gr3miniv3_0_0/)、[N1](N1/)。

## 快速开始

从仓库根目录运行以下命令。复制模型时保留整个版本目录，确保网格和贴图的相对路径有效。

**查看 USD**　用 Isaac Sim 打开下表中的 USD 文件，或在已安装 OpenUSD 工具的环境中运行以下命令。若只显示碰撞体，请在 usdview 中启用 **Render** 用途。

```bash
usdview GRX/GR3/gr3v2_2_4/usd/gr3v2_2_4.usd
```

**检查 URDF**　用 Pinocchio 加载 GR3 的 FDH6 版。脚本会读取外观和碰撞网格，无需图形界面。

```bash
python -m pip install pin
model_dir=GRX/GR3/gr3v2_2_4/hand_urdf
python scripts/urdf_loader.py "$model_dir/gr3v2_2_4.urdf" --no-visualize --package-dirs "$PWD/$model_dir"
```

## 贴图模型

表中数量取自 URDF。可动关节包含联动关节，固定关节和浮动基座不计入。碰撞体按 `<collision>` 元素计数。

### GR1 T2 和 GR2 V3.8.7

| 机型 | 配置 | 可动关节 | 碰撞体 | 文件 |
| --- | --- | ---: | ---: | --- |
| GR1 T2 | 无手 | 32 | 15 | [URDF](GRX/GR1/gr1t2/basic_urdf/gr1t2.urdf) · [USD](GRX/GR1/gr1t2/usd/gr1t2.usd) |
| GR1 T2 | 假手 | 32 | 17 | [URDF](GRX/GR1/gr1t2/basic_urdf/gr1t2_dummy_hand.urdf) · [USD](GRX/GR1/gr1t2/usd/gr1t2_dummy_hand.usd) |
| GR1 T2 | FDH6 灵巧手 | 54 | 39 | [URDF](GRX/GR1/gr1t2/urdf/gr1t2_fourier_hand_6dof.urdf) · [USD](GRX/GR1/gr1t2/usd/gr1t2_fourier_hand_6dof.usd) |
| GR2 V3.8.7 | 无手 | 29 | 19 | [URDF](GRX/GR2/gr2v3_8_7/basic_urdf/gr2v3_8_7.urdf) · [USD](GRX/GR2/gr2v3_8_7/usd/gr2v3_8_7.usd) · [MJCF](GRX/GR2/gr2v3_8_7/mjcf/gr2v3_8_7.xml) |
| GR2 V3.8.7 | 假手 | 29 | 21 | [URDF](GRX/GR2/gr2v3_8_7/basic_urdf/gr2v3_8_7_dummy_hand.urdf) · [USD](GRX/GR2/gr2v3_8_7/usd/gr2v3_8_7_dummy_hand.usd) · [MJCF](GRX/GR2/gr2v3_8_7/mjcf/gr2v3_8_7_dummy_hand.xml) |

- **GR1 T2** 的 FDH6 版在 USD 中用 PhysX 约束实现 10 个手指关节的联动。在 Isaac Sim 中，每只手只需控制 6 个主动关节。其他查看器可能忽略 PhysX 约束。
- **GR2 V3.8.7** 的两个 MJCF 都是固定基座、无执行器的模型。显示组 1 为外观，组 3 为碰撞体。需要浮动基座和力矩控制时，请查看 [Wiki-GRx-MJCF](https://github.com/FFTAI/Wiki-GRx-MJCF) 中的 GR2 V4.1.0。

### GR3 和 GR3 Mini

| 机型 | 配置 | 可动关节 | 碰撞体 | 文件 |
| --- | --- | ---: | ---: | --- |
| GR3 V2.2.4 | 无手 | 31 | 17 | [URDF](GRX/GR3/gr3v2_2_4/basic_urdf/gr3v2_2_4_no_hand.urdf) · [USD](GRX/GR3/gr3v2_2_4/usd/gr3v2_2_4_no_hand.usd) |
| GR3 V2.2.4 | 无手、无上肢碰撞 | 31 | 11 | [URDF](GRX/GR3/gr3v2_2_4/basic_urdf/gr3v2_2_4_no_arm_collision.urdf) · [USD](GRX/GR3/gr3v2_2_4/usd/gr3v2_2_4_no_arm_collision.usd) |
| GR3 V2.2.4 | FDH6 灵巧手 | 53 | 41 | [URDF](GRX/GR3/gr3v2_2_4/hand_urdf/gr3v2_2_4.urdf) · [USD](GRX/GR3/gr3v2_2_4/usd/gr3v2_2_4.usd) |
| GR3 Mini V3.0.0 | Mini 假手 | 25 | 34 | [URDF](GRX/GR3MINI/gr3miniv3_0_0/hand_urdf/gr3miniv3_0_0.urdf) · [USD](GRX/GR3MINI/gr3miniv3_0_0/usd/gr3miniv3_0_0.usd) |
| GR3 Mini V3.0.0 | Mini 假手、无上肢碰撞 | 25 | 22 | [URDF](GRX/GR3MINI/gr3miniv3_0_0/hand_urdf/gr3miniv3_0_0_no_arm_collision.urdf) · [USD](GRX/GR3MINI/gr3miniv3_0_0/usd/gr3miniv3_0_0_no_arm_collision.usd) |

- **GR3** 无手版保留腕关节和末端坐标系。FDH6 版在 URDF 中定义了 10 个手指联动关节，当前 USD 将它们作为独立关节。控制器需要自行实现联动。
- **无上肢碰撞版** 保留上肢关节、惯量和外观，移除从肩部到末端的碰撞体。Mini 两版都保留固定假手。

### N1

| 机型 | 配置 | 可动关节 | 碰撞体 | 文件 |
| --- | --- | ---: | ---: | --- |
| N1 | 原始惯量 | 23 | 20 | [URDF](N1/urdf/N1_raw.urdf) · [USD](N1/usd/N1_raw.usd) |
| N1 | 计入转子惯量 | 23 | 20 | [URDF](N1/urdf/N1_rotor.urdf) · [USD](N1/usd/N1_rotor.usd) |

两版共用 29 个外观网格，质量与关节限位相同。Rotor 版调整了 23 个连杆的惯量。胸侧和骨盆内的电路板只用于显示，双脚碰撞仍使用原始 STL。

## 贴图与预览

如果模型显示为单色，请确认查看器支持 URDF 的 `<texture>`，并能从模型文件所在目录解析 `../textures/base_color.png`。URDF 外观使用带 UV 的 OBJ。USD 内嵌网格，另行读取 `textures/` 下的颜色、粗糙度和金属度贴图。GR2、GR3 和 Mini 还使用自发光贴图。

| GR1 T2 | GR2 V3.8.7 | GR3 V2.2.4 | GR3 Mini V3.0.0 | N1 |
| :---: | :---: | :---: | :---: | :---: |
| [![GR1 T2](pictures/gr1t2_three_quarter.png)](pictures/gr1t2_three_quarter.png) | [![GR2](pictures/gr2v3_8_7_three_quarter.png)](pictures/gr2v3_8_7_three_quarter.png) | [![GR3](pictures/gr3v2_2_4_three_quarter.png)](pictures/gr3v2_2_4_three_quarter.png) | [![GR3 Mini](pictures/gr3miniv3_0_0_three_quarter.png)](pictures/gr3miniv3_0_0_three_quarter.png) | [![N1](pictures/n1_three_quarter.png)](pictures/n1_three_quarter.png) |

[GR3 正面](pictures/gr3v2_2_4_front.png) · [GR3 细节](pictures/gr3v2_2_4_detail.png) · [GR3 Mini 正面](pictures/gr3miniv3_0_0_front.png) · [GR3 Mini 细节](pictures/gr3miniv3_0_0_detail.png)

## 其他版本与独立手模型

- **GR1 T1** · [无手](GRX/GR1/gr1t1/basic_urdf/gr1t1.urdf) · [假手](GRX/GR1/gr1t1/basic_urdf/gr1t1_dummy_hand.urdf) · [FDH6](GRX/GR1/gr1t1/urdf/gr1t1_fourier_hand_6dof.urdf)
- **GR2 V3.0.1** · [URDF](GRX/GR2/GR2v3.0.1/urdf/GR2v3.0.1.urdf)
- **GR3 V2.1.1** · [无手](GRX/GR3/gr3v2_1_1/basic_urdf/gr3v2_1_1.urdf) · [假手](GRX/GR3/gr3v2_1_1/basic_urdf/gr3v2_1_1_dummy_hand.urdf) · [无手 MJCF](GRX/GR3/gr3v2_1_1/mjcf/gr3v2_1_1.xml) · [假手 MJCF](GRX/GR3/gr3v2_1_1/mjcf/gr3v2_1_1_dummy_hand.xml)
- **FDH6** · [左手](Dexterous_hand/fourier_hand_6dof/urdf/fourier_left_hand_6dof.urdf) · [右手](Dexterous_hand/fourier_hand_6dof/urdf/fourier_right_hand_6dof.urdf)

### GR1 产品名称

| 模型 | 配灵巧手 | 配 Fourier 夹爪 |
| --- | --- | --- |
| GR1 T1 | GR-1 | GR-1L |
| GR1 T2 | GR-1 Pro | GR-1L Pro |

使用 FDH6 模型前，请确认实机配备的是 Fourier 灵巧手。部分 GR1 机型配备 Inspire 灵巧手。

## 工具与参考

也可用 [urdf-viz](https://github.com/openrr/urdf-viz) 查看关节和外形。在 Ubuntu 上可通过 Cargo 安装。

```bash
sudo apt-get install cmake xorg-dev libglu1-mesa-dev cargo
cargo install urdf-viz
urdf-viz GRX/GR3/gr3v2_2_4/hand_urdf/gr3v2_2_4.urdf
```

[脚本说明](scripts/scripts_usage.md) · [更新记录](CHANGELOG.md) · [许可证](LICENSE)
