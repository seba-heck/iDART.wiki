The `optim_scene_mld.py` script is designed for scene interaction optimization using the VolumetricSMPL model. It generates motion sequences for a humanoid model interacting with a scene, guided by text prompts and optimization constraints.

The `optim_scene_msh2sdf.py` script is the original script from DART.

### Key Features
1. **VolumetricSMPL Integration**:
   - Uses SMPL-X body models with volumetric representations for collision and contact detection.
   - Supports male and female body models.

2. **Optimization Routine**:
   - Generates motion sequences based on text prompts and goal joint positions.
   - Optimizes motion using constraints like collision, jerk, and floor contact.

3. **Scene Interaction**:
   - Loads 3D scene meshes and calculates Signed Distance Function (SDF) values for collision and contact detection.

4. **Text-Guided Motion**:
   - Uses CLIP-based text embeddings to guide motion generation.

5. **Visualization**:
   - Optionally visualizes SDF values and motion sequences as 3D scatter plots.
   - Exports results for Blender rendering.

### Inputs
- **Scene Configuration** (`interaction_cfg`):
  - JSON file defining the scene, floor height, and interaction details (e.g., text prompts, goal joints).
- **Model Checkpoints**:
  - Denoiser and VAE checkpoints for motion generation.
- **Optimisation**:
  - Weights of loss functions and optimisation parameters.

### Outputs
- **Motion Sequences**:
  - Saved as `.pkl` files containing joint positions, translations, and orientations.
- **SMPL-X Data**:
  - Exported as `.npz` files for Blender rendering.
- **Loss Metrics**:
  - Logged in `losses_mld.txt` for analysis.
- **Visualization**:
  - SDF scatter plots saved as `.png` files.

### Key Functions
1. **`optimize()`**:
   - Main optimization loop for generating motion sequences.
   - Balances multiple loss terms (collision, jerk, floor contact, etc.).

2. **`calc_vol_sdf()`**:
   - Computes SDF values for scene points relative to the SMPL-X model.

3. **`sample_scene_points()`**:
   - Load and format scene points for SDF evaluations.

4. **`get_text_prompts()`**:
   - Parses text prompts into structured actions for motion generation.

5. **`plot_sampled_points_with_sdf()`**:
   - Visualizes SDF values and SMPL-X body positions in 3D.

---
### Notes
- Adjust `batch_size` and `optim_steps` based on available resources.