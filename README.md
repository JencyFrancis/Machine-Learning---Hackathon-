Machine Learning Hackathon

This project was completed as part of a one day machine learning hackathon. Our group used the SVHN (Street View House Numbers) dataset to develop an image classification model capable of recognising digits from real world images.

We explored transfer learning using pre trained deep learning models and compared the assistance provided by four Generative AI tools: ChatGPT, DeepSeek, Gemini and Microsoft Copilot.

Dataset

We used the SVHN dataset, which contains coloured images of house numbers captured from Google Street View.

Image dimensions: 32 × 32 pixels

Number of classes: 10 (digits 0 to 9)

Training images: 73,257

Testing images: 26,032

Additional images: 531,131

Models Used

We explored three transfer learning architectures:

EfficientNet

MobileNetV2

ResNet50

Each AI tool suggested different approaches to preprocessing, model selection and training.

AI Tools Comparison
We used all four AI tools during the project, and each one took a slightly different approach.

ChatGPT: Suggested EfficientNet and provided detailed explanations. However, the model produced poor predictions, with the confusion matrix showing that it was predicting the same class repeatedly.

Gemini: Also suggested EfficientNet B0. Its main contribution was identifying possible reasons for the low performance and suggesting ways to improve the model through fine tuning and better preprocessing.

DeepSeek: Initially used EfficientNet B0, which achieved 18.85% accuracy but had four coding errors. Its second attempt used MobileNetV2 and achieved 18.89% accuracy without reported coding errors.

Copilot: Suggested ResNet50 and required six prompts during development. Although we faced some coding issues, the model achieved approximately 30% accuracy after five epochs.

The tools also differed in code quality, explanations, preprocessing techniques and debugging support.

Key Findings

Copilot achieved the highest reported accuracy in our experiments.

DeepSeek provided a lightweight MobileNet implementation.

Gemini offered useful suggestions for improving model performance.

ChatGPT provided detailed explanations and debugging guidance.

AI generated code required testing and corrections before use.

Technologies Used

Python, Google Colab, TensorFlow, Keras, NumPy, Pandas, Matplotlib and Scikit learn.

Conclusion

This project helped us understand transfer learning and its application to real world image classification. It also showed us how different Generative AI tools can support machine learning development.

We learned that AI tools can save time and provide useful guidance, but their code and suggestions should always be tested and evaluated.
