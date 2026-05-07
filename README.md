# VISION-BASED TEMPORAL RISK PREDICTION FOR SAFE OVERTAKING USING CUSTOM CNN

## Overview
A deep learning–powered driver assistance system designed to predict overtaking risk in real time using monocular dashcam video, Dense Optical Flow, and a Custom Convolutional Neural Network (CNN).

This project focuses on analyzing temporal motion patterns from driving scenes to determine whether overtaking is **Safe** or **Dangerous**, providing an intelligent low-cost road safety solution without requiring LiDAR or expensive depth sensors.

---

## Motivation
Unsafe overtaking is a major cause of road accidents due to incorrect judgment of vehicle speed, relative motion, and timing. Traditional object-detection systems identify vehicles but often fail to understand dynamic overtaking behavior over time.

This system addresses that gap by:
- Capturing motion evolution using Dense Optical Flow
- Learning overtaking behavior patterns with a Custom CNN
- Applying temporal smoothing for stable real-time risk prediction

---

## Key Features
- Real-time overtaking risk prediction
- Monocular camera-based system (cost-effective)
- Dense Optical Flow motion extraction
- Custom CNN for motion-based classification
- Temporal smoothing using Exponential Smoothing
- Outputs:
  - SAFE TO OVERTAKE
  - DO NOT OVERTAKE
- Lightweight architecture for future embedded deployment

---

## Tech Stack
- Python
- OpenCV
- TensorFlow / Keras
- NumPy
- Matplotlib
- Google Colab / Kaggle

---

## Workflow
1. Input driving video / dashcam dataset  
2. Frame extraction and preprocessing  
3. Dense Optical Flow generation  
4. Motion magnitude map creation  
5. Custom CNN training  
6. Frame-level risk prediction  
7. Temporal smoothing  
8. Final overtaking safety decision  

---

## Mathematical Foundation
### Optical Flow Constraint:
Iₓu + Iᵧv + Iₜ = 0

### Temporal Risk Smoothing:
Rₜ = αRₜ₋₁ + (1 - α)R̂ₜ

Where:
- R̂ₜ = Raw CNN prediction
- Rₜ = Final temporal risk
- α = Smoothing factor

---

## Custom CNN Architecture
- Input: 64x64 Motion Magnitude Map
- Conv2D (16 filters)
- Batch Normalization
- MaxPooling
- Conv2D (32 filters)
- Batch Normalization
- MaxPooling
- Flatten
- Dense Layer (64 Units)
- Dropout
- Sigmoid Output Layer

---

## Performance
### Comparative Results:
| Model | Accuracy | Macro F1 | Weighted F1 |
|-------|----------|----------|-------------|
| Custom CNN | 93.3% | 0.89 | 0.93 |
| MobileNetV2 | 84.7% | 0.64 | 0.73 |
| EfficientNetB0 | 79.0% | 0.60 | 0.76 |

### Outcome:
Custom CNN outperformed baseline lightweight models in overtaking risk prediction. According to the comparative performance table on page 22, the proposed Custom CNN achieved the highest overall accuracy and F1 metrics. :contentReference[oaicite:0]{index=0}

---

## Sample Output
- Risk Score: 62% → DO NOT OVERTAKE  
- Risk Score: 0% → SAFE TO OVERTAKE  

---

## Applications
- ADAS (Advanced Driver Assistance Systems)
- Road safety monitoring
- Smart transportation systems
- Autonomous driving research
- Traffic surveillance

---

## Kaggle Notebook
https://www.kaggle.com/code/janamit/notebook2b4ec5e92d/edit

---

## Future Enhancements
- Depth estimation integration
- Real-time embedded deployment
- Multi-risk driving scenario prediction
- Larger-scale dataset training
- Edge AI optimization

---

## Project Highlights
- Vision-based temporal behavior analysis
- Physics-inspired motion understanding
- Cost-efficient monocular system
- Research-backed architecture
- Real-world road safety relevance

---

## References
- KITTI Dataset
- nuScenes Dataset
- FlowNet
- MobileNetV2
- EfficientNetB0
- IEEE / CVPR / ICCV research papers

---

## Author
**Janarthanan S**  
B.E Electronics and Communication Engineering  
Madras Institute of Technology, Anna University  

---

## Conclusion
This project demonstrates how temporal motion understanding combined with Dense Optical Flow and a Custom CNN can significantly improve overtaking safety prediction. By focusing on motion evolution instead of static object detection alone, the system provides a practical and scalable approach for next-generation intelligent transportation systems.
