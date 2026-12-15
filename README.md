[简体中文](README.zh-CN.md) | English

# Wiki-GRx-Models

URDF and USD models for Fourier humanoids, including visual meshes, textures and collision geometry. For ready-to-run MuJoCo models, see [Wiki-GRx-MJCF](https://github.com/FFTAI/Wiki-GRx-MJCF).

![Five humanoids on the Isaac Sim grid floor, with GR1 T2 and GR3 waving](pictures/supermodels-lineup-isaac.png)

Rendered in Isaac Sim. From left to right, [GR1 T2](GRX/GR1/gr1t2/), [GR2 V3.8.7](GRX/GR2/gr2v3_8_7/), [GR3 V2.2.4](GRX/GR3/gr3v2_2_4/), [GR3 Mini V3.0.0](GRX/GR3MINI/gr3miniv3_0_0/), [N1](N1/).

## Quick start

Run the commands from the repository root. Copy the entire version directory when moving a model so its relative asset paths still resolve.

**View a USD model.** Open any USD file below in Isaac Sim, or use the following command in an environment with the OpenUSD tools installed. If you only see collision shapes, enable the **Render** purpose in usdview.

```bash
usdview GRX/GR3/gr3v2_2_4/usd/gr3v2_2_4.usd
```

**Check a URDF.** Load the GR3 FDH6 model with Pinocchio. This check reads both visual and collision meshes without opening a window.

```bash
python -m pip install pin
model_dir=GRX/GR3/gr3v2_2_4/hand_urdf
python scripts/urdf_loader.py "$model_dir/gr3v2_2_4.urdf" --no-visualize --package-dirs "$PWD/$model_dir"
```

## Textured models

Counts come from the URDF. Movable joints include mimic followers and exclude fixed joints and the floating base. Each `<collision>` element counts as one shape.

### GR1 T2 and GR2 V3.8.7

| Model | Configuration | Movable joints | Collisions | Files |
| --- | --- | ---: | ---: | --- |
| GR1 T2 | No hands | 32 | 15 | [URDF](GRX/GR1/gr1t2/basic_urdf/gr1t2.urdf) · [USD](GRX/GR1/gr1t2/usd/gr1t2.usd) |
| GR1 T2 | Dummy hands | 32 | 17 | [URDF](GRX/GR1/gr1t2/basic_urdf/gr1t2_dummy_hand.urdf) · [USD](GRX/GR1/gr1t2/usd/gr1t2_dummy_hand.usd) |
| GR1 T2 | FDH6 hands | 54 | 39 | [URDF](GRX/GR1/gr1t2/urdf/gr1t2_fourier_hand_6dof.urdf) · [USD](GRX/GR1/gr1t2/usd/gr1t2_fourier_hand_6dof.usd) |
| GR2 V3.8.7 | No hands | 29 | 19 | [URDF](GRX/GR2/gr2v3_8_7/basic_urdf/gr2v3_8_7.urdf) · [USD](GRX/GR2/gr2v3_8_7/usd/gr2v3_8_7.usd) · [MJCF](GRX/GR2/gr2v3_8_7/mjcf/gr2v3_8_7.xml) |
| GR2 V3.8.7 | Dummy hands | 29 | 21 | [URDF](GRX/GR2/gr2v3_8_7/basic_urdf/gr2v3_8_7_dummy_hand.urdf) · [USD](GRX/GR2/gr2v3_8_7/usd/gr2v3_8_7_dummy_hand.usd) · [MJCF](GRX/GR2/gr2v3_8_7/mjcf/gr2v3_8_7_dummy_hand.xml) |

- **GR1 T2** uses PhysX constraints for all ten FDH6 finger followers in USD. In Isaac Sim, drive six joints per hand. Other viewers may ignore PhysX constraints.
- **GR2 V3.8.7** includes two fixed-base MJCF models with no actuators. Geom group 1 contains visuals and group 3 contains collisions. For a floating base and torque control, see GR2 V4.1.0 in [Wiki-GRx-MJCF](https://github.com/FFTAI/Wiki-GRx-MJCF).

### GR3 and GR3 Mini

| Model | Configuration | Movable joints | Collisions | Files |
| --- | --- | ---: | ---: | --- |
| GR3 V2.2.4 | No hands | 31 | 17 | [URDF](GRX/GR3/gr3v2_2_4/basic_urdf/gr3v2_2_4_no_hand.urdf) · [USD](GRX/GR3/gr3v2_2_4/usd/gr3v2_2_4_no_hand.usd) |
| GR3 V2.2.4 | No hands or arm collisions | 31 | 11 | [URDF](GRX/GR3/gr3v2_2_4/basic_urdf/gr3v2_2_4_no_arm_collision.urdf) · [USD](GRX/GR3/gr3v2_2_4/usd/gr3v2_2_4_no_arm_collision.usd) |
| GR3 V2.2.4 | FDH6 hands | 53 | 41 | [URDF](GRX/GR3/gr3v2_2_4/hand_urdf/gr3v2_2_4.urdf) · [USD](GRX/GR3/gr3v2_2_4/usd/gr3v2_2_4.usd) |
| GR3 Mini V3.0.0 | Mini dummy hands | 25 | 34 | [URDF](GRX/GR3MINI/gr3miniv3_0_0/hand_urdf/gr3miniv3_0_0.urdf) · [USD](GRX/GR3MINI/gr3miniv3_0_0/usd/gr3miniv3_0_0.usd) |
| GR3 Mini V3.0.0 | Mini dummy hands, no arm collisions | 25 | 22 | [URDF](GRX/GR3MINI/gr3miniv3_0_0/hand_urdf/gr3miniv3_0_0_no_arm_collision.urdf) · [USD](GRX/GR3MINI/gr3miniv3_0_0/usd/gr3miniv3_0_0_no_arm_collision.usd) |

- **GR3** retains the wrist joints and end-effector frames in both handless URDFs. The FDH6 URDF defines ten finger mimic joints. The current GR3 USD exposes these as independent joints, so controllers must implement the coupling if needed.
- **Variants without arm collisions** keep the arm joints, inertias and visuals while removing collision shapes from the shoulders through the end effectors. Both Mini variants keep the fixed dummy hands.

### N1

| Model | Configuration | Movable joints | Collisions | Files |
| --- | --- | ---: | ---: | --- |
| N1 | Raw | 23 | 20 | [URDF](N1/urdf/N1_raw.urdf) · [USD](N1/usd/N1_raw.usd) |
| N1 | Rotor | 23 | 20 | [URDF](N1/urdf/N1_rotor.urdf) · [USD](N1/usd/N1_rotor.usd) |

Both variants share 29 visual meshes, link masses and joint limits. Rotor adjusts the inertia tensors of 23 links. The recessed circuit boards are visual details only. Both URDFs use the original foot STLs for collisions.

## Textures and previews

If a model appears in a single color, check that the viewer supports URDF `<texture>` elements and resolves `../textures/base_color.png` relative to the URDF file. URDF visuals use UV-mapped OBJs. USD embeds the meshes and reads base color, roughness and metallic data from `textures/`. GR2, GR3 and Mini also use emission maps.

| GR1 T2 | GR2 V3.8.7 | GR3 V2.2.4 | GR3 Mini V3.0.0 | N1 |
| :---: | :---: | :---: | :---: | :---: |
| [![GR1 T2](pictures/gr1t2_three_quarter.png)](pictures/gr1t2_three_quarter.png) | [![GR2](pictures/gr2v3_8_7_three_quarter.png)](pictures/gr2v3_8_7_three_quarter.png) | [![GR3](pictures/gr3v2_2_4_three_quarter.png)](pictures/gr3v2_2_4_three_quarter.png) | [![GR3 Mini](pictures/gr3miniv3_0_0_three_quarter.png)](pictures/gr3miniv3_0_0_three_quarter.png) | [![N1](pictures/n1_three_quarter.png)](pictures/n1_three_quarter.png) |

[GR3 front](pictures/gr3v2_2_4_front.png) · [GR3 detail](pictures/gr3v2_2_4_detail.png) · [GR3 Mini front](pictures/gr3miniv3_0_0_front.png) · [GR3 Mini detail](pictures/gr3miniv3_0_0_detail.png)

## Other versions and standalone hands

- **GR1 T1** · [No hands](GRX/GR1/gr1t1/basic_urdf/gr1t1.urdf) · [Dummy hands](GRX/GR1/gr1t1/basic_urdf/gr1t1_dummy_hand.urdf) · [FDH6](GRX/GR1/gr1t1/urdf/gr1t1_fourier_hand_6dof.urdf)
- **GR2 V3.0.1** · [URDF](GRX/GR2/GR2v3.0.1/urdf/GR2v3.0.1.urdf)
- **GR3 V2.1.1** · [No hands](GRX/GR3/gr3v2_1_1/basic_urdf/gr3v2_1_1.urdf) · [Dummy hands](GRX/GR3/gr3v2_1_1/basic_urdf/gr3v2_1_1_dummy_hand.urdf) · [Handless MJCF](GRX/GR3/gr3v2_1_1/mjcf/gr3v2_1_1.xml) · [Dummy-hand MJCF](GRX/GR3/gr3v2_1_1/mjcf/gr3v2_1_1_dummy_hand.xml)
- **FDH6** · [Left hand](Dexterous_hand/fourier_hand_6dof/urdf/fourier_left_hand_6dof.urdf) · [Right hand](Dexterous_hand/fourier_hand_6dof/urdf/fourier_right_hand_6dof.urdf)

### GR1 product names

| Model | Dexterous hands | Fourier grippers |
| --- | --- | --- |
| GR1 T1 | GR-1 | GR-1L |
| GR1 T2 | GR-1 Pro | GR-1L Pro |

Check that the robot has Fourier hands before using the FDH6 files. Some GR1 robots use Inspire hands.

## Tools and references

For an interactive preview of the joints and geometry, install [urdf-viz](https://github.com/openrr/urdf-viz) with Cargo on Ubuntu.

```bash
sudo apt-get install cmake xorg-dev libglu1-mesa-dev cargo
cargo install urdf-viz
urdf-viz GRX/GR3/gr3v2_2_4/hand_urdf/gr3v2_2_4.urdf
```

[Script guide](scripts/scripts_usage.md) · [Changelog](CHANGELOG.md) · [License](LICENSE)
