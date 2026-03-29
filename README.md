### CRNN Architecture (Approach A)
![CRNN Architecture Diagram](https://github.com/Aarnav5037/aarnav-renaissance/blob/main/Approach_A.png?raw=true)
### Seq2Seq with Attention (Approach B)
![Seq2Seq Architecture Diagram](https://github.com/Aarnav5037/aarnav-renaissance/blob/main/Approach_B.png?raw=true)
---
Specific Test I. Optical Character Recognition of printed sources
## OCR and LLM Post-Processing Pipeline: Experimental Methodology

### 1. Document Preprocessing and Page Segmentation
The pipeline begins by converting PDF pages into images. To handle double-page scans, I implemented a custom splitting function based on **horizontal pixel density** rather than a simple midline cut. By detecting significant "white space" gaps only when the image width exceeds the height, the system accurately identifies true split points, significantly outperforming standard geometric splits.

### 2. Text Detection and Line Grouping
I utilized the **CRAFT (Character Region Awareness for Text Detection)** model to extract word-level bounding boxes. After refining the environment requirements to ensure stability, I transitioned from word-level to line-level analysis:
* **Spatial Grouping:** Word boxes are clustered into lines by calculating centroid proximity along the y-axis.
* **Transcription Alignment:** To ensure the detected lines match the ground-truth transcription count, I developed a secondary alignment function. This divides the page into horizontal segments (accounting for headers and footers) and maps the most prominent CRAFT boxes to their corresponding transcription lines, ensuring high-fidelity training pairs.

### 3. Data Augmentation and Labeling
To improve model robustness and expand the training set, I implemented a custom augmentation suite. Beyond standard adjustments like brightness, noise, and blur, I integrated specialized functions to simulate **historical document artifacts**, such as:
* Ink bleeding and fading.
* Affine distortions.
* Specific character-level "noise" typical of older prints.

Labels are managed at the line level, with each line stored as an individual text file mapped to its respective book directory.

### 4. Model Architectures: CRNN vs. Seq2Seq
I experimented with two distinct architectural philosophies to find the optimal balance between alignment and accuracy.

#### Approach A: Convolutional Recurrent Neural Network (CRNN)
I developed a character-level vocabulary using a $1200 \times 50$ input resolution. A key finding was the necessity of explicit **masking and OOV (Out-of-Vocabulary) tokens** to prevent padding from degrading the learning signal. I tested two variations:
* **Shallow Architecture:** Two convolutional layers (up to 64 filters) followed by two BiLSTM layers ($256, 128$) and a **CTC (Connectionist Temporal Classification)** loss layer.
* **Deep Architecture:** Four convolutional layers (up to 256 filters) with an added **auxiliary Sparse Categorical Cross-Entropy loss** to force tighter character-level alignment.
* **Optimization:** Both versions utilized the Adam optimizer with gradient clipping and "Reduce on Plateau" learning rate scheduling to stabilize convergence.

#### Approach B: Sequence-to-Sequence (Seq2Seq) with Attention
To capture more complex linguistic dependencies, I built a Seq2Seq model:
* **Encoder:** Two CNN layers and a BiLSTM ($128$) to extract spatial features.
* **Decoder:** An LSTM-based decoder using **Bahdanau Attention** to focus on specific image regions during character generation.
* **Formatting:** This approach required adding `<SOS>` and `<EOS>` tokens to the vocabulary and generating shifted decoder targets for loss calculation.

### 5. LLM-Based Error Correction
For the final refinement stage, I integrated the **Qwen2.5-1.5B Instruct** model. I chose this specific model for its balance of efficiency and open-source flexibility. The model is prompted to perform "context-aware" correction on the Spanish text—fixing broken words and spacing while strictly preserving archaic vocabulary and original meanings to avoid unnecessary modernization.

### 6. Evaluation Metrics
To rigorously track the impact of each architectural change and the LLM post-processing, I calculated three primary metrics using **Levenshtein Distance**:
1.  **CER** (Character Error Rate)
2.  **WER** (Word Error Rate)
3.  **Exact Match Accuracy**

---
