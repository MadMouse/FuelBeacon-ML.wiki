Typical OCR text extraction - 
- Pre-processing
  - Noise reduction
  - Image Binarization, have been using greyscale
  - Deskewing
- Text segmentation
- Character recognition
  - Pattern matching
  - Feature extraction
  - Machine learning algorithms
- Post-processing
  - Spell-checking
  - Language-specific rules

Gemini text extraction - 
- Create prompt to be given to model, instructing fields to be extracted, returned in json format
- Provide image and prompt
- Convert json into pandas data frame? Think jsons can be sent directly to backend?

Gradio - opensource python library, rapidly build and share machine learning demos and applications [gemini_gradio - github https://github.com/AK391/gemini-gradio] 
<img width="1390" height="776" alt="GeminiCode" src="https://github.com/user-attachments/assets/ad9cafbf-1ee0-49c2-8d2d-e4049f458782" />
<img width="1262" height="602" alt="GradioCode" src="https://github.com/user-attachments/assets/bc193da0-7e39-43e1-a547-2fdcb27fe597" />

Gradio 'Image' - [gradio.Image()]
upload images as input or display as output