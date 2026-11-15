# Complete Notes: AI, Machine Learning, Deep Learning, Generative AI, LLMs, Transformers & Agentic AI

These notes organize and improve lecture material in simple language, with practical examples and technical corrections. The goal is to understand how all these technologies are connected rather than treating them as completely separate concepts.

> **Learning note:** The diagrams in this README are stored in the `assets/` folder. Keep that folder alongside this README when uploading the project to GitHub.

---

## 1. Artificial Intelligence (AI)

### What is Artificial Intelligence?

**Artificial Intelligence (AI)** is a field of computer science focused on building systems that can perform tasks that normally require human intelligence.

Examples of intelligent tasks:

- Solving complex problems.
- Making decisions.
- Understanding language.
- Recognizing images.
- Planning a route.
- Learning from experience.
- Adapting to changing situations.

### What does "acting intelligently" mean?

Intelligence is not simply finding the answer to a problem. It also involves handling different situations and finding appropriate solutions when circumstances change.

**Example: Google Maps**

Imagine you are travelling from Gurugram to Delhi.

- Initially, Google Maps suggests Route A.
- Suddenly, an accident causes traffic on Route A.
- The system uses updated traffic information to calculate another route.
- It suggests Route B.

The ability to adjust its solution when the situation changes is an example of intelligent behaviour.

### Important point

AI does not always require machine learning or training data.

Some AI systems work using predefined rules, algorithms, logical reasoning, or search strategies.

For example:

- Chess-playing algorithms.
- Backtracking algorithms.
- A* pathfinding algorithm.
- Rule-based expert systems.

These are examples of classical AI approaches.

---

## 2. Classical AI (AI without Machine Learning)

Classical AI uses predefined algorithms, rules, logic, and search strategies to solve problems.

The system does not necessarily learn from a dataset.

### A. Backtracking Algorithm

**Backtracking** is an algorithmic technique that solves problems by exploring possible solutions and going back whenever a choice leads to an invalid path.

Think of it as solving a maze.

1. Start from the entrance.
2. Choose a path.
3. Continue exploring.
4. If you reach a dead end, go backwards.
5. Try another path.
6. Continue until you find the solution.

Real-world applications:

- Sudoku solving.
- N-Queens problem.
- Maze solving.
- Puzzle solving.

Backtracking does not need training data. It follows a search procedure.

### B. A* (A-Star) Algorithm

A* is a pathfinding and search algorithm used to find an efficient path between a starting point and a destination.

It considers:

- The cost already spent travelling.
- The estimated cost remaining to reach the destination.

Its formula is:

\[
f(n)=g(n)+h(n)
\]

Where:

- \(g(n)\): Actual cost from the starting point to the current node.
- \(h(n)\): Estimated cost from the current node to the destination.
- \(f(n)\): Estimated total path cost.

**Example:** A robot needs to travel from Point A to Point B in a building.

A* evaluates possible routes and selects a path based on the cost and estimated remaining distance.

**Important distinction:** A* does not require a machine learning dataset. It does need a representation of the environment, such as a map or graph, and a suitable cost function and heuristic.

### Classical AI vs Machine Learning

| Classical AI | Machine Learning |
|---|---|
| Uses predefined rules or search algorithms | Learns patterns from data |
| Does not necessarily require training data | Requires data or experience to learn |
| Follows programmed strategies | Learns model parameters during training |
| Example: A* algorithm | Example: Linear Regression |

![Classical AI vs Machine Learning](assets/classical-ai-vs-ml.svg)

---

## 3. Machine Learning (ML)

### What is Machine Learning?

**Machine Learning is a subset of AI that allows computers to learn patterns from data and use those patterns to make predictions or decisions without explicitly programming every individual rule.**

In simple language:

Instead of telling a computer every rule, we provide examples and allow the algorithm to learn the patterns.

### Example: Teaching a computer to identify cats and dogs

Imagine you want to build a system that recognizes cats and dogs.

**Traditional programming approach:**

You manually write rules:

- If ears have a particular shape, maybe it is a cat.
- If the nose has a particular shape, maybe it is a dog.
- If certain features are present, classify it accordingly.

This becomes difficult because animals can look very different.

**Machine Learning approach:**

1. Collect thousands of cat and dog images.
2. Label the images as Cat or Dog.
3. Provide the images to an ML algorithm.
4. Train the model.
5. The model learns useful patterns.
6. Give it a new image.
7. It predicts whether the image contains a cat or dog.

### Important ML terminology

| Term | Meaning |
|---|---|
| Dataset | Collection of data |
| Features | Input information |
| Labels | Correct answers |
| Algorithm | Learning procedure |
| Model | Learned mathematical representation |
| Training | Learning patterns from data |
| Evaluation | Checking model performance |
| Inference | Making predictions on new data |

### How does ML work?

![Machine Learning Workflow](assets/machine-learning-workflow.svg)

1. **Data collection:** Collect examples and labels.
2. **Training:** The algorithm learns patterns.
3. **Trained model:** Learned parameters are stored.
4. **Inference:** The model predicts using new input data.

### Does more data always mean a better model?

Not necessarily.

More relevant, diverse, representative, and high-quality data can improve model performance. But noisy, biased, duplicated, or incorrectly labelled data can make a model worse.

---

## 4. Deep Learning (DL)

### What is Deep Learning?

**Deep Learning is a subset of Machine Learning that uses artificial neural networks with multiple layers to learn complex patterns from data.**

It is inspired by the way biological neurons communicate, although artificial neural networks are mathematical models and are not exact copies of the human brain.

### What is an Artificial Neural Network?

An Artificial Neural Network (ANN) consists of interconnected artificial neurons arranged in layers.

Three basic layers:

1. **Input Layer:** Receives input data.
2. **Hidden Layers:** Learn patterns and relationships.
3. **Output Layer:** Produces the final prediction.

![Artificial Neural Network](assets/neural-network.svg)

### Example: Recognizing handwritten digits

Suppose you provide an image of the number 8.

- Input layer receives pixel values.
- Hidden layers learn edges, curves, and shapes.
- Output layer predicts the digit 8.

### Common Deep Learning architectures

| Architecture | Common use |
|---|---|
| ANN / MLP | General structured data |
| CNN | Image processing |
| RNN | Sequential data |
| LSTM | Long-term sequence patterns |
| GAN | Generating synthetic data |
| Autoencoder | Learning compressed representations |
| Transformer | Language, vision, and multimodal tasks |

### ML vs DL

| Machine Learning | Deep Learning |
|---|---|
| Includes many types of algorithms | Uses deep neural networks |
| Often works well with smaller datasets | Often benefits from large datasets |
| May require manual feature engineering | Can learn features automatically |
| Can require less computation | Often requires more computation |
| Example: Decision Tree | Example: CNN |

**Important:** Deep Learning is not only about prediction. Some deep learning architectures can also generate new content.

This brings us to Generative AI.

---

## 5. Generative Artificial Intelligence (GenAI)

### What is Generative AI?

**Generative AI is a branch of AI that focuses on creating new content based on patterns learned from existing data.**

It can generate:

- Text and articles.
- Images and illustrations.
- Music and audio.
- Videos.
- Computer code.
- 3D models.

In simple language:

Traditional predictive models generally answer questions such as *"What is this?"* or *"What will happen?"*

Generative models can answer requests such as *"Create something new based on these instructions."*

### A. Predictive AI vs Generative AI

Consider two different applications.

**Example 1: Image classification**

You provide an image of an animal.

The model returns:

> **Prediction:** "This is a cat."

**Example 2: Image generation**

You provide a text prompt:

> "Generate an image of a white cat sitting on the moon."

The model creates a new image based on the prompt.

> **Generation:** It creates content rather than simply identifying existing content.

| Predictive AI | Generative AI |
|---|---|
| Predicts or classifies | Creates new content |
| Usually produces labels or numerical values | Produces text, images, audio, video, etc. |
| Example: Spam detection | Example: Email generation |
| Example: House price prediction | Example: Image generation |

### B. Can traditional Deep Learning generate content?

Yes! This is an important correction to the lecture notes.

Generative models existed before the recent rise of Generative AI.

#### 1. Generative Adversarial Networks (GANs)

GANs consist of two neural networks:

- **Generator:** Creates synthetic data.
- **Discriminator:** Tries to distinguish real data from generated data.

They compete during training, helping the generator produce increasingly realistic outputs.

![Generative AI model families](assets/generative-ai.svg)

Example: Generating artificial human faces.

#### 2. Variational Autoencoders (VAEs)

VAEs learn a compressed probabilistic representation of data and use it to generate new samples.

Example: Generating variations of handwritten digits.

#### 3. Diffusion Models

Diffusion models learn to generate data by gradually removing noise from an initially noisy sample.

Example: Generating realistic images from text prompts.

### Then what makes modern Generative AI different?

The major change is the scale and generality of modern foundation models.

Modern systems are trained on large and diverse datasets and can support many different tasks through prompts, conditioning, and sometimes fine-tuning.

However, Generative AI is not a completely separate algorithm family, and it is not limited to Transformers.

**Remember:**

- GANs, VAEs and diffusion models are generative deep learning architectures.
- Transformers are another neural network architecture that powers many modern generative systems.
- Generative AI is the broader field that includes these approaches and the applications built using them.

---

## 6. Transformers

### What is a Transformer?

A **Transformer** is a neural network architecture designed to process relationships between elements in a sequence, such as words in a sentence.

It was introduced in the 2017 research paper *Attention Is All You Need*.

Transformers are widely used in modern AI, particularly in language models.

### Why were Transformers introduced?

Earlier sequence models such as RNNs processed sequences step by step.

This could make learning long-range relationships difficult and training less parallelizable.

Transformers introduced the **Attention Mechanism**, allowing the model to determine which parts of the input are important when processing a particular part.

### What is Attention?

Imagine reading this sentence:

> "The animal didn't cross the road because it was tired."

To understand the word "it", you need to connect it to "animal".

Attention helps a model learn relationships between words, even when they are far apart in a sentence.

### What is Self-Attention?

Self-attention allows each token in a sequence to consider other tokens in that same sequence and assign them different importance.

For example:

**Input:** `I love learning Artificial Intelligence.`

The Transformer processes the relationships between the tokens to build contextual representations.

### Important Transformer components

| Component | Purpose |
|---|---|
| Tokenization | Converts text into tokens |
| Embeddings | Represents tokens as vectors |
| Positional information | Helps represent token order |
| Self-attention | Learns relationships between tokens |
| Feed-forward network | Processes token representations |
| Output layer | Produces the required output |

### Why is GPT called GPT?

GPT stands for:

**Generative Pre-trained Transformer**

- **Generative:** Generates content.
- **Pre-trained:** Learns from a large dataset before being adapted to particular tasks.
- **Transformer:** Uses the Transformer architecture.

GPT-style language models typically generate text by predicting the next token based on the preceding context.

**Example:**

Input:

`Artificial Intelligence is`

Possible next token:

`changing`

Then the model continues generating tokens one by one.

### Are all Transformers generative?

No.

Transformers can be designed for different purposes.

| Transformer type | Example | Main purpose |
|---|---|---|
| Encoder-only | BERT | Understanding and representing text |
| Decoder-only | GPT | Generating sequences |
| Encoder-decoder | T5 | Text-to-text tasks |

So, Transformers are an architecture, not a synonym for Generative AI.

---

## 7. Large Language Models (LLMs)

### What is an LLM?

A **Large Language Model (LLM)** is a machine learning model trained on large amounts of text to understand and generate human-like language.

Examples include:

- GPT models.
- Claude models.
- Gemini models.
- Llama models.
- Mistral models.

### How does an LLM work?

Let's say you enter:

> "Explain Artificial Intelligence in simple language."

The process is approximately:

1. The user provides a prompt.
2. The text is converted into tokens.
3. The tokens are converted into numerical representations.
4. The model processes the context.
5. The model predicts the next token.
6. It repeats the process to generate a response.
7. The generated response is returned to the user.

### Are LLMs the whole of Generative AI?

No. This is a very important distinction.

LLMs are one part of Generative AI.

Generative AI includes:

- Large Language Models.
- Image generation models.
- Video generation models.
- Audio generation models.
- Music generation models.
- 3D generation models.
- Multimodal foundation models.

### What is Multimodal AI?

Multimodal AI refers to AI systems that can work with multiple types of information, called modalities.

Examples of modalities:

| Modality | Example |
|---|---|
| Text | Questions and documents |
| Image | Photographs and diagrams |
| Audio | Speech and music |
| Video | Recorded videos |
| Code | Python and Java programs |

For example, you upload a picture of a machine learning diagram and ask:

> "Explain this diagram."

A multimodal model can process the image and generate a text explanation.

**Important:** Multimodal models do not all have the same input and output capabilities. Some accept images and produce text; others can generate images, audio, or other modalities.

---

## 8. Other important concepts within the GenAI ecosystem

RAG and fine-tuning are important, but they are techniques used to improve or customize AI applications, rather than separate neural network architectures.

### A. Prompt Engineering

Prompt engineering means writing clear instructions to guide an AI model towards a useful output.

**Weak prompt:**

> "Explain ML."

**Better prompt:**

> "Explain supervised machine learning in simple language. Include a real-world example, a workflow diagram, and a Python implementation using Scikit-learn."

The quality of the instructions can significantly influence the response.

### B. Fine-Tuning

Fine-tuning means taking an already pre-trained model and training it further on a specialized dataset.

**Example:**

Suppose you have a general-purpose language model.

You want it to become better at answering cybersecurity questions.

You can fine-tune it using a carefully prepared cybersecurity dataset.

Common approaches include:

- Full fine-tuning.
- LoRA (Low-Rank Adaptation).
- QLoRA (Quantized Low-Rank Adaptation).

**Remember:** Fine-tuning adapts a model's learned behaviour. It is not automatically a way to give it access to the latest information.

### C. RAG (Retrieval-Augmented Generation)

RAG allows an LLM to retrieve relevant information from an external knowledge source before generating an answer.

Imagine you have 500 PDF documents containing company policies.

You ask:

> "What is the company's refund policy?"

Instead of relying only on what the LLM learned during pre-training, a RAG application can:

1. Search the company's documents.
2. Retrieve relevant sections.
3. Provide those sections to the LLM.
4. Generate an answer using the retrieved information.

![Retrieval-Augmented Generation workflow](assets/rag-workflow.svg)

### RAG vs Fine-Tuning

| RAG | Fine-Tuning |
|---|---|
| Retrieves external information | Further trains a model |
| Useful for knowledge that changes | Useful for adapting model behaviour |
| Uses document retrieval | Uses training examples |
| Does not necessarily change model weights | Usually changes model weights |

---

## 9. Agentic AI

### What is Agentic AI?

Agentic AI refers to AI systems that can pursue goals by planning, using tools, taking actions, observing results, and adjusting their next steps.

In simple language:

**An LLM can generate an answer. An AI agent can use an LLM along with tools and workflows to work towards completing a task.**

### A. LLM as the Brain

Imagine a human being.

- Brain: Thinks and makes decisions.
- Eyes: Receive visual information.
- Hands: Perform physical actions.
- Mouth: Communicates.
- Legs: Move from one location to another.

The brain coordinates these capabilities.

Similarly, in an AI agent:

| Human | AI system |
|---|---|
| Brain | LLM or reasoning model |
| Eyes | Image, camera or browser input |
| Hands | Computer and software tools |
| Mouth | Text or speech output |
| Memory | Conversation or external memory |
| Decision-making | Model reasoning and agent logic |

The analogy is useful, but remember that an LLM is not literally a human brain. An agent also needs software to manage tools, permissions, execution and feedback.

### B. LLM vs Agentic AI: Practical example

Suppose you give an AI assistant this instruction:

> "Create a Python project and save it on my desktop."

**A basic LLM:**

- Generates the Python code.
- Explains how to save it.
- Returns the code as text.

**An AI agent with computer or file-system tools:**

1. Understands your objective.
2. Plans the required steps.
3. Creates the project folder.
4. Writes the Python files.
5. Saves them to the specified location.
6. Runs tests if permitted.
7. Reports the results.

The difference is the ability to interact with external tools and carry out actions.

### C. What are Tools in Agentic AI?

Tools are external capabilities that an AI system can invoke to perform operations.

| Tool | What an agent can do |
|---|---|
| Browser | Search websites |
| File system | Read and write files |
| Terminal | Execute commands |
| Python | Perform calculations and run code |
| Database | Read or update records |
| Email API | Draft or send emails |
| LinkedIn API/integration | Perform supported account actions |

For example, if you want an agent to publish a LinkedIn post, it needs an authorized integration that supports that action. Merely having an LLM does not give it access to your LinkedIn account.

### D. Agentic AI workflow

![Agentic AI workflow](assets/agent-workflow.svg)

1. **User Goal:** "Research AI trends and prepare a report."
2. **Planning:** Break the goal into smaller tasks.
3. **Tool Selection:** Choose browser, research and document tools.
4. **Execution:** Perform the requested operations.
5. **Observation & Feedback:** Check results and handle errors.

Repeat steps when necessary, then deliver the result.

### E. What is an Agentic AI Harness?

Claude Code, Codex and Antigravity are examples of agentic coding environments or products that coordinate models, tools and execution workflows.

A useful term here is **Agent Harness**.

An agent harness is the surrounding software infrastructure that enables an AI model to operate as an agent.

It may manage:

- Model communication.
- Tool calling.
- Context and memory.
- Task planning.
- File-system access.
- Terminal execution.
- Permissions and approvals.
- Error handling.
- Execution loops.

**Remember:** An LLM is the model; an agent is a goal-oriented system built around a model and its capabilities; a harness provides much of the infrastructure that coordinates the agent's work.

---

## 10. How everything is connected

This is the most important part of the entire lesson. Understand the relationship between these concepts.

```text
Artificial Intelligence (AI)
│
├── Classical AI
│   ├── Rules
│   ├── Search
│   ├── Logic
│   ├── A* Algorithm
│   └── Backtracking
│
└── Machine Learning (ML)
    │
    ├── Traditional Machine Learning
    │   ├── Regression
    │   ├── Decision Trees
    │   └── SVM
    │
    └── Deep Learning (DL)
        │
        ├── Neural Networks
        ├── CNNs
        ├── RNNs / LSTMs
        ├── GANs
        ├── VAEs
        └── Transformers
             │
             └── Many modern Generative AI systems
                  ├── LLMs
                  ├── Image generation
                  ├── Audio generation
                  ├── Video generation
                  └── Multimodal models

Generative AI applications can also use:
├── Prompt Engineering
├── Fine-Tuning
└── RAG

Agentic AI applications can combine:
├── Models (including LLMs)
├── Tools
├── Memory
├── Planning
└── Execution and feedback
```

**Note:** This is a simplified learning map, not a strict hierarchy. Generative AI can use different types of architectures, and agentic systems can also use non-generative models and classical algorithms.

---

## 11. Important corrections to the lecture notes

These distinctions will help you avoid confusion later.

| Original understanding | More accurate understanding |
|---|---|
| AI algorithms do not require data. | Some AI approaches do not require training data, but many AI systems use data. |
| ML algorithms require data. | ML models learn from data or experience; the data may be labelled or unlabelled. |
| More data always makes a better model. | Data quality, diversity and relevance matter as much as quantity. |
| ML and DL are only predictive. | ML and DL can perform prediction, classification, generation and other tasks. |
| Generative AI only uses Transformers. | GenAI includes GANs, VAEs, diffusion models, Transformers and other approaches. |
| All Transformers are generative. | Some Transformers are designed for understanding, classification or other tasks. |
| LLM is the whole of GenAI. | LLMs are one important category within GenAI. |
| An LLM automatically performs external actions. | External actions require tools, integrations, permissions and execution infrastructure. |
| Agentic AI is just an LLM with tools. | Tool use is important, but agents may also involve planning, state, feedback, memory and control loops. |

---

## 12. Real-world examples: Where do we use each technology?

| Technology | Real-world application |
|---|---|
| Classical AI | Finding the shortest path in a maze |
| ML | Predicting house prices |
| DL | Recognizing objects in images |
| Generative AI | Creating images from text |
| Transformers | Processing and generating language |
| LLMs | Answering questions and writing code |
| RAG | Answering questions from company documents |
| Fine-tuning | Adapting a model to a specialized task |
| Agentic AI | Researching, writing, testing and saving a report |

---

## Final takeaway

- **AI** is the broad field of intelligent systems.
- **Classical AI** uses predefined rules, logic and search.
- **ML** learns patterns from data.
- **DL** uses multilayer neural networks.
- **Generative AI** creates new content.
- **Transformers** are an important neural network architecture.
- **LLMs** are models focused on language.
- **RAG** retrieves external information to support generation.
- **Fine-tuning** further trains a pre-trained model for a specialized purpose.
- **Agentic AI** coordinates models, tools and actions to accomplish goals.

> **The big picture:** AI helps systems act intelligently; ML helps them learn from data; DL helps them learn complex representations; GenAI enables them to create; LLMs provide powerful language capabilities; and Agentic AI connects model capabilities with tools and actions.
