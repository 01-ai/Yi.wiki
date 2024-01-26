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

2. **Copy the image address**: right-click on the image and choose "Copy Image Address". ensure the URL ends with `raw=true` (e.g.https://github.com/mrdbourke/pytorch-deep-learning/blob/main/images/04-pizza-dad.jpeg?raw=true. This is how GitHub handles direct links to images).

3. **Use the full address**: in your document, use this full address for images and links. this ensures they display correctly on every platform where the document is available.

For more information about full web addresses, see [How to get "raw" links from GitHub (getting the raw image link)](https://github.com/mrdbourke/pytorch-deep-learning/discussions/530).

# Yi Writing Style Guide
This guide references IBM Style Guide, Microsoft Style Guide, Google Developer Documentation Style, Apple Style Guide, Adobe Style, and so on for more exhaustive guidance.
