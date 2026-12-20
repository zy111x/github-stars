---
project: AI-For-Beginners
stars: 72051
description: 12 Weeks, 24 Lessons, AI for All!
url: https://github.com/microsoft/AI-For-Beginners
---

Artificial Intelligence for Beginners - A Curriculum
====================================================

AI For Beginners - _Sketchnote by @girlie\_mac_

Explore the world of **Artificial Intelligence** (AI) with our 12-week, 24-lesson curriculum! It includes practical lessons, quizzes, and labs. The curriculum is beginner-friendly and covers tools like TensorFlow and PyTorch, as well as ethics in AI

Not sure where to start? The study guide helps you choose a path (new to AI, fast track, no GPU, TensorFlow or PyTorch), shows planning times for each stage, and lists common problems.

### 🌐 Multi-Language Support

#### Translations maintained with Co-op Translator

Arabic | Bengali | Bulgarian | Burmese (Myanmar) | Chinese (Simplified) | Chinese (Traditional, Hong Kong) | Chinese (Traditional, Macau) | Chinese (Traditional, Taiwan) | Croatian | Czech | Danish | Dutch | Estonian | Finnish | French | German | Greek | Hebrew | Hindi | Hungarian | Indonesian | Italian | Japanese | Kannada | Khmer | Korean | Lithuanian | Malay | Malayalam | Manipuri (Meitei Mayek) | Marathi | Nepali | Nigerian Pidgin | Norwegian | Persian (Farsi) | Polish | Portuguese (Brazil) | Portuguese (Portugal) | Punjabi (Gurmukhi) | Romanian | Russian | Serbian (Cyrillic) | Slovak | Slovenian | Spanish | Swahili | Swedish | Tagalog (Filipino) | Tamil | Telugu | Thai | Turkish | Ukrainian | Urdu | Vietnamese

> **Prefer to Clone Locally?**
> 
> This repository includes 50+ language translations which significantly increases the download size. To clone without translations, use sparse checkout:
> 
> **Bash / macOS / Linux:**
> 
> git clone --filter=blob:none --sparse https://github.com/microsoft/AI-For-Beginners.git
> cd AI-For-Beginners
> git sparse-checkout set --no-cone '/\*' '!translations' '!translated\_images'
> 
> **CMD (Windows):**
> 
> git clone --filter=blob:none --sparse https://github.com/microsoft/AI-For-Beginners.git
> cd AI-For-Beginners
> git sparse-checkout set --no-cone "/\*" "!translations" "!translated\_images"
> 
> This gives you everything you need to complete the course with a much faster download.

**If you wish to have additional translations languages supported are listed here**

Translations are completed automatically by Microsoft Co-op Translator, so please do not edit them by hand. If you find a problem in a language, open an issue in Azure/co-op-translator. If the mistake is in the English text, fix it here and the translations will follow.

Join the Community
------------------

🤝 Contributing
---------------

We welcome contributions from the community! Whether you're fixing typos, improving documentation, or adding new examples, your help makes this curriculum better for everyone. Check out our CONTRIBUTING.md guide to get started.

What you will learn
-------------------

**Mindmap of the Course**

In this curriculum, you will learn:

-   Different approaches to Artificial Intelligence, including the "good old" symbolic approach with **Knowledge Representation** and reasoning (GOFAI).
-   **Neural Networks** and **Deep Learning**, which are at the core of modern AI. We will illustrate the concepts behind these important topics using code in two of the most popular frameworks - TensorFlow and PyTorch.
-   **Neural Architectures** for working with images and text. We will cover recent models but may be a bit lacking in the state-of-the-art.
-   Less popular AI approaches, such as **Genetic Algorithms** and **Multi-Agent Systems**.

What we will not cover in this curriculum:

> Find all additional resources for this course in our Microsoft Learn collection

-   Business cases of using **AI in Business**. Consider taking Introduction to AI for business users learning path on Microsoft Learn, or AI Business School, developed in cooperation with INSEAD.
-   **Classic Machine Learning**, which is well described in our Machine Learning for Beginners Curriculum.
-   Practical AI applications built using **Foundry Tools** (formerly Azure Cognitive Services). For this, we recommend that you start with modules on Microsoft Learn for vision, natural language processing, **generative AI apps in Microsoft Foundry** and others.
-   Specific ML **Cloud Frameworks**, such as Azure Machine Learning, Microsoft Fabric, or Azure Databricks. Consider using Build and operate machine learning solutions with Azure Machine Learning and Build and Operate Machine Learning Solutions with Azure Databricks learning paths.
-   **Conversational AI** and **Chat Bots**. There is a separate Create conversational AI solutions learning path, and you can also refer to this blog post for more detail.
-   **Deep Mathematics** behind deep learning. For this, we would recommend Deep Learning by Ian Goodfellow, Yoshua Bengio and Aaron Courville, which is also available online at https://www.deeplearningbook.org/.

For a gentle introduction to _AI in the Cloud_ topics you may consider taking the Get started with AI applications and agents on Azure Learning Path.

### Choose your route: local or hosted AI models

The lessons are designed to run on your own computer with the free tools in How to run the code. **That route needs no Azure account, subscription or model API key.** If you also want to try a language model next to the lessons, there are two optional routes:

What differs

Local route (start here)

Hosted route (optional)

Where the model runs

On your own computer

In your own Microsoft Foundry project, as a _deployment_ (a named model endpoint that you create and call by name)

What you need

No Azure account, subscription or API key

An Azure subscription and a Microsoft Entra ID sign-in (Azure's identity service); usage may cost money

Who looks after the model

You do

The service does, and it retires models on a published retirement schedule

Where to start

Foundry Local extra

Microsoft Foundry extra

The difference in one sentence: a local model runs on hardware you control, while a hosted model runs on a cloud service that manages the hardware and the model lifecycle and can bill your subscription. The lessons do not depend on either extra. Older models that the lessons mention are historical examples of how the field developed, not recommendations of a model to use today.

Content
=======

Lesson Link

PyTorch/Keras/TensorFlow

Lab

0

Course Setup

Setup Your Development Environment

I

**Introduction to AI**

01

Introduction and History of AI

\-

\-

II

**Symbolic AI**

02

Knowledge Representation and Expert Systems

Expert Systems / Ontology /Concept Graph

III

**Introduction to Neural Networks**

03

Perceptron

Notebook

Lab

04

Multi-Layered Perceptron and Creating our own Framework

Notebook

Lab

05

Intro to Frameworks (PyTorch/TensorFlow) and Overfitting

PyTorch / Keras / TensorFlow

Lab

IV

**Computer Vision**

TensorFlow

Explore Computer Vision on Microsoft Azure

06

Intro to Computer Vision. OpenCV

Notebook

Lab

07

Convolutional Neural Networks & CNN Architectures

PyTorch /TensorFlow

Lab

08

Pre-trained Networks and Transfer Learning and Training Tricks

PyTorch / TensorFlow

Lab

09

Autoencoders and VAEs

PyTorch / TensorFlow

10

Generative Adversarial Networks & Artistic Style Transfer

PyTorch / TensorFlow

11

Object Detection

PyTorch / TensorFlow

Lab

12

Semantic Segmentation. U-Net

PyTorch / TensorFlow

Lab

12a

Optional: generate and edit images with an MAI image model (hosted, costs money)

Notebook

V

**Natural Language Processing**

TensorFlow

Explore Natural Language Processing on Microsoft Azure

13

Text Representation. Bow/TF-IDF

PyTorch / TensorFlow

14

Semantic word embeddings. Word2Vec and GloVe

PyTorch / TensorFlow

15

Language Modeling. Training your own embeddings

PyTorch / TensorFlow

Lab

16

Recurrent Neural Networks

PyTorch / TensorFlow

17

Generative Recurrent Networks

PyTorch / TensorFlow

Lab

18

Transformers. BERT.

PyTorch /TensorFlow

19

Named Entity Recognition

TensorFlow

Lab

20

Large Language Models, Prompt Programming and Few-Shot Tasks

PyTorch

VI

**Other AI Techniques**

21

Genetic Algorithms

Notebook

22

Deep Reinforcement Learning

PyTorch /TensorFlow

Lab

23

Multi-Agent Systems

VII

**AI Ethics**

24

AI Ethics and Responsible AI

Microsoft Learn: Embrace responsible AI principles and practices

VIII

**Extras**

25

Multi-Modal Networks, CLIP and VQGAN

Notebook

Each lesson contains
--------------------

-   Pre-reading material
-   Executable Jupyter Notebooks, which are often specific to the framework (**PyTorch** or **TensorFlow**). The executable notebook also contains a lot of theoretical material, so to understand the topic you need to go through at least one version of the notebook (either PyTorch or TensorFlow).
-   **Labs** available for some topics, which give you an opportunity to try applying the material you have learned to a specific problem.
-   Some sections contain links to **MS Learn** modules that cover related topics.

Getting Started
---------------

### 🎯 New to AI? Start Here!

If you're completely new to AI and want quick, hands-on examples, check out our **Beginner-Friendly Examples**! These include:

-   🌟 **Hello AI World** - Your first AI program (pattern recognition)
-   🧠 **Simple Neural Network** - Build a neural network from scratch
-   🖼️ **Image Classifier** - Classify images with detailed comments
-   💬 **Text Sentiment** - Analyze positive/negative text

These examples are designed to help you understand AI concepts before diving into the full curriculum.

### 📚 Full Curriculum Setup

-   We have created a setup lesson to help you with setting up your development environment. - For Educators, we have created a curricula setup lesson for you too!
-   How to Run the code in a VSCode or a Codespace

Follow these steps:

Fork the Repository: Click on the "Fork" button at the top-right corner of this page.

Clone the Repository: `git clone https://github.com/microsoft/AI-For-Beginners.git`

Don't forget to star (🌟) this repo to find it easier later.

Meet other Learners
-------------------

Join our official Microsoft Foundry Discord server to meet and network with other learners taking this course and get support.

If you have product feedback or questions whilst building visit our Microsoft Foundry Developer Forum

Quizzes
-------

> **A note about quizzes**: All quizzes are contained in the Quiz-app folder in `etc/quiz-app`, or online here. They are linked from within the lessons. The quiz app can be run locally or deployed to Azure; follow the instructions in the `quiz-app` folder. They are gradually being localized.

Help Wanted
-----------

Do you have suggestions or found spelling or code errors? Raise an issue or create a pull request.

Special Thanks
--------------

-   **✍️ Primary Author:** Dmitry Soshnikov, PhD
-   **🔥 Editor:** Jen Looper, PhD
-   **🎨 Sketchnote illustrator:** Tomomi Imura
-   **✅ Quiz Creator:** Lateefah Bello, MLSA
-   **🙏 Core Contributors:** Evgenii Pishchik

Other Curricula
---------------

Our team produces other curricula! Check out:

### LangChain

* * *

### Azure / Edge / MCP / Agents

* * *

### Generative AI Series

* * *

### Core Learning

* * *

### Copilot Series

Getting Help
------------

If you get stuck or have any questions about building AI apps. Join fellow learners and experienced developers in discussions about MCP. It's a supportive community where questions are welcome and knowledge is shared freely.

If you have product feedback or errors while building visit:
