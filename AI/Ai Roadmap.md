# AI Learning Roadmap: From User to Understanding Machine Learning, LLMs, Skills and Agents

Built from a custom roadmap plus the structure of the [roadmap.sh AI Engineer roadmap](https://roadmap.sh/ai-engineer). Created: 2026-11-09 · Updated: 2026-11-11 (added Stage 2: Machine learning, then a "Math you'll meet" section for every stage)

**How to use it:** go in order, tick the boxes, and after each stage write a 3-sentence explanation in your own words. If you can't, rewatch that part.

**Time estimate:** about 18 hours for the core stages (1, 2, 4, 5, 6, 7, 8, 9). About 22 hours if you add the Stage 3 deep dive. Stages 10 and 11 are optional, and Stage 2 has optional longer courses. The math study below is extra and can run in parallel.

> For the shorter videos I give the exact title and channel. Search the title on YouTube, since I could only confirm direct links for some of them.

---

## Math foundations: the map

You don't need to finish all the math before starting. Andrew Ng's advice when launching DeepLearning.AI's math specialization was along these lines: don't pause your ML progress for weeks or months to study math first. Learn the math as each stage needs it, using the "Math you'll meet" block in each stage.

|Stage|Math you'll meet|How important|
|---|---|---|
|1. LLM basics|Probability, softmax, logarithms|Essential ideas, light on calculation|
|2. Machine learning|Linear algebra, calculus (derivatives, chain rule), statistics|**Core of the whole roadmap**|
|3. How assistants are built|Linear algebra (attention), logarithms (loss), optimization|Helpful|
|4. Using models|Arithmetic: tokens, cost, memory|Practical|
|5. Prompting|Probability (sampling, temperature), basic statistics|Helpful|
|6. Embeddings and RAG|Vectors, dot product, cosine similarity, precision and recall|Essential|
|7. Tools and MCP|Almost none (this is engineering)|Minimal|
|8. Skills and agents|Probability (errors compound), reinforcement learning basics|Helpful|
|9. Safety|Bayes' theorem, error rates, fairness metrics|Helpful|
|10. Multimodal|Matrices and tensors, convolution, Fourier transform|Optional|
|11. Build|Evaluation statistics, cost estimates|Practical|

**The four subjects that matter most:** linear algebra, calculus, probability and statistics, and (a bit later) optimization.

**Math study resources:**

- [ ] **"Essence of linear algebra"**, 3Blue1Brown (15 short videos, geometric intuition for vectors, matrices, determinants, eigenvectors). Search the title on YouTube.
- [ ] **"Essence of calculus"**, 3Blue1Brown (12 videos, derivatives, chain rule, integrals): https://3blue1brown.com/lessons/essence-of-calculus
- [ ] **Khan Academy** (free, khanacademy.org): Linear algebra, Statistics and probability, and Multivariable calculus courses. Use it when you need practice problems or your school math is rusty.
- [ ] **StatQuest** (from Stage 2) for statistics and probability explained step by step.
- [ ] [Mathematics for Machine Learning](https://mml-book.com) (Deisenroth, Faisal, Ong): a free book. Part I covers linear algebra, analytic geometry, matrix decompositions, vector calculus, probability and optimization. Use it as a reference, not a cover-to-cover read.
- [ ] [Mathematics for Machine Learning and Data Science Specialization](https://www.coursera.org/specializations/mathematics-for-machine-learning-and-data-science), DeepLearning.AI, taught by Luis Serrano: three courses on linear algebra, calculus, and probability and statistics, with Python labs. About 12 weeks at 5 hours a week. Pick this if you want a structured course.

---

## Stage 1: What is an LLM? (about 1 hour)

**Goal:** understand that an LLM predicts the next word, and that this one idea explains both its power and its mistakes.

- [x] **"Large Language Models explained briefly"**, 3Blue1Brown (about 8 min). Search the title. ✅ 2026-11-19
- [x] **"[1hr Talk] Intro to Large Language Models"**, Andrej Karpathy: https://www.youtube.com/watch?v=zjkBMFhNj_g ✅ 2026-11-19

**Key terms:** token, parameters, training, hallucination, context window.

**Math you'll meet: probability and softmax**

A language model is a probability machine. A whole sentence's probability is built from next-word probabilities with the chain rule of probability:

```
P(w₁, w₂, …, wₙ) = P(w₁) · P(w₂ | w₁) · P(w₃ | w₁, w₂) · … · P(wₙ | w₁ … wₙ₋₁)
```

The model produces a raw score (a "logit") z for every possible token. **Softmax** turns scores into probabilities that are positive and sum to 1:

```
pᵢ = e^(zᵢ) / Σⱼ e^(zⱼ)
```

- Subjects to study: probability basics, conditional probability, exponentials and logarithms.
- [ ] Watch for it: in the 3Blue1Brown LLM video, "predicts the next word" really means "outputs a probability for every word".

---

## Stage 2: Machine learning foundations (about 3 hours)

**Goal:** understand how machines learn patterns from data. LLMs are one kind of neural network, neural networks are one kind of machine learning, and machine learning is one part of AI. This stage explains the "training" you met in Stage 1.

> roadmap.sh separates AI Engineers (who use existing models) from ML Engineers (who build models). You don't need to become an ML engineer. This stage gives you the concepts, not a career change.

**Core videos (about 3 hours):**

- [ ] **"But what is a neural network?" (Deep Learning chapter 1)**, 3Blue1Brown (18 min): https://www.youtube.com/watch?v=aircAruvnKk
- [ ] **"Gradient descent, how neural networks learn" (Deep Learning chapter 2)**, 3Blue1Brown. Lessons and the rest of the series: https://3blue1brown.com/lessons/neural-networks
- [ ] **StatQuest with Josh Starmer, Machine Learning playlist** (83 short videos, [playlist link](https://www.youtube.com/playlist?list=PLblh5JKOoLUICTaGLRoHQDuF_7q2GfuJF)). You don't need all of them. Watch these first:
    - [ ] "A Gentle Introduction to Machine Learning"
    - [ ] "Machine Learning Fundamentals: Cross Validation"
    - [ ] "Machine Learning Fundamentals: Bias and Variance"
    - [ ] "Machine Learning Fundamentals: The Confusion Matrix"
    - [ ] "Linear Regression, Clearly Explained!!!" and "StatQuest: Decision Trees" (two classic examples of ML models)

**Optional longer courses (pick one, only if you want to go deeper):**

- [ ] [Google Machine Learning Crash Course](https://blog.google/technology/developers/machine-learning-crash-course/): free, self-paced, about 15 hours, with interactive exercises. It has been updated with LLM content. Basic Python and intro algebra help.
- [ ] [Machine Learning Specialization](https://www.deeplearning.ai/courses/machine-learning-specialization), Andrew Ng (DeepLearning.AI and Stanford Online): beginner-friendly, 3 courses, free to audit on Coursera. It needs basic Python and high-school math, and takes a few months at a relaxed pace.
- [ ] [Neural Networks: Zero to Hero](https://karpathy.ai/zero-to-hero.html), Andrej Karpathy: an advanced, code-first series that builds up to a GPT from scratch (roughly 10 to 30 hours depending on how you count). Do this last, and only if you enjoy coding.

**Key terms:** supervised vs unsupervised learning, training data vs test data, overfitting, bias and variance, loss function, gradient descent, neural network, backpropagation, deep learning.

**Math you'll meet: this is where the math matters most**

_Linear algebra_ (vectors, matrices, dot product). One neuron computes a weighted sum of its inputs and then bends it with an activation function. A whole layer is a matrix-vector multiplication:

```
neuron:  a = σ(w · x + b)                 w·x = w₁x₁ + w₂x₂ + … + wₙxₙ
layer:   a⁽ˡ⁾ = σ( W a⁽ˡ⁻¹⁾ + b )        W is a matrix of weights
sigmoid: σ(z) = 1 / (1 + e⁻ᶻ)       ReLU: max(0, z)
```

_Calculus_ (derivatives, partial derivatives, chain rule). Training means "make the error as small as possible". The **loss** measures the error, and the **gradient** tells you which direction makes the loss go up fastest, so you step the opposite way:

```
Mean squared error:   L = (1/n) Σ (yᵢ − ŷᵢ)²
Gradient descent:     w ← w − η · ∂L/∂w          η = learning rate (step size)
Classification loss:  L = − Σ yᵢ log(pᵢ)         (cross-entropy)
```

_Backpropagation_ is just the chain rule applied layer by layer:

```
∂L/∂w = (∂L/∂a) · (∂a/∂z) · (∂z/∂w)       where z = w·x + b and a = σ(z)
```

_Statistics_ (mean, variance, train/test split). Why a model can score perfectly on training data and fail on new data:

```
Expected error = Bias² + Variance + Irreducible noise
```

High bias means the model is too simple (underfitting). High variance means it is too sensitive to the training set (overfitting).

- Subjects to study: vectors and matrices, matrix multiplication, derivatives, partial derivatives and gradients, the chain rule, mean and variance.
- [ ] **Math study now:** "Essence of linear algebra" chapters 1 to 4 (vectors, linear combinations, matrices as transformations, matrix multiplication) and "Essence of calculus" chapters 1 to 4 (derivatives and the chain rule).
- [ ] **Practice:** explain in your own words why a model that scores perfectly on its training data can still fail on new data.

---

## Stage 3: How assistants like ChatGPT are built (about 4 hours, optional)

**Goal:** see the full path from internet text to a helpful assistant.

- [ ] **"Deep Dive into LLMs like ChatGPT"**, Andrej Karpathy (3.5 hours, split it over days): https://www.youtube.com/watch?v=7xTGNNLPyMI
- [ ] **"How I use LLMs"**, Andrej Karpathy. Search the title.
- [ ] Optional math: **"Transformers, the tech behind LLMs"**, 3Blue1Brown (chapter 5 of Deep Learning). Also chapter 6 on attention.

**Math you'll meet: linear algebra, logarithms and optimization**

_Training objective._ An LLM is trained to give high probability to the real next token. The loss is the average negative log-probability, and **perplexity** is its exponential:

```
L = −(1/N) Σₜ log P(wₜ | w₁ … wₜ₋₁)
Perplexity = e^L          (lower is better, roughly "how many words is it torn between")
```

_Attention_ is the core transformer operation. Each token makes a query Q, key K and value V (all vectors). The dot product of a query with each key says how relevant the other tokens are, softmax turns those scores into weights, and the weights mix the values:

```
Attention(Q, K, V) = softmax( Q Kᵀ / √dₖ ) V
```

_Optimization._ Training uses gradient descent variants on billions of parameters. The idea is the same as Stage 2: compute the gradient of the loss, then nudge all the weights.

- Subjects to study: matrix multiplication, dot products, softmax, logarithms, gradient descent.
- _RLHF_ (the "human feedback" stage Karpathy covers) is a reinforcement learning idea. It shows up again in Stage 8.

---

## Stage 4: Using models in practice (about 2 hours)

**Goal:** know what you are choosing when you pick a model.

**Topics:** pre-trained models and their limits, context length, knowledge cutoff dates, token counting and pricing, open vs closed models.

- [ ] **"Learn Ollama in 15 Minutes"**, Tech With Tim (about 14 min). Shows how to run an open model on your own computer for free.
- [ ] **Hands-on:** install Ollama and chat with a small open model.

**Math you'll meet: practical arithmetic**

_Cost._ Models charge per token, with different prices for input and output:

```
cost = input_tokens × input_price + output_tokens × output_price
```

_Memory._ A model's weights take roughly (number of parameters) × (bytes per parameter). **Quantization** shrinks the bytes per parameter by using fewer bits per number (rounding to fewer levels, for example 4 bits = 2⁴ = 16 levels):

```
7 billion parameters × 2 bytes (16-bit) ≈ 14 GB
7 billion parameters × 0.5 bytes (4-bit) ≈ 3.5 GB     (weights only, real use needs extra)
```

That is why a quantized small model fits on a laptop.

- Subjects to study: powers of 2, bits and bytes, unit conversion, simple estimation.
- [ ] **Practice:** estimate how much memory a 13-billion-parameter model needs at 16-bit and at 4-bit.

---

## Stage 5: Prompting and context (about 2 hours)

**Goal:** get consistently better results from the AI you already use.

- [ ] **"Prompting 101"**, Anthropic (about 24 min, from Code w/ Claude, May 2025). Search the title.
- [ ] **"AI prompt engineering: A deep dive"**, Anthropic (about 1 hour roundtable). Search the title.
- [ ] Read: [Anthropic prompt engineering guide](https://docs.claude.com/en/docs/build-with-claude/prompt-engineering/overview)
- [ ] **Practice:** rewrite a prompt you use often, using what you learned.

**Key terms:** system prompt, few-shot examples, context engineering, ReAct prompting.

**Math you'll meet: probability and statistics**

_Temperature_ controls how random the output is. It rescales the scores before softmax:

```
pᵢ = e^(zᵢ / T) / Σⱼ e^(zⱼ / T)
T → 0:  almost always the top token (predictable)
T = 1:  the model's normal probabilities
T > 1:  flatter distribution (more surprising, more mistakes)
```

_Testing prompts._ Judging a prompt on one example is noise. Run it on n examples and measure the success rate, then estimate how uncertain that number is:

```
success rate  p̂ = k / n                  (k successes out of n tries)
standard error ≈ √( p̂ (1 − p̂) / n )
Example: 40 of 50 succeed → p̂ = 0.8, error ≈ √(0.16/50) ≈ 0.057 (about ±6 points)
```

- Subjects to study: probability distributions, sampling, mean, standard error.
- [ ] **Practice:** compare two prompts on 20 examples each, and decide whether the difference is bigger than the noise.

---

## Stage 6: Embeddings, vector databases and RAG (about 3 hours)

**Goal:** understand how an AI can search and answer from your own documents.

- [ ] **"Vector Databases simply explained! (Embeddings & Indexes)"**, IBM Technology (about 4 min).
- [ ] **"OpenAI Embeddings and Vector Databases Crash Course"** (about 18 min).
- [ ] **"What Is RAG? How AI Chatbots Access Your Custom Data"**, KodeKloud.
- [ ] **"RAG vs. Fine Tuning"**, IBM Technology (about 9 min). Rule of thumb: RAG for fast-changing facts, fine-tuning for a consistent style or deep domain behavior.

**Key terms:** chunking, embedding, similarity search, retrieval, reranking.

**Vector databases roadmap.sh lists (pick one if you build):** Chroma, Pinecone, Weaviate, FAISS, Qdrant, LanceDB, Supabase, MongoDB Atlas.

**Math you'll meet: vectors and similarity (essential)**

An embedding is a list of numbers (a vector) that places a piece of text in a space where similar meanings sit close together. "Similar" is measured with geometry:

```
dot product:        a · b = a₁b₁ + a₂b₂ + … + aₙbₙ
length (norm):      ‖a‖ = √(a₁² + a₂² + … + aₙ²)
cosine similarity:  cos θ = (a · b) / (‖a‖ · ‖b‖)       (1 = same direction, 0 = unrelated, −1 = opposite)
Euclidean distance: d = √( Σ (aᵢ − bᵢ)² )
```

_Retrieval quality_ is measured with counting ratios:

```
precision = relevant results retrieved / all results retrieved
recall    = relevant results retrieved / all relevant results that exist
```

Vector databases exist because comparing a query against millions of vectors one by one (n comparisons of d numbers each) is too slow, so they use approximate nearest-neighbor indexes.

- Subjects to study: vectors, dot product, norms, angles between vectors, ratios.
- [ ] **Math study now:** "Essence of linear algebra" chapters 1 to 3 and the dot product chapter.
- [ ] **Practice:** compute the cosine similarity of (1, 2) and (2, 4) by hand. It should be exactly 1.

---

## Stage 7: Tools and MCP (about 2 hours)

**Goal:** understand how an LLM goes from chatbot to something that uses outside apps and data.

- [ ] **"The Model Context Protocol (MCP)"**, Anthropic (about 19 min conversation with MCP's creators). Search the title.
- [ ] **"Model Context Protocol (MCP) Explained in 20 Minutes"**, Shaw Talebi.
- [ ] **"Why We Built, And Donated, The Model Context Protocol"**, Anthropic (Dec 2025 interview).

**Key terms:** tool use / function calling, MCP (a standard plug for connecting AI to apps).

**Math you'll meet: almost none**

This stage is engineering, not mathematics. The useful background is data structures such as JSON (structured text with fields and values) and basic logic. If you want a math-flavored thought, the model's job here is to turn a request into the right tool name plus the right argument values, and tool descriptions work like a precise function definition: f(arguments) → result.

---

## Stage 8: Skills and agents (about 3 hours)

**Goal:** understand the two ideas that started this roadmap.

- **Agent** = an LLM in a loop: it decides what to do, uses tools, checks the result, and continues until the task is done.
- **Skill** = a folder of instructions and files that Claude loads only when relevant, like onboarding material for a specialist.

Watch in this order:

- [ ] **"Claude Agent Skills Explained"**, Anthropic (about 3 min). Also compares skills with MCP and subagents.
- [ ] **"Introduction to agent skills"**, Anthropic Academy (free course, about 22 min of video).
- [ ] **"How We Build Effective Agents"**, Barry Zhang, Anthropic (15 min): https://ai.engineer/talks/effective-ai-agents
- [ ] **"Don't Build Agents, Build Skills Instead"**, Barry Zhang and Mahesh Murag, Anthropic.
- [ ] **"AI Agents, Clearly Explained"** (beginner explainer).

Optional longer course: [Agent Skills with Anthropic](https://www.deeplearning.ai/short-courses/agent-skills-with-anthropic/) (DeepLearning.AI, 10 lessons, 2h19m).

Read: [Building effective agents](https://www.anthropic.com/research/building-effective-agents)

- [ ] **Practice:** create a simple skill for something you repeat often (a report format, an email style).

**Math you'll meet: probability (why simple agents win) and reinforcement learning**

_Errors compound._ If each step of an agent succeeds with probability p, and steps are independent, the chance that all n steps succeed is:

```
P(all n steps succeed) = pⁿ
p = 0.95, n = 10  →  0.95¹⁰ ≈ 0.60
p = 0.90, n = 10  →  0.90¹⁰ ≈ 0.35
```

This is the mathematical reason the Anthropic talks stress keeping agents simple, using fewer steps, and checking results along the way.

_Reinforcement learning_ (optional) describes an agent that takes actions, gets rewards, and tries to maximize the total discounted reward:

```
return  G = r₀ + γ·r₁ + γ²·r₂ + …      γ between 0 and 1 (how much future rewards count)
```

- Subjects to study: independent events, multiplying probabilities, expected value. RL basics are optional.

---

## Stage 9: Safety and security (about 2 hours)

**Goal:** know how AI can be tricked or misused, which matters more once it can use tools.

**Topics:** prompt injection, bias and fairness, privacy, constraining inputs and outputs.

- [ ] **"Generative AI's Greatest Flaw"**, Computerphile (indirect prompt injection).
- [ ] **"What Is a Prompt Injection Attack?"** (short beginner explainer).
- [ ] Read: [Prompt injection explained](https://simonwillison.net/2023/May/2/prompt-injection-explained/), Simon Willison.
- [ ] **Game:** try the Gandalf prompt-injection game. Search its name.

**Math you'll meet: Bayes' theorem and error rates**

_Why a good detector still raises many false alarms._ Bayes' theorem updates a probability using evidence:

```
P(A | B) = P(B | A) · P(A) / P(B)
```

Example: suppose 1% of inputs are attacks, the filter catches 95% of attacks, and it wrongly flags 5% of normal inputs. If an input is flagged, the chance it is really an attack is:

```
(0.95 × 0.01) / (0.95 × 0.01 + 0.05 × 0.99) = 0.0095 / 0.059 ≈ 0.16   → only about 16%
```

When attacks are rare, most alarms are false, even for a good filter.

_Fairness checks_ compare error rates between groups (for example, how often the model refuses or errs for group A vs group B). It is the confusion-matrix and precision/recall math from Stages 2 and 6, applied per group.

- Subjects to study: conditional probability, Bayes' theorem, false positives and false negatives, the confusion matrix.

---

## Stage 10: Multimodal AI (about 1 hour, optional)

roadmap.sh covers image understanding and generation, speech-to-text, and text-to-speech. Videos for this stage are not yet researched.

- [ ] Explore it yourself, or ask Claude to find videos for this stage.

**Math you'll meet: matrices, convolution and Fourier**

- _Images are grids of numbers._ In the 3Blue1Brown video, a handwritten digit is a 28×28 grid of brightness values. A colour image is a height × width × 3 array (a tensor).
- _Convolution_ slides a small filter over the image (or signal) and sums the products, which is how networks detect edges and shapes:

```
(f * g)[n] = Σₖ f[k] · g[n − k]
```

- _Audio is a list of numbers_ sampled thousands of times per second. The **Fourier transform** converts a signal over time into the frequencies it contains, which is how speech models "see" sound:

```
X(f) = ∫ x(t) · e^(−i2πft) dt
```

- Subjects to study: matrices and tensors, convolution, sine waves, the Fourier transform.

---

## Stage 11: Build something (optional)

- [ ] Browse the [roadmap.sh AI Engineer projects](https://roadmap.sh/ai-engineer/projects).
- [ ] **Good first project:** a chatbot that answers questions from your own PDFs (uses Stages 4 to 6).

**Math you'll meet: evaluation and estimation**

- Use the Stage 5 formulas to test your app on a set of questions with a known right answer (success rate and its standard error).
- Use the Stage 6 formulas (precision and recall) to check whether the retriever finds the right passages.
- Use the Stage 4 formula to estimate cost per question before you scale up.

---

## Glossary

|Term|One-line meaning|
|---|---|
|Machine learning|Programs that learn patterns from data instead of following hand-written rules|
|Neural network|A machine learning model made of layers of simple connected units|
|Training data / test data|Examples the model learns from, and fresh examples used to check it|
|Overfitting|A model that memorizes its training data and fails on new data|
|Loss function|A number that measures how wrong the model is|
|Gradient|The direction in which the loss increases fastest; training steps the opposite way|
|Gradient descent|The step-by-step method a network uses to reduce its errors|
|Derivative|How much a function's output changes when you nudge its input|
|Softmax|A formula that turns scores into probabilities that sum to 1|
|Cross-entropy|The loss used for predicting categories or next tokens|
|Dot product|Multiply matching numbers of two vectors and add them up|
|Cosine similarity|How closely two vectors point in the same direction|
|LLM|A model trained to predict the next word, which powers chatbots|
|Token|A chunk of text, roughly a word or part of one|
|Context window|How much text the model can "see" at once|
|Temperature|A setting that makes output more predictable (low) or more random (high)|
|Prompt|The instructions you give the model|
|Tool use|The model calls outside functions, such as search or code|
|MCP|A standard way to plug AI into apps and data|
|Embedding|Text turned into numbers so meaning can be compared|
|Vector database|A database that finds items by similarity of meaning|
|RAG|Fetching relevant documents and giving them to the model before it answers|
|Fine-tuning|Extra training that changes the model's behavior or style|
|Agent|An LLM in a loop that plans, acts with tools, and checks results|
|Skill|Reusable instructions and files that Claude loads when relevant|
|Prompt injection|Hidden text that tricks a model into ignoring its instructions|

---

## Sources

- [roadmap.sh AI Engineer roadmap](https://roadmap.sh/ai-engineer) and [PDF export](https://roadmap.sh/pdfs/roadmaps/ai-engineer.pdf)
- [3Blue1Brown: Neural networks lessons](https://3blue1brown.com/lessons/neural-networks)
- [3Blue1Brown: Essence of calculus](https://3blue1brown.com/lessons/essence-of-calculus)
- [Mathematics for Machine Learning (book)](https://mml-book.com)
- [DeepLearning.AI: Mathematics for Machine Learning and Data Science](https://www.coursera.org/specializations/mathematics-for-machine-learning-and-data-science)
- [DeepLearning.AI, The Batch: why Andrew Ng recommends learning math alongside ML](https://www.deeplearning.ai/the-batch/unlock-the-power-of-machine-learning-by-learning-the-math-that-make-them-work)
- [KDnuggets: 5 Free Courses to Master Math for Data Science](https://www.kdnuggets.com/5-free-courses-to-master-math-for-data-science)
- [StatQuest Machine Learning playlist](https://www.youtube.com/playlist?list=PLblh5JKOoLUICTaGLRoHQDuF_7q2GfuJF)
- [Google Machine Learning Crash Course announcement](https://blog.google/technology/developers/machine-learning-crash-course/)
- [DeepLearning.AI: Machine Learning Specialization](https://www.deeplearning.ai/courses/machine-learning-specialization)
- [Karpathy: Neural Networks, Zero to Hero](https://karpathy.ai/zero-to-hero.html)
- [Anthropic: Building effective agents](https://www.anthropic.com/research/building-effective-agents)
- [DeepLearning.AI: Agent Skills with Anthropic](https://www.deeplearning.ai/short-courses/agent-skills-with-anthropic/)
- [AI Engineer: How We Build Effective Agents](https://ai.engineer/talks/effective-ai-agents)
- [Simon Willison: Prompt injection explained](https://simonwillison.net/2023/May/2/prompt-injection-explained/)