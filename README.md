# LIBERO and SmolVLA Project
**Objective**

Train and evaluate SmolVLA using the LIBERO benchmark through LeRobot. MS Copilot was used to assist in the making of this project.

**Environment**

Google Colab Pro

NVIDA L4 GPU

LeRobot v. 0.7.0

LIBERO

SmolVLA

**Training**

Command used:

lerobot-train \
  --policy.type=smolvla \
  --policy.load_vlm_weights=true \
  --policy.push_to_hub=false \
  --dataset.repo_id=lerobot/libero \
  --dataset.video_backend=torchcodec \
  --output_dir=/content/drive/MyDrive/robotics_project/checkpoints/libero_smolvla \
  --steps=100 \
  --batch_size=8
