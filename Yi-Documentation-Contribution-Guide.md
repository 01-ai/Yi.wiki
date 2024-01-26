# Doc Repo
```
Yi Repository Structure
│
├── README // Readme platform headers of Hugging Face, ModelScope, WiseModel
│
├── VL // Readme and images of Yi vision language model
│
├── assets // Images used in readme of Yi large language model
│
├── docs // Documentation files of Yi large language model
│
├── README.md // English readme
│
└── README_CN.md // Chinese readme
```

# Using full web addresses (absolute paths) in documents

**Why this is important:**

1. **Universal compatibility**: our documents are not only hosted on GitHub but are also shared with platforms like Hugging Face, ModelScope, and Wise Model. these platforms display the content directly from GitHub.

2. **Avoid broken links**: using shorter web addresses (relative paths) can lead to broken links on platforms other than GitHub. to ensure all links and images work correctly everywhere, we use full web addresses (absolute paths).

**Steps for using full web addresses:** 

1. **Locate your image**: go to the GitHub page where your image is located.

2. **Copy the image address**: right-click on the image and choose "Copy Image Address". ensure the URL ends with `raw=true` (e.g.https://github.com/01-ai/Yi/blob/main/assets/img/yi_34b_chat_web_demo.gif?raw=true. This is how GitHub handles direct links to images).

3. **Use the full address**: in your document, use this full address for images and links. this ensures they display correctly on every platform where the document is available.

For more information about full web addresses, see [How to get "raw" links from GitHub (getting the raw image link)](https://github.com/mrdbourke/pytorch-deep-learning/discussions/530).

# Yi Writing Style Guide
This guide references IBM Style Guide, Microsoft Style Guide, Google Developer Documentation Style, Apple Style Guide, Adobe Style, and so on for more exhaustive guidance.

- **Basic Principles**
   - Conciseness: Encourage the use of clear, straightforward language.
   - Clarity: Ensure text is easily understandable and free from ambiguities.
   - Consistency: Maintain uniformity in terms and formatting throughout the document.

- **Language and Grammar**
   - Voice: **Active voice** text is recommended to enhance readability.
   - Sentence Structure: Use clear and concise sentence structures.
   - Grammatical Accuracy: Ensure the text adheres to grammatical rules.

- **Formatting and Typography**
   - Headings and Subheadings
     Headings and subheadings are used to structure and organize your content clearly. They help readers navigate the document and understand the hierarchy of information.
   -  Paragraphs
      - Length: Keep paragraphs concise. Aim for 3-5 sentences per paragraph. This helps in maintaining reader engagement and making the text more digestible.
      - Structure: Start each paragraph with a clear topic sentence. Follow with supporting sentences and conclude with a final statement that summarizes or transitions to the next paragraph.
   - Bullets and Lists
      - For bullet points, use a consistent style of bullets throughout the document. For numbered lists, use sequential numbers and ensure the list aligns vertically.
   - Charts and Images
      - **Relevance**: Include charts and images that are directly relevant to the content. They should support and enhance the textual information, not replace it.
      - **Quality**: Ensure all charts and images are of high resolution and clearly visible. Label each chart and image with a descriptive caption.

- **Terminology and Vocabulary**
   - Technical Terms: Define the correct usage of technical terms.
   - Avoiding Jargon: Reduce or explain jargon for the understanding of non-expert readers.
   - Abbreviations and Acronyms: Standardize the use of abbreviations.

- **Tone and Style**
   - Formal vs Informal: Choose formal style.
   - Consistency in Tone: Maintain a consistent tone and style throughout the document.




