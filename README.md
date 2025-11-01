# Audio CNN Classifier 🎵

A deep learning project for audio classification using Convolutional Neural Networks (CNN) with real-time visualization of feature maps and model predictions.

## Tech Stack & Tools 🛠️

### Machine Learning & Deep Learning
- ![PyTorch](https://img.shields.io/badge/PyTorch-%23EE4C2C.svg?style=for-the-badge&logo=PyTorch&logoColor=white) - Deep Learning Framework
- ![TensorBoard](https://img.shields.io/badge/TensorBoard-%23FF6F00.svg?style=for-the-badge&logo=TensorFlow&logoColor=white) - ML Visualization
- ![NumPy](https://img.shields.io/badge/numpy-%23013243.svg?style=for-the-badge&logo=numpy&logoColor=white) - Numerical Computing
- ![Pandas](https://img.shields.io/badge/pandas-%23150458.svg?style=for-the-badge&logo=pandas&logoColor=white) - Data Manipulation
- ![librosa](https://custom-icon-badges.demolab.com/badge/librosa-grey.svg?style=for-the-badge) - Audio Processing
- ![torchaudio](https://custom-icon-badges.demolab.com/badge/torchaudio-red.svg?style=for-the-badge) - Audio Processing with PyTorch

### Frontend
- ![React](https://img.shields.io/badge/react-%2320232a.svg?style=for-the-badge&logo=react&logoColor=%2361DAFB) - UI Library
- ![Next.js](https://img.shields.io/badge/Next.js-black?style=for-the-badge&logo=next.js&logoColor=white) - React Framework
- ![TypeScript](https://img.shields.io/badge/typescript-%23007ACC.svg?style=for-the-badge&logo=typescript&logoColor=white) - Type-safe JavaScript
- ![TailwindCSS](https://img.shields.io/badge/tailwindcss-%2338B2AC.svg?style=for-the-badge&logo=tailwind-css&logoColor=white) - CSS Framework

### Backend & Deployment
- ![FastAPI](https://img.shields.io/badge/FastAPI-005571?style=for-the-badge&logo=fastapi) - API Framework
- ![Modal](https://custom-icon-badges.demolab.com/badge/Modal-black.svg?style=for-the-badge) - Cloud Infrastructure
- ![Python](https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54) - Backend Language

### Development Tools
- ![Visual Studio Code](https://img.shields.io/badge/VS%20Code-0078d7.svg?style=for-the-badge&logo=visual-studio-code&logoColor=white) - Code Editor
- ![Git](https://img.shields.io/badge/git-%23F05033.svg?style=for-the-badge&logo=git&logoColor=white) - Version Control
- ![GitHub](https://img.shields.io/badge/github-%23121011.svg?style=for-the-badge&logo=github&logoColor=white) - Code Repository
- ![npm](https://img.shields.io/badge/NPM-%23CB3837.svg?style=for-the-badge&logo=npm&logoColor=white) - Package Manager

## Project Structure 📁

```
audio-cnn/
├── model.py              # CNN model architecture
├── train.py             # Training script
├── main.py              # Modal deployment and API
├── requirements.txt     # Python dependencies
│
└── audio-cnn-visualisation/  # Frontend application
    ├── src/
    │   ├── app/        # Next.js pages
    │   └── components/ # React components
    ├── package.json    # Node.js dependencies
    └── tsconfig.json   # TypeScript configuration
```

## Features 🌟

- Audio classification using CNN
- Real-time feature map visualization
- Interactive web interface
- GPU-accelerated inference
- Spectrogram generation
- Waveform visualization
- Model training monitoring

## Model Architecture 🧠

The CNN model processes audio data through the following steps:
1. Audio to Mel Spectrogram conversion
2. Multiple convolutional layers with feature map extraction
3. Classification head for 50 audio classes

## Deployment 🚀

The project uses Modal for seamless deployment:
- GPU-accelerated inference
- Automatic scaling
- API endpoint generation
- Volume management for model weights

## Development Setup 💻

1. Install Python dependencies:
\`\`\`bash
pip install -r requirements.txt
\`\`\`

2. Install frontend dependencies:
\`\`\`bash
cd audio-cnn-visualisation
npm install
\`\`\`

3. Run development servers:
\`\`\`bash
# Backend
modal deploy main.py

# Frontend
npm run dev
\`\`\`

## License 📄

[MIT License](LICENSE)