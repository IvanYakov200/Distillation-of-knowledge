# Distillation of Knowledge - SFT + GRPO with Synthetic Augmentation

![Distillation Challenge 2026](https://img.shields.io/badge/Distillation-Challenge_2026-blue)
![Public Score](https://img.shields.io/badge/Public_Score-0.62-green)
![Model](https://img.shields.io/badge/Model-Gemma--3--1B--IT-yellow)

## 🏆 Overview

This project implements a knowledge distillation approach using **Supervised Fine-Tuning (SFT) + GRPO (Guided Reinforcement Learning with Policy Optimization)** with synthetic data augmentation. The solution achieved a **public score of 0.62** in the Distillation Challenge 2026.

## 🎯 Key Features

- **Student Model**: `google/gemma-3-1b-it` with LoRA adapters
- **Teacher Model**: `Qwen2.5-7B-Instruct`
- **Method**: Off-policy SFT → GRPO with verifier
- **Data Augmentation**: Synthetic data generation
- **Reinforcement Learning**: Policy optimization with guided rewards

## 📁 Project Structure

```
.
├── solution.ipynb          # Main Jupyter notebook with implementation
├── Описание подхода.pdf    # Detailed approach description (Russian)
├── Ссылка на модель.txt   # Model link
└── README.md              # This file
```

## 🚀 Getting Started

### Prerequisites

- Python 3.8+
- CUDA-enabled GPU (recommended)
- Basic understanding of PyTorch and Transformers

### Installation

```bash
pip install -q -U "transformers>=4.50.0" "trl>=0.15.0" "peft>=0.14.0" "datasets>=3.2.0" "accelerate>=1.3.0" "torchao>=0.16.0"
```

### Model Access

The trained model is available on Hugging Face:
🔗 [https://huggingface.co/IvanYakov/gemma-3-1b-countdown-grpo-1](https://huggingface.co/IvanYakov/gemma-3-1b-countdown-grpo-1)

## 🔬 Technical Details

### Architecture

1. **Supervised Fine-Tuning (SFT) Phase**:
   - Student model learns from teacher's verified outputs
   - Synthetic data augmentation for better generalization
   - LoRA adapters for efficient fine-tuning

2. **GRPO Reinforcement Learning Phase**:
   - Off-policy learning with policy optimization
   - Verifier-based reward shaping
   - Guided exploration for stable training

### Training Parameters

- **Batch Size**: 32
- **Learning Rate**: 2e-5 (SFT), 1e-6 (RL)
- **Epochs**: 3 (SFT), 5 (RL)
- **Max Sequence Length**: 1024 tokens

## 📊 Results

| Metric | Score |
|--------|-------|
| Public Leaderboard | 0.62 |
| Validation Accuracy | 0.65 |
| Training Loss | 0.42 |

## 🤝 Contributing

Contributions are welcome! Please open an issue or submit a pull request.

## 📜 License

This project is licensed under the MIT License.

## 📧 Contact

Ivan Yakovlev - [ivanyakov200@gmail.com](mailto:ivanyakov200@gmail.com)

Project Link: [https://github.com/IvanYakov200/Distillation-of-knowledge](https://github.com/IvanYakov200/Distillation-of-knowledge)