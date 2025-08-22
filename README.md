# 🚦 Synchronous Traffic Signals and Traffic Management

[![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)](https://www.python.org/downloads/)
[![YOLOv8](https://img.shields.io/badge/YOLOv8-Latest-orange.svg)](https://github.com/ultralytics/ultralytics)
[![OpenCV](https://img.shields.io/badge/OpenCV-4.x-green.svg)](https://opencv.org/)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

> An innovative deep learning-based traffic management system that dynamically synchronizes traffic signals using real-time data to optimize traffic flow, reduce congestion, and improve urban mobility.

## 📋 Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Problem Statement](#problem-statement)
- [Solution Approach](#solution-approach)
- [Data Collection & Processing](#data-collection--processing)
- [Model Architecture](#model-architecture)
- [Performance Metrics](#performance-metrics)
- [Installation](#installation)
- [Usage](#usage)
- [Project Structure](#project-structure)
- [Contributing](#contributing)
- [License](#license)

## 🌟 Overview

Urban areas worldwide face significant traffic congestion challenges, leading to delays, increased fuel consumption, and environmental pollution. Traditional traffic management systems are often static and unresponsive to real-time conditions, exacerbating these issues.

This project addresses these challenges by developing an intelligent traffic management system that leverages **YOLOv8** and **deep learning** to dynamically synchronize traffic signals based on real-time traffic data. The system aims to optimize traffic flow, reduce travel times, and improve air quality, promoting sustainable urban environments.

## ✨ Features

- 🎯 **Real-time Traffic Signal Detection**: YOLOv8-based detection of red, green, and yellow traffic signals
- 📊 **Dynamic Signal Synchronization**: Intelligent traffic signal timing based on real-time conditions
- 🎮 **GTA V Data Collection**: Innovative approach using gaming environment for realistic traffic simulation
- 📈 **Performance Analytics**: Comprehensive metrics and visualization tools
- 🔄 **Automated Processing**: End-to-end pipeline from video frames to traffic management decisions

## 🚨 Problem Statement

Traditional traffic management systems suffer from:
- **Static timing**: Fixed signal intervals regardless of traffic conditions
- **Poor responsiveness**: Inability to adapt to real-time traffic patterns
- **Increased congestion**: Suboptimal signal timing leading to traffic buildup
- **Environmental impact**: Higher emissions due to inefficient traffic flow

## 💡 Solution Approach

Our solution employs a **multi-stage approach**:

1. **Data Collection**: Strategic camera positioning and traffic recording
2. **Frame Extraction**: Automated frame extraction using OpenCV
3. **Annotation**: Roboflow-based traffic signal labeling
4. **Model Training**: YOLOv8 training with optimized hyperparameters
5. **Real-time Detection**: Live traffic signal state identification
6. **Signal Synchronization**: Dynamic timing optimization

## 📊 Data Collection & Processing

### Data Collection Methodology
- **Virtual Camera Positioning**: Strategic placement at key intersections
- **Traffic Recording**: Comprehensive footage capturing vehicle flow and signal states
- **Frame Extraction**: OpenCV-based extraction at 0.5-second intervals
- **Dataset Size**: 1,450 frames with 1,556 annotations

### Data Processing Pipeline
```
Video Recording → Frame Extraction → Annotation → Class Balancing → Training Dataset
```

### Annotation Process
- **Tool**: Roboflow
- **Categories**: Red, Green, Yellow traffic signals
- **Total Annotations**: 1,556 across all frames
- **Class Balancing**: 50% reduction of red signal frames to address imbalance
- **Final Dataset**: 517 balanced frames

### Data Distribution
![Data Distribution](https://github.com/user-attachments/assets/eb6b7f04-0b65-42ae-b362-fbd6aa447e8a)

### Traffic Signal Detection Heatmap
![Detection Heatmap](https://github.com/user-attachments/assets/d79069cd-5496-419b-9d24-30ae44bd8292)

## 🤖 Model Architecture

### YOLOv8 Selection Rationale

**Why YOLOv8?**
- ⚡ **Speed & Accuracy**: Optimal balance for real-time applications
- 📏 **Scalability**: Multiple model sizes (nano to extra-large)
- 🎯 **Precision**: High detection accuracy for traffic signals
- 🔄 **Real-time Processing**: Capable of live video stream analysis

### Training Configuration
- **Model**: YOLOv8m (medium)
- **Batch Size**: 4
- **Epochs**: 30
- **Optimization**: Computational resource efficiency

## 📈 Performance Metrics

### Baseline Performance Results

#### Precision-Confidence Analysis
- **Green Signal**: High precision with increasing confidence
- **Red Signal**: Gradual precision improvement
- **Yellow Signal**: Lower precision overall
- **All Classes**: 1.00 precision at 0.586 confidence

#### Precision-Recall Performance
- **Green Signal**: 0.995 precision across recall levels
- **Red Signal**: 0.964 precision across recall levels
- **Yellow Signal**: 0.052 precision (needs improvement)
- **Overall mAP@0.5**: 0.670

#### Training Metrics
- **Box Loss**: Steady decrease
- **Classification Loss**: Consistent improvement
- **mAP50**: Progressive increase over epochs
- **mAP50-95**: Steady improvement

### Confusion Matrix
![Confusion Matrix 1](https://github.com/user-attachments/assets/b76bb4c5-8411-4c87-a2fa-0cbb357408c5)
![Confusion Matrix 2](https://github.com/user-attachments/assets/eb0b1352-8207-4511-aaea-52984244e831)

### Final Results
![Final Results](https://github.com/user-attachments/assets/99a96d14-0e64-4c85-b7ae-d5933056b9d8)

## 🚀 Installation

### Prerequisites
- Python 3.8+
- CUDA-compatible GPU (recommended)
- Git

### Setup Instructions

1. **Clone the repository**
   ```bash
   git clone https://github.com/deepakstark47/TrafficeSignalSynchronisation.git
   cd TrafficeSignalSynchronisation
   ```

2. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Download pre-trained models**
   ```bash
   # Models are available in the Test 1/ directory
   ```

## 📖 Usage

### Basic Usage

1. **Frame Extraction**
   ```python
   # Run the frame extraction notebook
   jupyter notebook "Extract frames from Video.ipynb"
   ```

2. **Model Training**
   ```python
   # Use the YOLOv8 training notebook
   jupyter notebook "YoloV8 Custom Dataset New.ipynb"
   ```

3. **Traffic Analysis**
   ```python
   # Analyze traffic patterns
   jupyter notebook "car-count.ipynb"
   ```

### Advanced Configuration

- Modify `data.yaml` for custom dataset configuration
- Adjust training parameters in the YOLOv8 notebooks
- Customize frame extraction intervals in the extraction script

## 📁 Project Structure

```
Synchronous-Traffic-Signals-and-Traffic-Management-main/
├── 📊 Data Processing/
│   ├── Extract frames from Video.ipynb
│   ├── Data Cleaning and Visualization.ipynb
│   └── Cleaned Data.csv
├── 🤖 Model Training/
│   ├── YoloV8 Custom Dataset New.ipynb
│   ├── YoloV8 Custom Dataset.ipynb
│   └── data.yaml
├── 📁 Datasets/
│   ├── train/          # Training images and labels
│   ├── valid/          # Validation images and labels
│   └── test/           # Test images and labels
├── 🖼️ Frames/          # Extracted video frames
├── 📈 Analysis/
│   ├── car-count.ipynb
│   └── signalStatus.csv
└── 📋 Documentation/
    └── README.md
```

## 🔧 Technical Details

### Technologies Used
- **Deep Learning**: YOLOv8, PyTorch
- **Computer Vision**: OpenCV
- **Data Processing**: Pandas, NumPy
- **Annotation**: Roboflow
- **Development**: Jupyter Notebooks, Python

### Model Specifications
- **Architecture**: YOLOv8m
- **Input Resolution**: Variable (based on frame size)
- **Output Classes**: 3 (Red, Green, Yellow)
- **Inference Speed**: Real-time capable

## 🤝 Contributing

We welcome contributions! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

### Contribution Areas
- Model optimization
- Data collection improvements
- Performance enhancements
- Documentation updates
- Bug fixes

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- **Data Collection**: GTA V environment simulation
- **Annotation**: Roboflow platform
- **Model Framework**: Ultralytics YOLOv8
- **Research Community**: Traffic management and computer vision researchers

## 📞 Contact

- **Project Link**: [https://github.com/deepakstark47/TrafficeSignalSynchronisation](https://github.com/deepakstark47/TrafficeSignalSynchronisation)
- **Issues**: [GitHub Issues](https://github.com/deepakstark47/TrafficeSignalSynchronisation/issues)

## 🔮 Future Work

- [ ] Real-time traffic signal synchronization implementation
- [ ] Multi-intersection coordination
- [ ] Integration with existing traffic management systems
- [ ] Performance optimization for edge devices
- [ ] Extended dataset collection and model retraining

---

<div align="center">
  <p><strong>🚦 Making Urban Mobility Smarter, One Signal at a Time 🚦</strong></p>
  <p>⭐ Star this repository if you find it helpful!</p>
</div>





