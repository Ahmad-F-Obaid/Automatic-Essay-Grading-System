# 🎓 Automatic Essay Grading System

An AI-powered system that automatically grades essays using a fine-tuned Mistral-7B language model with an interactive web interface.

## ✨ What It Does

- **Grades Essays Automatically**: Uses AI to score student essays (0-4 scale) with detailed feedback
- **Compares Models**: Evaluates baseline vs fine-tuned model performance
- **Batch Processing**: Grade multiple essays at once from JSON/CSV files
- **Interactive Interface**: Web-based UI for easy essay grading and analysis

## 🛠️ Key Components

- **Model**: Mistral-7B-Instruct fine-tuned with LoRA for essay grading
- **Interface**: Gradio web app with 5 tabs (single grading, comparison, batch processing, analytics, Science QA)
- **Evaluation**: Statistical metrics (MAE, RMSE, correlation, accuracy) with visualizations
- **Data**: JSON format with question, reference answer, student answer, marking scheme, and scores

## 📋 Requirements

- **Hardware**: T4 GPU (Google Colab recommended), 12GB+ GPU memory
- **Software**: Python 3.8+, PyTorch, Transformers, Unsloth, Gradio

## 🚀 Quick Start

1. **Google Colab** (Recommended): Open notebook → Enable T4 GPU → Upload `train.json` & `test.json` → Run all cells
2. **Local Setup**: Install dependencies → Run Jupyter notebook

## 📊 Data Format

JSON files with these required fields:
- `question`, `reference_answer`, `student_answer`, `mark_scheme`, `score`, `rationale`

Example:
```json
{
  "question": "What is the role of proteins?",
  "reference_answer": "Building blocks of cells...",
  "student_answer": "Proteins make cells...",
  "mark_scheme": {"1": "Mention cells", "2": "Mention enzymes"},
  "score": 1,
  "rationale": "Mentions cells but not enzymes"
}
```

## 📈 Results

- **15-30% better accuracy** than baseline model
- **Interactive web interface** with 5 tabs: single grading, batch processing, model comparison, analytics, Science QA
- **Multiple metrics**: MAE, RMSE, correlation, exact accuracy
- **25-minute total runtime** on T4 GPU

## 🎯 Usage

Upload your notebook to Google Colab, enable GPU, upload your training data, and run all cells sequentially. The system will fine-tune the model and launch an interactive web interface for essay grading.