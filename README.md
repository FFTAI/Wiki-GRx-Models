# Wiki-GRx-Models

URDF descriptions, visual meshes and collision geometry for Fourier GRx and N1 humanoid robots.

| GR3 V2.2.4 with FDH6 hands | GR3 Mini V3.0.0 with Mini dummy hands |
| :---: | :---: |
| <img src="./pictures/gr3v2_2_4.png" width="300" alt="Three-quarter view of GR3 V2.2.4 with articulated fingers" /> | <img src="./pictures/gr3miniv3_0_0.png" width="300" alt="Three-quarter view of GR3 Mini V3.0.0 with Mini dummy hands" /> |

## Robot models

Select a version below for its URDFs and meshes. Keep these directories together so relative mesh paths resolve.

| Family | Version | Included configurations |
| --- | --- | --- |
| GR1 | [GR1 T1](GRX/GR1/gr1t1/), [GR1 T2](GRX/GR1/gr1t2/) | Base, dummy hands, FDH6 hands |
| GR2 | [V3.0.1](GRX/GR2/GR2v3.0.1/), [V3.8.7](GRX/GR2/gr2v3_8_7/) | Base for both versions, dummy hands for V3.8.7 |
| GR3 | [V2.1.1](GRX/GR3/gr3v2_1_1/), [V2.2.4](GRX/GR3/gr3v2_2_4/) | Base and dummy hands for both versions. V2.2.4 also includes FDH6 hands and a variant with arm collisions removed |
| GR3 Mini | [V3.0.0](GRX/GR3MINI/gr3miniv3_0_0/) | Base, Mini dummy hands, and a variant with arm collisions removed |
| N1 | [N1](N1/urdf/) | Raw and rotor URDFs |

Standalone left and right FDH6 hand descriptions are available under [Dexterous_hand](Dexterous_hand/fourier_hand_6dof/).

## GR1 product names

Match the URDF to the hand or jaw fitted to your robot. GR1 hardware may use Fourier or Inspire dexterous hands.

| Product Name |  Code Name |
| :----------: | :--------: |
|   GR-1       |  GR1T1 with dexterous hand |
|   GR-1L      |  GR1T1 with fourier jaw |
|   GR-1 Pro   |  GR1T2 with dexterous hand |
|   GR-1L Pro  |  GR1T2 with fourier jaw |

## Model Verification

To verify the model, you can use the `urdf-viz` tool to visualize the robot in 3D.

- https://github.com/openrr/urdf-viz

### Install with Cargo

```bash
sudo apt-get install cmake xorg-dev libglu1-mesa-dev
sudo apt install cargo
cargo install urdf-viz
```

### Display the Model

```bash
# From the repository root
urdf-viz GRX/GR3/gr3v2_2_4/hand_urdf/gr3v2_2_4_fourier_hand_6dof.urdf
```

## MuJoCo models

For ready-to-load MJCF files, open the model index in [Wiki-GRx-MJCF](https://github.com/FFTAI/Wiki-GRx-MJCF). It lists the available robot versions and hand configurations and includes instructions for converting other URDFs.
