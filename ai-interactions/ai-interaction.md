Phase 1

Purpose of AI assistance
- Generative AI (ChatGPT) was used as an active assistant during the analysis of the original and fine-tuned YOLO11m models on the VisDrone dataset.

Key prompts used
- How can we compare the predictions of the original and fine-tuned YOLO11m models?
- How can we look at how well it detects small-object and busy scenes?
- How can we evaluate false positives, false negatives and true positives using ground-truth annotations?
- How can we visualize how each class has performed?
- How should we interpret the chnages in precision, recall and F1-score score?

Accepted suggestions
- Compare the models using the same images in the validation set.
- Analysing detection counts and confidence scores.
- Investigate how well small objects and busz scenes are detected.
- Evaluate predictions using ground-truth annotations.
- Create a comparison chart of the F1 score for each class.

Phase 2

1. Questions & Directions
AI suggested: Looking inside the model. AI proposed EigenCAM and UMAP embeddings to test internal feature routing and overlap.
Human-only pursued: Manual input masking (hiding borders/centers of single crops). We overlooked this, relying instead on the dataset's built-in occlusion labels.
2. Visualization Designs
AI facilitated: Scaling the analysis. The human pair tested 1 reference crop; AI helped us process thousands of boxes simultaneously using automated ROI-pooling and complex matplotlib layouts.
AI introduced issues: AI suggested a polished "metrics vs. training count" scatter plot that looked good but answered no scientific question. It also introduced bugs (hardcoded Linux paths causing silent NoneType crashes, and resizing heatmaps to 1280x1280 ignoring aspect-ratio padding).
3. Findings
Similarities & Differences: Both pairs found bicycle/motor confusion. The human pair noted pixel similarity; we proved it mathematically (confused bikes have 54% motor neighbors). We uniquely discovered the FPN scale-routing failure (pedestrians ignored at high-res P3).
AI misinterpretations: AI initially interpreted high attention lift at P5 as a "success." Humans had to reframe this: focusing on a 1-pixel-wide pedestrian at low resolution is a failure of spatial reasoning, not a success.
4. Collaboration & Best Practices
Helpful vs. Unhelpful: AI was excellent at writing boilerplate code and suggesting techniques (EigenCAM/UMAP). It was terrible at debugging and scientific judgment.
Human intervention: Critical for root-cause analysis. When a plot crashed with NoneType, AI tried to patch the symptom with an if check. We read the validation logs, realized the dataset path was hardcoded to a Colab directory, and fixed the architecture.
5. Key Example
The NoneType bug: AI hardcoded /datasets/VisDrone/labels. On Windows, the folder didn't exist, the loop silently skipped, and the plot crashed. AI's fix was to hide the error; our fix was to read the logs and use check_det_dataset() to dynamically find the path.
