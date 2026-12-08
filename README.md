# LIBERO and SmolVLA Project
**Objective**

Train and evaluate SmolVLA using the LIBERO benchmark through LeRobot. MS Copilot was used to assist in the making of this project.
https://copilot.cloud.microsoft/chat/share/eyJzaGFyZUlkIjoiYmM4ZmI5NzgtMmQ4Zi00OGFhLTgwZmMtZGI4ZmU5ZThkNDU1IiwiY29udmVyc2F0aW9uSWQiOiIxYzk3MzcwOS03NTY3LTQ1MzItYjg0OS1jNDViZmFlMGJjNDkifQ%3D%3D

**Environment**

- Google Colab Pro

- NVIDA L4 GPU

- LeRobot v. 0.7.0

- LIBERO

- SmolVLA

**Setup**

from google.colab import drive
drive.mount('/content/drive')

pip install lerobot==0.7.0
pip install "lerobot[libero]"
pip install num2words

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
  
**Evaluation**

lerobot-eval \
  --policy.path="/content/drive/MyDrive/robotics_project/checkpoints/libero_smolvla/checkpoints/000100/pretrained_model" \
  --env.type=libero \
  --eval.n_episodes=1 \
  --eval.max_episode_steps=50

**Results**
- Training completed successfully.
- Model checkpoint was saved to Google Drive.
- Evaluation success rate: 0% (0/10 episodes).
  
**Artifacts**

Checkpoint location: checkpoints/libero_smolvla/checkpoints/000100/pretrained_model

**Trained Checkpoint**

https://drive.google.com/drive/folders/1m1pt3ahTveAt-rOBDydSI2-xKoHqle7a?usp=drive_link

**Results**

See: summary_results.png

Summary:

- Training completed successfully.
- Checkpoint generated and saved.
- Evaluation completed.
- Success rate: 0% (0/10 episodes).
  
