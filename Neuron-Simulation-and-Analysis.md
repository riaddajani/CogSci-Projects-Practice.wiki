Introduction:
Designed and developed an advanced software tool that simulates neuron firing using the Hodgkin-Huxley (H&H) model and analyzes the resulting neural signals. This software solution aims to provide insights into neural dynamics and can potentially be integrated into a Brain-Computer Interface (BCI) system for real-time neural signal processing.

https://github.com/riaddajani/CogSci-Projects-Practice/blob/main/H%26H_FT_NN.ipynb

Problem:
Neural signals are complex and dynamic, making them challenging to analyze and interpret. Traditional methods often lack the granularity to capture intricate neural patterns, hindering advancements in neural interfaces.

Solution:
Neuron Simulation: Utilized the H&H model to simulate a neuron's response to external stimuli, considering various ion channel dynamics.

Incorporated random noise to mimic real-world conditions.
Used Euler's method for numerical approximation, ensuring accuracy and computational efficiency.
Signal Decomposition: Applied Discrete Wavelet Transform (DWT) to decompose the neural signal into its frequency components, providing a more detailed view of the neural dynamics.

Feature Extraction: Employed Fast Fourier Transform (FFT) to extract salient features from the signal, making it feasible for real-time applications.

Neural Network for Prediction: Trained a multi-layered perceptron (MLP) neural network to predict neuron voltage based on the PSD of the signal. The orthogonal initialization method was applied, reducing the error rate by approx. 3.76%.

Results:
Achieved a high-fidelity simulation of neuron firing, providing a realistic representation of neural dynamics.
Successfully decomposed and filtered the signal, highlighting intricate patterns not visible in the raw data.
Neural network demonstrated a promising ability to predict neuron voltage based on the signal's features, opening the door for real-time applications in BCI systems.