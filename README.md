### 7 Segment Neural Network

This project is a simple neural network that recognises digits from seven-segment 'LED' representations. Each digit (0–9) can be encoded as a binary pattern representing which segments are on or off. The network is trained to map these patterns to the correct digit.

**Key Feature:**
- Predicts digits from seven-segment display patterns.
- Visualisation of network structure, activations, and training progress.
- Lightweight supervised learning model suitable for small datasets.

**Technical Stack:**
- **Programming Language:** Julia 
- **Frontend/Visualisation:** Pluto notebook for plotting loss, accuracy, and network diagrams.
- **Neural Network Type:** Feedforward network with two hidden layers.
- **Activation Function:** ReLU (Rectified Linear Unit) used in hidden layers.
- **Training:** Supervised learning using all 10 digits encoded as binary patterns.  
- **Performance & Tracking:** Loss curve to monitor convergence and accuracy curve to track prediction performance.
