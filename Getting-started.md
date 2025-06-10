## Installation
This section describes the setup and installation for the code of the group project. See the description of DART ([Getting Started](https://github.com/zkf1997/DART/tree/main?tab=readme-ov-file#getting-started)) for the complete setup. This section is structured into three subsections: Requirements and Environment, Download Project Repository, and Download Data and Model Checkpoints.

### Requirements and Environment

The experimental setup operated on a *conda* (v.25.1.1) environment with *Python* (v.3.12.9) on *Ubuntu* (v.22.04.5). We recommend to use *miniconda* ([Miniconda - ANACONDA](https://www.anaconda.com/docs/getting-started/miniconda/main)). The local device used 2 Intel Xeon CPUs and 1 NVIDIA GTX 1080 Ti from the student cluster. 

```
conda env create -f environment.yml
conda activate iDART
```

### Download Project Repository

Run the following commands in your console. The command will download the project code and activate the external dependencies. 

```
git clone git@github.com:seba-heck/iDART.git
cd iDART
```

#### ⚠️ IMPORTANT
The user need to connect with GitHub SSH (Secure Shell Protocol). For the guideline, see [Generating a new SSH key and adding it to the ssh-agent](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent).

### Download Data and Model Checkpoints

The project depends on model checkpoints and data sets from DART and data for the body models. Please follow the links, download the material, unpack and merge it with this repository. 
- [DART data - Google Drive](https://drive.google.com/drive/folders/1vJg3GFVPT6kr6cA0HrQGmiAEBE2dkaps?usp=drive_link): folders can be copied into the root directory.
- [SMPL-X body model](https://download.is.tue.mpg.de/download.php?domain=smplx&sfile=smplx_lockedhead_20230207.zip): insert into data folder (exact structure below)
- [SMPL-H body model](https://download.is.tue.mpg.de/download.php?domain=mano&resume=1&sfile=smplh.tar.xz): insert into smplx folder (exact structure below)
- [EgoBody Dataset](https://egobody.ethz.ch/): download scene dataset here (not necessary, point clouds available in `data/scene/`)

<details>
  <summary> Root folder structure </summary>

  ```
  .
  ├── config_files
  ├── control
  ├── data             *new
  ├── data_loaders
  ├── data_scripts
  ├── demos
  ├── diffusion
  ├── environment.yml
  ├── evaluation
  ├── misc
  ├── mld
  ├── mld_denoiser    *new
  ├── model
  ├── mvae            *new
  ├── policy_train    *new
  ├── README.md
  ├── scenes
  ├── utils
  └── visualize
  ...
  ``` 
</details>

<details>
  <summary> Data folder structure </summary>

  ```
  data
  ├── action_statistics.json
  ├── fps_dict_all.json
  ├── fps_dict.json
  ├── hml3d_smplh
  │   └── seq_data_zero_male
  ├── inbetween
  │   └── pace_in_circles
  ├── joint_skin_dist.json
  ├── optim_interaction
  │   ├── climb_down.json
  │   └── sit.json
  ├── scenes
  │   └── demo
  ├── seq_data_zero_male
  │   ├── mean_std_h1_f1.pkl
  │   ├── mean_std_h2_f16.pkl
  │   ├── mean_std_h2_f8.pkl
  │   ├── train_text_embedding_dict.pkl
  │   └── val_text_embedding_dict.pkl
  ├── smplx_lockedhead_20230207                        *from other source
  │   └── models_lockedhead                            *unpack and move models here
  ├── stand_20fps.pkl
  ├── stand.pkl
  ├── test_locomotion
  │   ├── demo_walk.json
  │   ├── random.json
  │   ├── test_hop_long.json
  │   ├── test_run_long.json
  │   └── test_walk_long.json
  └── traj_test
      ├── dense_frame180_walk_circle
      ├── dense_frame180_wave_right_hand_circle
      ├── sparse_frame180_walk_square
      └── sparse_punch
  ```
</details>
  
<details>
  <summary> SMPL-X folder structure </summary>

  ```
  data/smplx_lockedhead_20230207/
  └── models_lockedhead
      ├── smplh                     *from MANO/SMPL-H
      │   ├── female
      │   ├── info.txt
      │   ├── LICENSE.txt
      │   ├── male
      │   └── neutral
      └── smplx                     *from SMPL-X
          ├── md5sums.txt
          ├── SMPLX_FEMALE.npz
          ├── SMPLX_MALE.npz
          └── SMPLX_NEUTRAL.npz
  ```
</details>

#### ⚠️ IMPORTANT
Use the correct names for the folders, especially for the SMPl-X folder, and be careful with data folder, it already contains some necessary files.

## Demos
The folder `demos/` contains several scripts which run some examples and experiments. The output motions are saved in `mld_denoiser/mld_fps_clip_repeat_euler/checkpoint_300000/optim/`. These can be visualised with Blender, see [Visualisation - DART](https://github.com/zkf1997/DART/tree/main?tab=readme-ov-file#visualization). Some examples create a video of the SDF in `bin/results/`. Following are some instructions for the demos.

Examples of different motions and scenes.
```
source demos/examples.sh
```

Experiments with Mesh2SDF and VolSMPL.
```
source demos/mesh2sdf.sh
```

## File Overview
Here is the description of some important files and folders.
- `bin/`: folder for temporary and output files
  - `imgs/`: folder for plots from the scripts
  - `output/`: log files for the evaluation
  - `result/`: file and video results
- `data/`: assets for iDART
  - `scenes/`: folders for each 3D scene with obj-files
  - `optim_interaction/`: folders for some example scenes with different configuration files
  - `stand.pkl`, `VolSMPL_frame.pkl`: initial position
- `demos/`: bash scripts executing the Python scripts
  - `examples.sh`: running some example scenarios with different motions and scenes
  - `msh2sdf.sh`: running some experiments with VolSMPL and Mesh2SDF
  - `evaluate.sh`: running the evaluation on the given motions
- `evaluation/`: scripts for evaluation
  - `scene_interaction.py`: script for the evaluation of the resulting motion from `optim_scene_*.py`
- `mld/`: optimisation scripts
  - `optim_scene_mld.py`: scene interaction with VolSMPL
  - `optim_scene_msh2sdf.py`: scene interaction with Msh2SDF
- `mld_denoiser/`: data and checkpoints of the model
  - `mld_fps_clip_repeat_euler/checkpoint_300000/optim/`: output folder for the motion sequences
- `check_data.sh`: bash script checks if necessary files exist
- `run.sh`: batch script running `demos/examples.sh`