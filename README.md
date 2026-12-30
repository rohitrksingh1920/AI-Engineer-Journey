Day 1 -- AI Engineering Journey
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






Day 2 -- AI Engineering Journey

# Artificial vs Biological Neuron and Neural Networks

> Beginner-friendly lecture notes on artificial neurons, perceptrons,
> neural networks, loss functions, forward propagation, backpropagation,
> parameters, and hyperparameters.

------------------------------------------------------------------------

## Table of Contents

1.  [Artificial Neuron vs Biological
    Neuron](#1-artificial-neuron-vs-biological-neuron)
2.  [What Is a Perceptron?](#2-what-is-a-perceptron)
3.  [Components of an Artificial
    Neuron](#3-components-of-an-artificial-neuron)
4.  [Activation Functions](#4-activation-functions)
5.  [Loss Function](#5-loss-function)
6.  [Parameters in a Neural Network](#6-parameters-in-a-neural-network)
7.  [What Is a Neural Network?](#7-what-is-a-neural-network)
8.  [Forward Propagation](#8-forward-propagation-forward-pass)
9.  [Backpropagation and Gradient
    Descent](#9-backpropagation-and-gradient-descent)
10. [Dense Layer](#10-what-is-a-dense-layer)
11. [Epochs](#11-what-are-epochs)
12. [Batch Size](#12-what-is-batch-size)
13. [Parameters vs Hyperparameters](#13-parameters-vs-hyperparameters)
14. [How to Choose
    Hyperparameters](#14-how-do-we-choose-hyperparameters)
15. [Important Formulas](#15-important-formulas)
16. [Quick Revision](#16-quick-revision)

------------------------------------------------------------------------

## 1. Artificial Neuron vs Biological Neuron

### Biological neuron

A biological neuron is a nerve cell in the human brain and nervous
system. It receives information, processes it and communicates with
other neurons.

-   **Dendrites:** Receive signals from other neurons.
-   **Cell body (soma):** Processes incoming information.
-   **Axon:** Carries signals away from the cell body.
-   **Synapse:** Connection through which a signal is passed to another
    neuron.

### Artificial neuron

An artificial neuron is a mathematical model inspired by a biological
neuron. It receives numerical inputs, performs a calculation and
produces an output.

  Biological neuron               Artificial neuron
  ------------------------------- ----------------------------------
  Dendrites                       Inputs
  Synaptic connections            Weights
  Cell body (soma)                Weighted-sum calculation
  Neuron activation/firing        Activation function
  Signal carried along the axon   Output passed to the next neuron

**In simple words:** A biological neuron processes information in the
nervous system, while an artificial neuron processes numerical data in a
computer. This comparison is an analogy; artificial neurons do not work
exactly like real brain cells.

### Diagram: Biological neuron (simplified)

``` mermaid
flowchart LR
    D["Dendrites<br/>Receive signals"] --> S["Cell body (soma)<br/>Processes signals"]
    S --> A["Axon<br/>Carries signal"]
    A --> Y["Synapse<br/>Passes signal onward"]
```

### Diagram: Biological and artificial neuron comparison

``` mermaid
flowchart TB
    subgraph BIO["Biological neuron"]
      D["Dendrites"] --> C["Cell body"] --> AX["Axon"] --> SY["Synapse"]
    end
    subgraph ART["Artificial neuron"]
      I["Inputs"] --> W["Weights and weighted sum"] --> F["Activation function"] --> O["Output"]
      B["Bias"] --> W
    end
```

------------------------------------------------------------------------

## 2. What Is a Perceptron?

A **single artificial neuron is commonly called a perceptron** in
introductory neural-network lessons.

A perceptron: 1. Receives input values. 2. Multiplies each input by its
corresponding weight. 3. Adds a bias. 4. Passes the result through an
activation function. 5. Produces an output.

The perceptron is one of the basic building blocks used to explain
artificial neural networks.

------------------------------------------------------------------------

## 3. Components of an Artificial Neuron

The main components shown in the lecture diagram are:

-   **A --- Inputs**
-   **B --- Weights**
-   **C --- Bias**
-   **D --- Weighted sum**
-   **E --- Activation function**
-   **F --- Output**

### 3.1 Inputs (X)

Inputs are the actual data provided to the neural network.

For example, to estimate a house price, possible input features might
be: - `x1` = area of the house - `x2` = number of bedrooms - `x3` =
location score

If a neuron receives three inputs, it has three corresponding weights.

### 3.2 Weights (W)

Weights determine how strongly each input influences the weighted sum.

For example: - `w1 = 0.5` - `w2 = 0.8` - `w3 = 0.2`

A larger weight magnitude generally means that the corresponding input
has a stronger influence on the weighted sum.

**Important points:** - Weights are commonly initialized with small
random values. - During training, the model adjusts the weights. - The
goal is to learn weight values that help reduce prediction error.

If a neuron has `n` inputs, it has `n` corresponding weights.

### 3.3 Bias (b)

Bias is an additional trainable value added to the weighted sum. It
gives the neuron more flexibility by shifting the value before the
activation function is applied.

**Important points:** - Each neuron generally has one bias. - Bias is
initialized, often to zero or another chosen value depending on the
model. - During training, the bias is updated along with the weights.

### 3.4 Weighted Sum --- First Step

The first step is to multiply each input by its corresponding weight,
add all those products, and then add the bias.

**Formula:**

\[ z = `\sum`{=tex}\_{i=1}\^{n} w_i x_i + b \]

Expanded:

\[ z = (w_1x_1) + (w_2x_2) + `\cdots `{=tex}+ (w_nx_n) + b \]

Where:

-   `xᵢ` = input
-   `wᵢ` = weight for that input
-   `b` = bias
-   `n` = number of inputs
-   `z` = weighted sum

#### Worked example

Suppose:

-   `x1 = 2`, `x2 = 3`
-   `w1 = 0.5`, `w2 = 0.2`
-   `b = 0.1`

Then:

\[ z = (2 `\times 0.5`{=tex}) + (3 `\times 0.2`{=tex}) + 0.1 \]

\[ z = 1 + 0.6 + 0.1 = 1.7 \]

**Weighted sum: `z = 1.7`.**

### Diagram: One artificial neuron / perceptron

``` mermaid
flowchart LR
    X1["Input x1"] --> M1["Multiply by w1"]
    X2["Input x2"] --> M2["Multiply by w2"]
    XN["Input xn"] --> MN["Multiply by wn"]
    M1 --> SUM["Add weighted inputs<br/>and bias"]
    M2 --> SUM
    MN --> SUM
    B["Bias b"] --> SUM
    SUM --> Z["Weighted sum z"]
    Z --> ACT["Activation function φ(z)"]
    ACT --> Y["Output y"]
```

### 3.5 Activation Function --- Second Step

After calculating the weighted sum, the neuron passes it through an
**activation function**.

The activation function transforms the weighted sum into the neuron's
output. Depending on the function, it may produce a binary result, a
value in a range, or another numerical value.

For example, a step activation function can make a binary decision: - If
the value is below the threshold, output `0`. - If the value reaches or
exceeds the threshold, output `1`.

The exact threshold convention should be stated when solving a
particular question.

### 3.6 Output (Y)

The output is the value produced by the activation function. It may be
passed to another neuron or serve as the network's final prediction.

------------------------------------------------------------------------

## 4. Activation Functions

An activation function is applied to the weighted sum `z`.

The lecture illustrates four common activation functions:

### 4.1 Step (Binary) Function

A step function produces either `0` or `1`.

For a threshold of `0.5`, one possible convention is:

\[ `\phi`{=tex}(z) =
```{=tex}
\begin{cases}
0, & z < 0.5 \\
1, & z \geq 0.5
\end{cases}
```
\]

Examples: - `z = 0.3` → output `0` - `z = 0.8` → output `1`

**Use:** Simple binary decisions in introductory perceptron examples.

### 4.2 Sigmoid Function

The sigmoid function maps an input to a value between `0` and `1`.

\[ `\sigma`{=tex}(z) = `\frac{1}{1 + e^{-z}}`{=tex} \]

It is often useful when a probability-like output is needed, especially
in binary classification output layers.

### 4.3 Tanh Function

The hyperbolic tangent function maps an input to a value between `-1`
and `1`.

\[ `\tanh`{=tex}(z) = `\frac{e^z-e^{-z}}{e^z+e^{-z}}`{=tex} \]

Its output can be negative, zero or positive.

### 4.4 ReLU (Rectified Linear Unit)

ReLU returns zero for negative inputs and returns the input itself for
positive inputs.

\[ `\operatorname{ReLU}`{=tex}(z) = `\max`{=tex}(0,z) \]

Examples: - `z = -3` → output `0` - `z = 4` → output `4`

### 4.5 Leaky ReLU

Leaky ReLU is similar to ReLU, but it allows a small negative output
when the input is negative.

\[ f(z) =
```{=tex}
\begin{cases}
z, & z \geq 0 \\
\alpha z, & z < 0
\end{cases}
```
\]

Here, `α` is a small positive constant.

### Activation-function shape guide

The following sketches are conceptual, not exact plots to scale.

``` text
SIGMOID                  TANH
output                   output
 1 |          _____       1 |       ______
   |       __/             |     __/
0.5|______/             0 |____/________ input
   |                    -1|__/
 0 +-------------- input

RELU                     LEAKY RELU
output                   output
   |        /               |        /
   |       /                |       /
 0 +------/---- input      0+------/----- input
   |                       |    /
   |                       |  /
```

**Important:** An activation function does not always simply decide
whether a neuron fires. A step function gives a binary output, while
sigmoid, tanh, ReLU and Leaky ReLU produce numerical outputs according
to their definitions.

------------------------------------------------------------------------

## 5. Loss Function

A **loss function** measures how different a model's prediction is from
the correct answer.

It compares: - **Actual value (`y`)** --- the correct value from the
dataset. - **Predicted value (`ŷ`)** --- the value produced by the
model.

The training objective is to find parameters that make the loss small.

### Mean Squared Error (MSE)

Mean Squared Error is a common loss function for regression tasks.

\[ MSE =
`\frac{1}{n}`{=tex}`\sum`{=tex}\_{i=1}\^{n}(y_i-`\hat{y}`{=tex}\_i)\^2
\]

Where: - `n` = number of observations - `yᵢ` = actual value - `ŷᵢ` =
predicted value

#### Example

Actual value = `10`\
Predicted value = `8`

\[ (10-8)\^2 = 4 \]

The squared error for this one observation is `4`.

For multiple observations, calculate each squared error, add them and
divide by the number of observations.

**Remember:** - Lower loss generally means predictions are closer to
actual values. - Higher loss generally means predictions are further
from actual values. - The model's training process aims to reduce the
loss.

------------------------------------------------------------------------

## 6. Parameters in a Neural Network

**Parameters** are the values a model learns from training data.

The two main types are: 1. Weights 2. Biases

They are initialized before training and updated during training.

### Example: One neuron with three inputs

-   3 inputs
-   3 weights
-   1 bias

Total parameters:

\[ 3 + 1 = `\boxed{4}`{=tex} \]

### Example: A network with 3 input neurons, 5 hidden neurons and 1 output neuron

Assume fully connected layers.

**Input layer → Hidden layer** - Weights: `3 × 5 = 15` - Biases: `5` -
Total: `20`

**Hidden layer → Output layer** - Weights: `5 × 1 = 5` - Biases: `1` -
Total: `6`

**Total parameters:**

\[ 15 + 5 + 5 + 1 = `\boxed{26}`{=tex} \]

### General formula for a Dense layer

\[ `\text{Parameters}`{=tex} = (`\text{input neurons}`{=tex}
`\times `{=tex}`\text{output neurons}`{=tex}) +
`\text{output neurons}`{=tex} \]

The final term represents one bias for each neuron in the output layer.

For a network with several Dense layers, calculate the parameters of
each layer and add them together.

------------------------------------------------------------------------

## 7. What Is a Neural Network?

A neural network is a collection of artificial neurons connected in
layers. It learns patterns and relationships from data.

A basic neural network has three kinds of layers:

### 7.1 Input Layer

-   Receives the actual input data.
-   Passes the data to the next layer.
-   The number of input features determines the input size.

### 7.2 Hidden Layer

-   Performs calculations on incoming information.
-   Contains artificial neurons.
-   Learns patterns and relationships from data.
-   A network can have one or multiple hidden layers.

### 7.3 Output Layer

-   Produces the final prediction or result.
-   Its size and activation function depend on the task.

### Diagram: Basic neural network

``` mermaid
flowchart LR
    subgraph INPUT["Input layer"]
      I1((x1))
      I2((x2))
      I3((x3))
    end
    subgraph HIDDEN["Hidden layer"]
      H1((h1))
      H2((h2))
      H3((h3))
    end
    subgraph OUTPUT["Output layer"]
      O1((y))
    end
    I1 --> H1
    I1 --> H2
    I1 --> H3
    I2 --> H1
    I2 --> H2
    I2 --> H3
    I3 --> H1
    I3 --> H2
    I3 --> H3
    H1 --> O1
    H2 --> O1
    H3 --> O1
```

This is a simplified fully connected network. Each connection has a
weight, and each neuron in the hidden and output layers generally has a
bias.

### Why use more hidden layers?

More hidden layers and neurons can help a network learn more complex
patterns.

However: - More layers and neurons usually mean more parameters. - More
parameters can require more computation and training time. - A larger
network is not automatically better. - A network that is too complex for
the available data may overfit.

The architecture should match the problem and the available data.

------------------------------------------------------------------------

## 8. Forward Propagation (Forward Pass)

**Forward propagation** means passing data from the input layer towards
the output layer.

Direction:

**Input layer → Hidden layer(s) → Output layer**

Steps: 1. Provide input data to the network. 2. Multiply inputs by their
corresponding weights. 3. Add the bias. 4. Calculate the weighted sum.
5. Apply the activation function. 6. Pass the result to the next layer.
7. Generate the final prediction.

This process is called the **forward pass**.

------------------------------------------------------------------------

## 9. Backpropagation and Gradient Descent

After the forward pass, the model compares its prediction with the
actual answer and calculates the loss.

### Backpropagation

Backpropagation calculates gradients that show how the loss changes with
respect to the model's weights and biases.

It works backwards through the network, from the output layer towards
earlier layers.

### Gradient Descent

Gradient Descent is an optimization algorithm that uses gradients to
update weights and biases in a direction intended to reduce the loss.

A simplified update rule is:

\[ w\_{`\text{new}`{=tex}} = w\_{`\text{old}`{=tex}} -
`\eta `{=tex}`\frac{\partial L}{\partial w}`{=tex} \]

Where: - `w` = weight - `L` = loss - `η` (eta) = learning rate - `∂L/∂w`
= gradient of loss with respect to the weight

Biases are updated in a similar way.

### Difference to remember

-   **Forward propagation:** Produces predictions.
-   **Loss function:** Measures prediction error.
-   **Backpropagation:** Calculates gradients.
-   **Gradient Descent:** Uses gradients to update parameters.

### Diagram: Training loop

``` mermaid
flowchart TD
    A["Training batch"] --> B["Forward propagation"]
    B --> C["Predicted output"]
    C --> D["Calculate loss"]
    D --> E["Backpropagation<br/>Calculate gradients"]
    E --> F["Optimizer / Gradient Descent<br/>Update weights and biases"]
    F --> G{"More batches or epochs?"}
    G -- "Yes" --> A
    G -- "No" --> H["Evaluate trained model"]
```

------------------------------------------------------------------------

## 10. What Is a Dense Layer?

A **Dense layer** is a fully connected neural-network layer.

Every neuron in a Dense layer is connected to every neuron in the
previous layer.

Example: - Previous layer has 3 neurons. - New Dense layer has 5
neurons. - Each of the 3 previous neurons connects to all 5 new neurons.

Number of connections:

\[ 3 `\times 5`{=tex} = 15 \]

The Dense layer also has one bias per neuron, assuming bias is enabled.

------------------------------------------------------------------------

## 11. What Are Epochs?

An **epoch** means one complete pass of the entire training dataset
through the model.

Example:

Suppose the training dataset contains `1,000` records.

-   1 epoch = the model processes all 1,000 records once.
-   10 epochs = the model processes the complete dataset 10 times.

Important points: - Too few epochs may cause underfitting. - Too many
epochs may cause overfitting. - The appropriate number depends on the
dataset and model.

------------------------------------------------------------------------

## 12. What Is Batch Size?

**Batch size** is the number of training samples processed together
before the model performs an update to its parameters.

Example:

-   Total training samples = `1,000`
-   Batch size = `100`

Number of batches per epoch:

\[ `\frac{1000}{100}`{=tex} = 10 \]

The model processes 100 samples in a batch, calculates gradients and
updates parameters. It repeats this for all 10 batches.

Therefore, one epoch contains 10 batches in this example.

**Remember:** - Batch size = number of samples in one batch. - Epoch =
one complete pass through the training dataset.

If the dataset size is not exactly divisible by the batch size, the
final batch may contain fewer samples unless the training setup drops
it.

------------------------------------------------------------------------

## 13. Parameters vs Hyperparameters

This is an important distinction in neural networks.

### Parameters

Parameters are values learned and updated automatically by the model
during training.

Examples: - Weights - Biases

### Hyperparameters

Hyperparameters are settings chosen by the person designing or training
the model. They control the model architecture or the training process.

Examples: 1. Batch size 2. Number of epochs 3. Number of hidden layers
4. Number of neurons in each layer 5. Activation function 6. Learning
rate

### Comparison table

  -----------------------------------------------------------------------
  Parameters                          Hyperparameters
  ----------------------------------- -----------------------------------
  Learned by the model                Selected or configured by us

  Updated during training             Set before or adjusted between
                                      training runs

  Weights                             Batch size

  Biases                              Number of epochs

                                      Number of hidden layers

                                      Number of neurons per layer

                                      Learning rate

                                      Activation function
  -----------------------------------------------------------------------

**Easy way to remember:**

-   **Parameters = What the model learns.**
-   **Hyperparameters = How we configure the model to learn.**

------------------------------------------------------------------------

## 14. How Do We Choose Hyperparameters?

We experiment with different hyperparameter settings and compare the
results.

For example: - Try different batch sizes. - Try different numbers of
epochs. - Try different numbers of hidden layers. - Try different
numbers of neurons. - Try different activation functions. - Try
different learning rates.

The aim is to find a configuration that gives good performance without
unnecessary training time.

Use validation data to compare configurations. Do not rely only on
training accuracy, because a model can perform well on training data but
poorly on unseen data.

------------------------------------------------------------------------

## 15. Important Formulas

### 1. Weighted sum

\[ z = `\sum`{=tex}\_{i=1}\^{n} w_i x_i + b \]

### 2. Mean Squared Error

\[ MSE =
`\frac{1}{n}`{=tex}`\sum`{=tex}\_{i=1}\^{n}(y_i-`\hat{y}`{=tex}\_i)\^2
\]

### 3. ReLU

\[ f(z) = `\max`{=tex}(0,z) \]

### 4. Sigmoid

\[ `\sigma`{=tex}(z) = `\frac{1}{1+e^{-z}}`{=tex} \]

### 5. Dense layer parameter count

\[ `\text{Parameters}`{=tex} = (`\text{input neurons}`{=tex}
`\times `{=tex}`\text{output neurons}`{=tex}) +
`\text{output neurons}`{=tex} \]

### 6. Number of batches per epoch

When the final smaller batch is retained:

\[ `\text{Batches per epoch}`{=tex} =
`\left`{=tex}`\lceil `{=tex}`\frac{\text{training samples}}{\text{batch size}}`{=tex}
`\right`{=tex}`\rceil`{=tex} \]

------------------------------------------------------------------------

## 16. Quick Revision

  -----------------------------------------------------------------------
  Term                                Meaning in simple words
  ----------------------------------- -----------------------------------
  Biological neuron                   A nerve cell that receives and
                                      sends signals

  Artificial neuron                   A mathematical unit that processes
                                      numerical inputs

  Perceptron                          A basic single artificial neuron

  Input                               Actual data provided to the model

  Weight                              A value that controls an input's
                                      influence

  Bias                                An additional trainable value added
                                      to the weighted sum

  Weighted sum                        Sum of input-weight products plus
                                      bias

  Activation function                 Transforms the weighted sum into an
                                      output

  Output                              Result produced by a neuron or
                                      network

  Loss function                       Measures prediction error

  MSE                                 Average of squared prediction
                                      errors

  Parameter                           A weight or bias learned by the
                                      model

  Neural network                      Connected artificial neurons
                                      arranged in layers

  Input layer                         Receives input features

  Hidden layer                        Learns patterns from the data

  Output layer                        Produces the prediction

  Forward pass                        Moves data from input towards
                                      output

  Backpropagation                     Calculates gradients of the loss

  Gradient Descent                    Uses gradients to update parameters

  Dense layer                         A fully connected layer

  Epoch                               One complete pass through the
                                      training dataset

  Batch size                          Number of samples processed
                                      together

  Hyperparameter                      A setting chosen to configure the
                                      model or training
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## Complete Learning Flow

``` mermaid
flowchart TD
    A["Input data"] --> B["Artificial neuron / perceptron"]
    B --> C["Weighted sum: z = Σ(wᵢxᵢ) + b"]
    C --> D["Activation function"]
    D --> E["Prediction"]
    E --> F["Calculate loss"]
    F --> G["Backpropagation"]
    G --> H["Gradient Descent updates weights and biases"]
    H --> I["Repeat across batches and epochs"]
    I --> J["Trained model"]
```

## Final Takeaway

A neural network learns by repeatedly performing two main operations:

1.  **Forward pass:** Data moves through the network and the model
    produces a prediction.
2.  **Backward pass:** The model calculates gradients and updates
    weights and biases to reduce the loss.

This process repeats across batches and epochs so that the model can
learn useful patterns from the training data.

------------------------------------------------------------------------

*These notes are based on the lecture material and diagrams, rewritten
in beginner-friendly language for learning and revision.*





# Day 3 -- AI Engineering Journey

## Tokenization, Embeddings, NLP, RNNs, CNNs, Transformers and RAG

> **Day 3 learning notes · AI Engineering · Interview preparation**
>
> Computers and language models do not directly process human language
> as humans do. Text is represented numerically, processed by a model,
> and converted back into readable language.

## Contents

1.  LLM text-processing pipeline
2.  Tokenization and tokenizer types
3.  BPE, WordPiece, Unigram and SentencePiece
4.  Special tokens and token IDs
5.  Embeddings and vectors
6.  Word2Vec and GloVe
7.  Sentence embeddings and similarity
8.  NLP and NLTK
9.  RAG and query rewriting
10. RNN, LSTM and GRU
11. CNN and its layers
12. Transformers
13. Hallucinations
14. Revision glossary
15. Interview questions and answers

------------------------------------------------------------------------

## 1. How an LLM processes text

A computer needs numerical input. A language model therefore uses a
tokenizer to turn text into token IDs, then an embedding layer maps
those IDs to vectors. The model processes the representations and
generates output token IDs, which are converted back into text.

``` mermaid
flowchart TD
 A["User text"] --> B["Tokenizer"]
 B --> C["Tokens"]
 C --> D["Token IDs"]
 D --> E["Embedding layer"]
 E --> F["Transformer"]
 F --> G["Output token IDs"]
 G --> H["Detokenizer"]
 H --> I["Readable response"]
```

This is a simplified view. Real models may also use positional
information, attention masks, many Transformer blocks, decoding
strategies and model-specific control tokens.

## 2. Tokenization

### What is a tokenizer?

A **tokenizer** breaks text into smaller units called **tokens** and
maps those tokens to numerical IDs.

Illustrative example:

``` text
Input: I love Artificial Intelligence.

Possible tokens:
["I", " love", " Artificial", " Intelligence", "."]

Possible token IDs:
[40, 3021, 11542, 9876, 13]
```

These IDs are examples only. Actual token boundaries and IDs depend on
the tokenizer.

### Why not use one word = one token?

A word-level tokenizer sounds simple, but it can cause problems:

1.  **Huge vocabulary:** There are many words, names, technical terms
    and new expressions.
2.  **Unknown words:** A fixed vocabulary may not contain a word
    encountered later.
3.  **Word variations:** `play`, `playing`, `played` and `player` share
    parts.
4.  **Rare words:** Names and specialist terminology may occur
    infrequently.
5.  **Multilingual text:** Supporting many languages with whole-word
    entries can make the vocabulary very large.

Subword tokenization lets common words be represented as one token and
less common words as smaller reusable pieces. Byte-level methods can
represent arbitrary text without needing every word in the vocabulary.

### Types of tokenizers

  Type                   How it works
  ---------------------- ------------------------------------------
  Word tokenizer         Splits text into words.
  Character tokenizer    Splits text into characters.
  Sentence tokenizer     Splits paragraphs into sentences.
  Subword tokenizer      Splits words into reusable word pieces.
  Byte-level tokenizer   Uses byte-level units to represent text.

### Common algorithms and tokenizer systems

-   **BPE (Byte Pair Encoding):** Repeatedly merges frequently occurring
    adjacent symbols or token pieces.
-   **WordPiece:** A subword approach used by models such as BERT.
-   **Unigram Language Model:** Uses a probabilistic vocabulary model to
    select useful subword units.
-   **SentencePiece:** A tokenizer framework that supports algorithms
    such as BPE and Unigram. It can work directly with raw text without
    requiring conventional word pre-tokenization.

Different LLMs may use different tokenizer algorithms, vocabularies and
IDs.

### Important correction: token ID and rarity

A higher token ID does **not** generally mean a word is rarer, more
important or more meaningful. A token ID is an index in a vocabulary.
Its numeric value has no universal semantic or frequency meaning.

## 3. Byte Pair Encoding (BPE)

BPE is a subword tokenization algorithm. In a simplified explanation, it
starts with smaller units and repeatedly merges frequently occurring
adjacent pairs to create larger token pieces.

Example corpus:

``` text
low
lower
lowest
new
newer
```

A simplified character-level starting point:

``` text
l o w
l o w e r
l o w e s t
n e w
n e w e r
```

Frequent adjacent pairs can be merged:

``` text
l + o  → lo
lo + w → low
```

Actual BPE training counts adjacent pairs across the corpus and
repeatedly merges the most frequent pair according to its rules. This is
a conceptual illustration, not a complete BPE run.

### Why is BPE useful?

-   Common words and word parts can become single tokens.
-   Rare words can be represented using smaller known pieces.
-   It avoids needing a separate vocabulary entry for every possible
    word.
-   It handles new word combinations more flexibly than a fixed
    word-level vocabulary.

### BPE interview answer

**BPE is a subword tokenization algorithm that builds a vocabulary by
repeatedly merging frequently occurring adjacent symbol pairs. It
represents common words and word parts efficiently, while rare words can
be split into smaller known pieces.**

## 4. Special tokens and token IDs

Special tokens represent boundaries, structure or control information.

  -----------------------------------------------------------------------
  Token                               Common purpose
  ----------------------------------- -----------------------------------
  BOS                                 Beginning of sequence

  EOS                                 End of sequence

  PAD                                 Padding shorter sequences

  UNK                                 Unknown token in tokenizers that
                                      use one

  SEP                                 Separates sequences or segments

  MASK                                Represents a masked position in
                                      masked-language training

  Role/message markers                Identify system, user or assistant
                                      messages in chat formats

  Tool/control markers                Represent tool calls or structured
                                      control flow
  -----------------------------------------------------------------------

Not every model uses every token above. Special-token spellings and IDs
are model- and tokenizer-specific. There is no single universal set of
special-token IDs shared identically by all LLMs.

## 5. Embeddings and vectors

### What is a vector?

A **vector** is an ordered array of numbers.

``` python
vector = [0.2, 0.5, 0.8, 0.1]
```

### What is an embedding?

An **embedding** is a learned numerical representation of an item such
as a token, word, sentence or image. It is commonly represented as a
vector.

Illustrative vectors:

``` python
king  = [0.25, 0.81, 0.34, 0.92]
queen = [0.27, 0.79, 0.36, 0.89]
apple = [0.91, 0.12, 0.65, 0.23]
```

These values are invented for explanation, not real embeddings.

Think of embeddings as a map:

-   Similar items may live near each other in embedding space.
-   Less related items may be farther apart.
-   Patterns in vector relationships can capture semantic relationships.

Similarity is often measured using cosine similarity, although the
usefulness of a distance depends on the embedding model and task.

### Token ID vs embedding

  -----------------------------------------------------------------------
  Token ID                            Embedding
  ----------------------------------- -----------------------------------
  Integer vocabulary identifier       Vector of learned numerical values

  Identifies a token                  Represents learned features

  Magnitude has no semantic meaning   Geometry can encode learned
                                      relationships

  Example: `1234`                     Example: `[0.2, 0.7, 0.1, ...]`
  -----------------------------------------------------------------------

The embedding layer maps token IDs to learned vectors. Transformer
layers then contextualize these representations.

## 6. Word2Vec and GloVe

Word2Vec and GloVe are two influential traditional word-embedding
approaches.

### Word2Vec

Word2Vec learns word vectors from the contexts in which words appear.

-   **CBOW (Continuous Bag of Words):** Predicts a target word from
    surrounding context words.
-   **Skip-gram:** Predicts surrounding context words from a target
    word.

``` mermaid
flowchart TD
 A["Context words"] --> B["CBOW"]
 B --> C["Predict target word"]
 D["Target word"] --> E["Skip-gram"]
 E --> F["Predict surrounding context words"]
```

Words appearing in similar contexts can learn similar vectors.

### GloVe

GloVe means **Global Vectors for Word Representation**. It learns word
vectors using global word co-occurrence statistics from a text corpus.

### Word2Vec vs GloVe

  -----------------------------------------------------------------------
  Word2Vec                            GloVe
  ----------------------------------- -----------------------------------
  Predictive approach                 Co-occurrence-based objective

  Learns from context-prediction      Uses global co-occurrence
  tasks                               statistics

  CBOW and Skip-gram                  Learns from a co-occurrence matrix

  Produces static word embeddings     Produces static word embeddings
  -----------------------------------------------------------------------

Traditional Word2Vec and GloVe generally give a word one vector
regardless of its use in a particular sentence. Contextual language
models can represent the same word differently depending on context.

## 7. Sentence embeddings and similarity

A sentence-embedding model converts a sentence or passage into a vector.

Example:

``` text
1. "I love machine learning."
2. "I enjoy studying AI."
3. "I like eating pizza."
```

A sentence-embedding model generates a vector for each sentence. The
first two may have higher semantic similarity than the first and third.

Cosine similarity compares the angle between two vectors:

\[ `\operatorname{cosine\ similarity}`{=tex}(A,B) =
`\frac{A \cdot B}{\|A\|\|B\|}`{=tex} \]

A value closer to 1 generally indicates greater directional similarity.
Sentence embeddings are used in semantic search, clustering,
recommendations and RAG retrieval.

## 8. NLP and NLTK

### NLP

**NLP (Natural Language Processing)** is a field of AI focused on
processing, analyzing, understanding and generating human language.

Examples: chatbots, translation, sentiment analysis, summarization,
named entity recognition, text classification and question answering.

### NLTK

**NLTK** means Natural Language Toolkit. It is a Python library for
traditional NLP tasks, including:

-   Tokenization
-   Stopword handling
-   Stemming
-   Lemmatization
-   Part-of-speech tagging
-   Corpus and text processing

Example:

``` python
import nltk
from nltk.tokenize import word_tokenize

text = "I am learning Artificial Intelligence."
tokens = word_tokenize(text)

print(tokens)
```

Possible output:

``` text
['I', 'am', 'learning', 'Artificial', 'Intelligence', '.']
```

Depending on the NLTK version and setup, the required tokenizer data
resource may need to be downloaded first. NLTK is useful for traditional
NLP; modern LLMs generally use dedicated tokenizers designed for their
model vocabularies.

## 9. RAG and query rewriting

### What is RAG?

**RAG** stands for Retrieval-Augmented Generation. It combines
information retrieval with text generation. Relevant external
information is retrieved and provided to an LLM as context.

``` mermaid
flowchart TD
 subgraph Indexing["Document indexing"]
  A["Documents"] --> B["Split into chunks"]
  B --> C["Embedding model"]
  C --> D["Vector database"]
 end
 subgraph Answering["Question answering"]
  E["User question"] --> F["Query embedding"]
  F --> G["Similarity search"]
  D --> G
  G --> H["Relevant chunks"]
  E --> I["Question + context"]
  H --> I
  I --> J["LLM"]
  J --> K["Answer"]
 end
```

Typical workflow:

1.  Documents are split into chunks.
2.  Each chunk is converted into an embedding.
3.  Embeddings and their text are stored in a vector database or
    retrieval index.
4.  The user's query is embedded using a compatible embedding model.
5.  Relevant chunks are retrieved using similarity search or a hybrid
    retrieval method.
6.  Retrieved information is passed to the LLM with the question.
7.  The LLM generates an answer using the supplied context.

RAG commonly uses text-embedding models for document chunks and queries.
A chunk can be a sentence, several sentences or another suitable
passage; it does not have to be exactly one sentence.

### Query rewriting

Query rewriting reformulates a user's question to make it clearer or
more suitable for retrieval.

``` text
Original:
"What about its advantages?"

Rewritten:
"What are the advantages of Retrieval-Augmented Generation?"
```

The rewrite makes the subject explicit, assuming the previous
conversation established that the topic was RAG.

Why use query rewriting?

-   Resolve unclear references such as "it" or "that".
-   Add relevant context from previous conversation.
-   Clarify search intent.
-   Reformulate a query to improve retrieval.
-   Generate alternative query formulations when useful.

Query rewriting can improve retrieval, but it does not guarantee correct
retrieval or a correct answer.

## 10. RNN, LSTM and GRU

### RNN (Recurrent Neural Network)

RNNs are neural networks designed for sequential data, where order
matters. Examples include text, speech and time series.

An RNN processes input step by step and carries a hidden state from one
step to the next.

``` mermaid
flowchart LR
 X1["Input: I"] --> H1["Hidden state 1"]
 H1 --> H2["Hidden state 2"]
 X2["Input: love"] --> H2
 H2 --> H3["Hidden state 3"]
 X3["Input: AI"] --> H3
```

At each step, the RNN combines the current input with the previous
hidden state to calculate a new hidden state.

**Limitation:** Basic RNNs can struggle to learn long-range dependencies
because gradients may vanish or explode during training. Information
from early in a long sequence can become difficult to preserve.

### LSTM (Long Short-Term Memory)

LSTM is a recurrent architecture designed to learn long-term
dependencies more effectively than a basic RNN. It maintains a cell
state and uses three main gates:

1.  **Forget gate:** Controls what information from the previous cell
    state should be discarded.
2.  **Input gate:** Controls what new information should be stored.
3.  **Output gate:** Controls what information is used to produce the
    hidden state.

``` mermaid
flowchart TD
 A["Previous cell state"] --> B["Forget gate"]
 C["Current input + previous hidden state"] --> B
 C --> D["Input gate"]
 C --> E["Candidate information"]
 B --> F["Updated cell state"]
 D --> F
 E --> F
 F --> G["Output gate"]
 C --> G
 G --> H["New hidden state"]
```

Think of LSTM as a memory system that learns what to retain, update and
expose while processing a sequence.

### GRU (Gated Recurrent Unit)

GRU is another gated recurrent architecture. It has two main gates:

1.  **Update gate:** Controls how much past information is retained and
    how much new information is incorporated.
2.  **Reset gate:** Controls how much previous information is used when
    forming new candidate information.

``` mermaid
flowchart TD
 A["Previous hidden state"] --> B["Reset gate"]
 C["Current input"] --> B
 A --> D["Update gate"]
 C --> D
 B --> E["Candidate hidden state"]
 C --> E
 D --> F["Combine old and candidate state"]
 A --> F
 E --> F
 F --> G["New hidden state"]
```

### RNN vs LSTM vs GRU

  -----------------------------------------------------------------------
  Feature           Basic RNN         LSTM              GRU
  ----------------- ----------------- ----------------- -----------------
  Memory            Hidden state      Hidden and cell   Hidden state
                                      state             

  Gates             No gating         Forget, input,    Reset, update
                    mechanism         output            

  Long dependencies Can struggle      Designed to       Designed to
                                      handle them       handle them
                                      better            better

  Architecture      Simplest          More complex      Generally simpler
                                                        than LSTM

  Computation       Depends on        Often more gate   Often fewer gate
                    implementation    computations      computations
  -----------------------------------------------------------------------

Neither LSTM nor GRU is always better. Performance depends on the
dataset, task, model size and training setup.

## 11. CNN and its layers

### CNN (Convolutional Neural Network)

CNNs are commonly used for image data and computer vision tasks, such as
image classification, object detection, face recognition and medical
image analysis.

``` mermaid
flowchart TD
 A["Input image"] --> B["Conv2D"]
 B --> C["ReLU activation"]
 C --> D["Pooling"]
 D --> E["More convolution / activation / pooling"]
 E --> F["Flatten"]
 F --> G["Dense layer"]
 G --> H["Prediction"]
```

### Conv2D

A Conv2D layer applies learnable filters (kernels) across a
two-dimensional input such as an image. A filter moves across the image
and responds to local patterns. Early layers may learn edges; deeper
layers may learn more complex features.

### ReLU

ReLU means Rectified Linear Unit. It is an activation function:

\[ `\operatorname{ReLU}`{=tex}(x)=`\max`{=tex}(0,x) \]

Example:

``` text
Input:  [-2, -1, 0, 3, 5]
Output: [ 0,  0, 0, 3, 5]
```

It changes negative values to zero and leaves positive values unchanged.
It introduces non-linearity into the network.

### Pooling

Pooling reduces the spatial dimensions of a feature map. It can reduce
computation and make representations less sensitive to small changes in
feature location.

**Max Pooling** selects the maximum value in a local region:

``` text
1  3
2  5    →    5
```

**Average Pooling** calculates the average:

``` text
1  3
2  5    →    2.75
```

**Min Pooling** selects the minimum:

``` text
1  3
2  5    →    1
```

Max pooling and average pooling are common. Min pooling exists but is
less commonly used in conventional CNN architectures.

### Padding

Padding adds values, usually zeros, around an input's border before
convolution.

Why use it?

-   Control output spatial dimensions.
-   Preserve information near image boundaries.
-   Prevent feature maps from shrinking too quickly.

Common options:

-   **Valid:** No padding is added.
-   **Same:** Padding is chosen to preserve spatial dimensions for the
    relevant stride and operation.

### Flatten layer

Flatten converts a multidimensional feature map into a one-dimensional
vector for Dense layers.

``` text
Feature map:     Flatten:
1  2             [1, 2, 3, 4]
3  4
```

### Feature vector

A feature vector is an array of numerical values representing
characteristics of an input. In a CNN, convolution layers learn image
features such as edges, textures and shapes. The resulting features can
be passed to dense layers for prediction.

## 12. Transformers

Transformers are a neural-network architecture introduced in the 2017
paper **"Attention Is All You Need."** They are the foundation of many
modern language models, including GPT-style models, BERT and T5, though
these models use different Transformer configurations.

### Why Transformers?

RNNs process sequence elements step by step. This recurrent dependency
can make parallel training difficult and long-range relationships
challenging to learn.

Transformers use **attention**, especially self-attention, to model
relationships between tokens. During training, positions can be
processed in parallel, subject to the architecture and hardware.

### Self-attention

Self-attention lets a token representation incorporate information from
other tokens in the same sequence. It uses:

-   **Query (Q):** Represents what a token is looking for.
-   **Key (K):** Represents what a token offers for matching.
-   **Value (V):** Represents information that can be combined.

Simple analogy:

-   Query: "What information am I looking for?"
-   Key: "What information does each token offer?"
-   Value: "What information can each token contribute?"

The model compares queries and keys to calculate attention weights, then
combines values using those weights.

Scaled dot-product attention:

\[ `\operatorname{Attention}`{=tex}(Q,K,V) =
`\operatorname{softmax}`{=tex}`\left`{=tex}(`\frac{QK^T}{\sqrt{d_k}}`{=tex}`\right`{=tex})V
\]

Example:

``` text
"The animal didn't cross the road because it was tired."
```

A model can learn that "it" is associated with "the animal" in this
context. Self-attention helps connect tokens that may be separated in a
sequence.

### Transformer building blocks

A typical Transformer can contain:

-   Token embeddings
-   Positional information or positional encodings
-   Multi-head self-attention
-   Feed-forward neural networks
-   Residual connections
-   Layer normalization

Encoder-decoder Transformers contain encoder and decoder stacks.
GPT-style models are generally decoder-only, while BERT is encoder-only.

``` mermaid
flowchart TD
 A["Input tokens"] --> B["Token embeddings"]
 B --> C["Add positional information"]
 C --> D["Multi-head self-attention"]
 D --> E["Add & normalize"]
 E --> F["Feed-forward network"]
 F --> G["Add & normalize"]
 G --> H["Stack Transformer blocks"]
 H --> I["Output representations"]
 I --> J["Prediction / next-token scores"]
```

### Multi-head attention

Instead of one attention operation, multi-head attention uses several
attention heads. Different heads can learn to focus on different
relationships or representation patterns.

### Transformer limitations

Transformers do not have unlimited context. They have context-window
limits, and standard full self-attention can become computationally
expensive as sequence length grows. Modern systems use optimizations and
attention variants to address these limitations.

## 13. RNNs vs Transformers

  -----------------------------------------------------------------------
  Feature                 RNN / LSTM / GRU        Transformer
  ----------------------- ----------------------- -----------------------
  Processing              Recurrent, step by step Attention-based;
                                                  positions can be
                                                  processed in parallel
                                                  during training

  Main mechanism          Hidden state passed     Self-attention and
                          through sequence        feed-forward blocks

  Long-range              Can be difficult to     Can attend directly
  relationships           preserve                across positions within
                                                  context

  Parallel training       Limited by recurrence   More parallelizable

  Common uses             Time series, sequential Modern NLP, LLMs and
                          tasks, speech and older multimodal models
                          NLP systems             
  -----------------------------------------------------------------------

Example sentence:

``` text
"Rohit is learning AI because he loves technology."
```

-   **RNN:** Processes words sequentially and passes information through
    its hidden state.
-   **LSTM:** Uses gates and a cell state to control what information is
    retained.
-   **GRU:** Uses reset and update gates with a simpler gated structure.
-   **Transformer:** Uses self-attention to learn relationships among
    tokens across the sequence.

Transformers are not universally better for every problem. RNN-family
models can still be useful for some streaming, compact or time-series
applications. Transformers have become especially influential in modern
LLMs because they model context and support parallel training.

## 14. LLM hallucinations

### What is hallucination?

An LLM hallucination occurs when a model generates information that is
incorrect, fabricated or unsupported, while presenting it as if it were
true.

### Can we reduce the hallucination rate of an LLM to zero?

**Interview answer: No. We cannot guarantee zero hallucinations in a
general-purpose LLM.**

Reasons:

-   LLMs generate outputs from learned patterns and probabilities.
-   Training data may be incomplete, outdated or incorrect.
-   The model may misunderstand the question.
-   Retrieved documents may contain errors or may not support the
    answer.
-   The model can produce unsupported statements even when the response
    sounds confident.

The exact behaviour depends on the model, task, evaluation method and
deployment setup. It is more accurate to say zero hallucination cannot
be guaranteed than to claim every model must hallucinate on every task.

### How can hallucinations be reduced?

1.  **RAG:** Supply relevant external information as context.
2.  **Prompt engineering:** Ask the model to use evidence and
    acknowledge uncertainty.
3.  **Grounding:** Restrict answers to trusted sources where possible.
4.  **Fine-tuning:** Improve behaviour for a specific domain or task.
5.  **Citations:** Require evidence and references for factual claims.
6.  **Verification:** Check important outputs against reliable sources
    or tools.
7.  **Abstention:** Allow the model to say it does not know when
    evidence is insufficient.

These methods reduce risk but do not guarantee that every generated
answer will be correct.

## 15. End-to-end diagrams

### LLM pipeline

``` mermaid
flowchart TD
 A["Raw text"] --> B["Tokenizer"]
 B --> C["Token pieces"]
 C --> D["Token IDs"]
 D --> E["Embedding lookup"]
 E --> F["Contextual Transformer layers"]
 F --> G["Logits / next-token scores"]
 G --> H["Decoding"]
 H --> I["Generated token IDs"]
 I --> J["Detokenization"]
 J --> K["Readable response"]
```

### RAG pipeline

``` mermaid
flowchart TD
 subgraph Indexing["Document indexing"]
  A["Documents"] --> B["Chunking"]
  B --> C["Embedding model"]
  C --> D["Vector index / database"]
 end
 subgraph Query["Question answering"]
  E["User question"] --> F["Optional query rewriting"]
  F --> G["Query embedding"]
  G --> H["Retriever"]
  D --> H
  H --> I["Relevant chunks"]
  E --> J["Question + context"]
  I --> J
  J --> K["LLM"]
  K --> L["Answer"]
 end
```

### CNN pipeline

``` mermaid
flowchart TD
 A["Image"] --> B["Conv2D"]
 B --> C["ReLU"]
 C --> D["MaxPool / AveragePool"]
 D --> E["Convolution blocks"]
 E --> F["Flatten"]
 F --> G["Dense layers"]
 G --> H["Prediction"]
```

### RNN-family overview

``` mermaid
flowchart TD
 A["Sequential data"] --> B["Recurrent neural networks"]
 B --> C["Basic RNN"]
 B --> D["LSTM"]
 B --> E["GRU"]
 C --> F["Hidden state"]
 D --> G["Cell state + forget, input and output gates"]
 E --> H["Hidden state + reset and update gates"]
```

## 16. Quick revision glossary

  -----------------------------------------------------------------------
  Term                                Simple meaning
  ----------------------------------- -----------------------------------
  Tokenizer                           Breaks text into tokens and maps
                                      them to IDs.

  Token                               A piece of text used by a model
                                      tokenizer.

  Token ID                            Integer identifier for a token in a
                                      vocabulary.

  Word tokenizer                      Splits text into words.

  Character tokenizer                 Splits text into characters.

  Subword tokenizer                   Splits words into reusable smaller
                                      pieces.

  Byte-level tokenizer                Uses byte-level units to represent
                                      text.

  BPE                                 Repeatedly merges frequent adjacent
                                      symbol pairs.

  WordPiece                           Subword algorithm used by models
                                      such as BERT.

  Unigram                             Probabilistic subword tokenization
                                      approach.

  SentencePiece                       Tokenizer framework supporting BPE
                                      and Unigram.

  Special token                       Token used for boundaries, roles,
                                      padding or control.

  Embedding                           Learned numerical representation of
                                      an item.

  Vector                              Ordered array of numbers.

  Word2Vec                            Learns word embeddings using
                                      context-prediction tasks.

  CBOW                                Predicts a word from surrounding
                                      context.

  Skip-gram                           Predicts surrounding words from a
                                      target word.

  GloVe                               Learns word vectors from global
                                      co-occurrence statistics.

  Sentence embedding                  Vector representation of a sentence
                                      or passage.

  Cosine similarity                   Measures directional similarity
                                      between vectors.

  NLP                                 Natural Language Processing.

  NLTK                                Python toolkit for traditional NLP.

  RAG                                 Retrieval-Augmented Generation.

  Query rewriting                     Reformulates a query to improve
                                      retrieval.

  RNN                                 Recurrent neural network for
                                      sequential data.

  LSTM                                Gated RNN with a cell state and
                                      three main gates.

  GRU                                 Gated RNN with reset and update
                                      gates.

  CNN                                 Convolutional neural network,
                                      commonly used for images.

  Conv2D                              Applies learnable 2D convolution
                                      filters.

  ReLU                                Activation that outputs max(0, x).

  Pooling                             Reduces spatial dimensions of
                                      feature maps.

  MaxPool                             Selects the maximum value in a
                                      region.

  AveragePool                         Averages values in a region.

  MinPool                             Selects the minimum value in a
                                      region.

  Padding                             Adds values around input
                                      boundaries.

  Flatten                             Converts multidimensional data into
                                      a 1D vector.

  Feature vector                      Numerical representation of input
                                      features.

  Transformer                         Attention-based neural-network
                                      architecture.

  Self-attention                      Lets token representations
                                      incorporate information from other
                                      tokens.

  Query (Q)                           Attention representation used to
                                      seek relevant information.

  Key (K)                             Attention representation used for
                                      matching.

  Value (V)                           Information combined using
                                      attention weights.

  Hallucination                       Incorrect or unsupported generated
                                      information.
  -----------------------------------------------------------------------

## 17. Interview questions and answers

### Q1. What is a tokenizer?

A tokenizer breaks text into smaller units called tokens and maps those
tokens to numerical IDs that a language model can process.

### Q2. Why don't we use a word tokenizer where one word equals one token?

A word-level vocabulary can become very large and may not contain rare
or newly created words. Subword tokenization can represent many words
using reusable pieces.

### Q3. What algorithms are used in modern tokenizers?

Common algorithms include BPE, WordPiece and Unigram. Different models
use different tokenizer designs.

### Q4. What is Byte Pair Encoding?

BPE is a subword tokenization algorithm that repeatedly merges
frequently occurring adjacent symbol pairs to build a vocabulary of
useful token pieces.

### Q5. Do all LLMs have the same special-token IDs?

No. Models and tokenizers can define different special tokens and assign
them different IDs. There is no single universal ID scheme shared
identically by all LLMs.

### Q6. Does a higher token ID mean a rarer word?

No. Token IDs are vocabulary indices. Their numerical values do not
generally represent word frequency, rarity or meaning.

### Q7. What is the difference between a token and an embedding?

A token is a text unit represented by a token ID. An embedding is a
learned vector of numbers representing that token or another input.

### Q8. What is an embedding?

An embedding is a numerical vector representation learned by a model. It
can capture useful relationships between words, sentences or other
items.

### Q9. What is a vector?

A vector is an ordered array of numbers, such as `[0.2, 0.5, 0.8]`.

### Q10. What is the difference between Word2Vec and GloVe?

Word2Vec learns word vectors using local context-prediction tasks such
as CBOW and Skip-gram. GloVe learns vectors using global word
co-occurrence statistics.

### Q11. What are sentence embeddings?

Sentence embeddings represent complete sentences or passages as vectors.
They can be compared to estimate semantic similarity.

### Q12. Why are sentence embeddings useful in RAG?

They represent document chunks and queries in a vector space, allowing a
retriever to find semantically similar content.

### Q13. What is NLP?

NLP is a field of AI focused on processing, analyzing, understanding and
generating human language.

### Q14. What is NLTK?

NLTK is the Natural Language Toolkit, a Python library used for tasks
such as tokenization, stemming, lemmatization and part-of-speech
tagging.

### Q15. What is query rewriting in RAG?

Query rewriting reformulates a user's query to make it clearer or more
useful for retrieval. It can resolve missing context and improve the
relevance of retrieved documents.

### Q16. What is an RNN?

An RNN is a neural network designed for sequential data. It processes
inputs step by step and passes a hidden state through the sequence.

### Q17. What is the limitation of a basic RNN?

A basic RNN can struggle with long-term dependencies because of
vanishing or exploding gradients.

### Q18. What is LSTM?

LSTM stands for Long Short-Term Memory. It is a gated RNN architecture
that uses a cell state and forget, input and output gates to control
information flow.

### Q19. What is GRU?

GRU stands for Gated Recurrent Unit. It is a gated RNN architecture with
reset and update gates.

### Q20. What is the difference between LSTM and GRU?

LSTM has a separate cell state and three main gates: forget, input and
output. GRU uses a simpler state structure with two main gates: reset
and update.

### Q21. What is a CNN?

A CNN is a Convolutional Neural Network, commonly used to learn spatial
features from images and other grid-like data.

### Q22. What does Conv2D do?

Conv2D applies learnable filters across a two-dimensional input to
detect patterns such as edges, textures and shapes.

### Q23. What is ReLU?

ReLU is an activation function defined as `max(0, x)`. It changes
negative values to zero and keeps positive values unchanged.

### Q24. What is pooling?

Pooling reduces the spatial dimensions of feature maps. Common types
include max pooling and average pooling.

### Q25. What is the difference between Max Pooling and Average Pooling?

Max Pooling selects the largest value in a region. Average Pooling
calculates the average of values in that region.

### Q26. What is Min Pooling?

Min Pooling selects the smallest value in a local region. It is less
common than max pooling in conventional CNN architectures.

### Q27. What is padding?

Padding adds values, often zeros, around the input boundary. It helps
control output dimensions and preserve boundary information.

### Q28. What does Flatten do?

Flatten converts multidimensional feature maps into a one-dimensional
vector, commonly before Dense layers.

### Q29. What is a feature vector?

A feature vector is an array of numerical values representing
characteristics extracted from an input.

### Q30. What is a Transformer?

A Transformer is a neural-network architecture based on attention
mechanisms. It models relationships between tokens and supports parallel
processing of sequence positions during training.

### Q31. What is self-attention?

Self-attention lets each token representation incorporate information
from other tokens in the same sequence, using Query, Key and Value
representations.

### Q32. How are Transformers different from RNNs?

RNNs process sequences recurrently, passing hidden states from one step
to the next. Transformers use self-attention to model relationships
across tokens and are more parallelizable during training.

### Q33. Can we reduce the hallucination rate of an LLM to zero?

No. We cannot guarantee zero hallucinations in a general-purpose LLM.
RAG, grounding, prompt engineering, verification and abstention can
reduce the risk, but cannot guarantee every answer is correct.

### Q34. How can RAG help reduce hallucinations?

RAG retrieves relevant external information and supplies it as context
to the LLM. This can ground the answer in evidence, although retrieval
and generation errors can still occur.

------------------------------------------------------------------------

## Day 3 -- Final takeaway

1.  **Tokenization** converts text into token pieces and IDs.
2.  **Embeddings** convert IDs or other inputs into learned numerical
    representations.
3.  **NLP** is the broader field of working with human language.
4.  **Word2Vec and GloVe** are traditional word-embedding methods.
5.  **RNN, LSTM and GRU** are recurrent architectures for sequential
    data.
6.  **CNNs** learn spatial features and are commonly used for images.
7.  **Transformers** use attention to model relationships among tokens
    and underpin many modern LLMs.
8.  **RAG and query rewriting** improve how external information is
    retrieved and supplied to an LLM.
9.  **Hallucinations** can be reduced with grounding and verification,
    but zero hallucination cannot be guaranteed.

**One-line summary:** Tokenizers turn text into IDs, embeddings turn IDs
into vectors, neural-network architectures process those
representations, and Transformers power many of today's large language
models.
