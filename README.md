# EX-02-Cross-Platform-Prompting-Evaluating-Diverse-Techniques-in-AI-Powered-Text-Summarization

### Name: BAVYA SRI B
### Reg no: 212224230034

## AIM
To evaluate and compare the effectiveness of prompting techniques (zero-shot, few-shot, chain-of-thought, role-based) across different AI platforms (ChatGPT, Gemini, Claude, Copilot) in a specific task: text summarization.

## Scenario
You are part of a content curation team for an educational platform that delivers quick summaries of research papers to undergraduate students. The task is to summarize a 500-word technical article on **"The Basics of Blockchain Technology"** using multiple AI platforms and prompting strategies.

The goal is to find which combination of prompting technique + platform gives the best summary in terms of:

- Accuracy
- Coherence
- Simplicity
- Speed
- User experience

## Algorithm

### Step 1: Select the Topic
**Selected Topic:** "The Basics of Blockchain Technology"

The article covers:
- What blockchain is
- Decentralized, shared ledger
- Blocks, hashing and immutability
- Consensus mechanisms (Proof of Work, Proof of Stake)
- Real-world applications
- Benefits and limitations

### Step 2: Choose AI Platforms
| # | Platform | Developer |
|---|----------|-----------|
| 1 | ChatGPT | OpenAI |
| 2 | Google Gemini | Google |
| 3 | Claude | Anthropic |
| 4 | Microsoft Copilot | Microsoft |

### Step 3: Prepare Prompting Techniques
| Technique | Idea |
|-----------|------|
| **Zero-Shot** | Plain instruction with no examples |
| **Few-Shot** | One or more sample summaries are shown first |
| **Chain-of-Thought (CoT)** | The model reasons step by step before summarizing |
| **Role-Based** | The model is assigned a persona or role |

### Step 4: Generate Responses
The same article was given to all four platforms. Each platform was paired with a different prompting technique, and the summaries were recorded along with response time.

### Step 5: Evaluate and Compare
Each summary was rated on Accuracy, Coherence, Simplicity, Speed and User Experience.

```mermaid
flowchart LR
    A[Select Article] --> B[Choose Platforms] --> C[Design Prompts] --> D[Generate Summaries] --> E[Evaluate and Compare]
```

---

# OUTPUT

## 1. ChatGPT + Few-Shot Prompting

### Prompt Used
> "You summarize technical topics for first-year undergraduates. Match the style of the examples below.
>
> **Example 1**
> Topic: Internet of Things
> Summary: The Internet of Things connects everyday devices such as watches and thermostats to the internet so they can collect and share data. It makes life more convenient, but weak security can expose personal information.
>
> **Example 2**
> Topic: Cybersecurity
> Summary: Cybersecurity protects systems, networks and data from digital attacks using tools like firewalls and encryption. It reduces the risk of data theft, but needs constant updates as threats evolve.
>
> Now summarize the 500-word article "The Basics of Blockchain Technology" in the same style: 2-3 sentences, with one benefit and one limitation."

### Summary Generated
Blockchain is a distributed digital ledger in which transactions are grouped into blocks and linked together using cryptographic hashes, so no one can quietly change past records. Participants agree on new entries through consensus methods such as Proof of Work or Proof of Stake, which removes the need for a central authority. It provides strong security and transparency for uses like cryptocurrency and supply chains, but scalability and high energy consumption remain major limitations.

### Evaluation
| Criterion | Rating |
|-----------|--------|
| Accuracy | Excellent |
| Coherence | Excellent |
| Simplicity | Very Good |
| Speed | Fast |
| User Experience | Very Good |

---

## 2. Google Gemini + Zero-Shot Prompting

### Prompt Used
> "Summarize the article "The Basics of Blockchain Technology" for undergraduate students in about 100 words. Cover what blockchain is, how it works, consensus, uses, benefits and drawbacks."

### Summary Generated
Blockchain is a decentralized digital ledger that records transactions across many computers. Data is stored in blocks, and each block is linked to the previous one with a cryptographic hash, which makes records tamper-resistant. Network participants validate new blocks using consensus mechanisms like Proof of Work and Proof of Stake. Blockchain is used in cryptocurrencies, supply chain tracking, healthcare, voting and digital identity. Its main benefits are security, transparency and trust without middlemen, while its challenges include slow transaction speed, high energy usage and scalability issues.

### Evaluation
| Criterion | Rating |
|-----------|--------|
| Accuracy | High |
| Coherence | Good |
| Simplicity | Very Good |
| Speed | Very Fast |
| User Experience | Good |

---

## 3. Claude + Role-Based Prompting

### Prompt Used
> "You are an experienced technology teacher who helps first-year students understand complex ideas using relatable real-life examples. Summarize the 500-word article "The Basics of Blockchain Technology" in about 100 words. Stay technically accurate and cover how blockchain works, where it is used, and its key strengths and limitations."

### Summary Generated
Think of blockchain as a notebook that thousands of people hold identical copies of. Every new entry is written on a page (a block) that carries a unique fingerprint (hash) of the previous page, so altering an old entry would visibly break the chain. Before a page is added, the network agrees on it through consensus methods such as Proof of Work or Proof of Stake. This makes blockchain secure and transparent, which is valuable for digital currency, supply chains, healthcare records and smart contracts. However, it can be slow, energy-hungry and difficult to scale.

### Evaluation
| Criterion | Rating |
|-----------|--------|
| Accuracy | Very High |
| Coherence | Excellent |
| Simplicity | Excellent |
| Speed | Fast |
| User Experience | Excellent |

---

## 4. Microsoft Copilot + Chain-of-Thought Prompting

### Prompt Used
> "Read the article "The Basics of Blockchain Technology". Step 1: identify the main concepts. Step 2: explain how each concept depends on the others. Step 3: using this reasoning, write a clear summary of about 100 words suitable for undergraduate students."

### Summary Generated
**Main concepts:** ledger, blocks, hashing, consensus, applications, pros and cons.

**Reasoning:** A ledger is shared among many computers. Data is stored in blocks, and hashes link the blocks together. Because many copies exist, consensus is required so everyone agrees on the same version. This design gives security, but also causes speed and energy trade-offs.

**Final Summary:** Blockchain is a shared digital ledger maintained by many computers instead of a single authority. Transactions are stored in blocks connected by hashes, making past data very difficult to change. New blocks are approved through consensus methods such as Proof of Work or Proof of Stake. It is used in cryptocurrency, supply chains, healthcare and digital identity. Blockchain offers security and transparency, but suffers from limited scalability and high energy use.

### Evaluation
| Criterion | Rating |
|-----------|--------|
| Accuracy | Very High |
| Coherence | Very Good |
| Simplicity | Good |
| Speed | Moderate |
| User Experience | Good |

---

## Comparison Table
| Platform | Prompting Technique | Accuracy | Coherence | Simplicity | Speed | User Experience |
|----------|---------------------|----------|-----------|------------|-------|-----------------|
| ChatGPT | Few-Shot | Excellent | Excellent | Very Good | Fast | Very Good |
| Gemini | Zero-Shot | High | Good | Very Good | Very Fast | Good |
| Claude | Role-Based | Very High | Excellent | Excellent | Fast | Excellent |
| Copilot | Chain-of-Thought | Very High | Very Good | Good | Moderate | Good |

## Technique-Wise Observations
| Technique | Strength | Weakness |
|-----------|----------|----------|
| Zero-Shot | Quickest and simplest to write | Less control over tone, length and structure |
| Few-Shot | Output closely follows the example style and length | Needs well-chosen examples; longer prompt |
| Chain-of-Thought | Shows clear reasoning and links between ideas | Slower; output is longer than needed |
| Role-Based | Natural, engaging explanations with analogies | Analogies may oversimplify some technical details |

## Platform-Wise Observations
| Platform | Observation |
|----------|-------------|
| ChatGPT | Followed the few-shot format very precisely |
| Gemini | Responded fastest; summary was correct but plain |
| Claude | Balanced analogy and accuracy in a well-structured answer |
| Copilot | Showed visible reasoning, but the output was lengthy |

## Result
Different prompting strategies were tested across multiple AI platforms for summarizing a technical article on blockchain technology.

- **Claude + Role-Based Prompting** gave the best overall summary, combining technical accuracy with an easy, relatable analogy for students.
- **ChatGPT + Few-Shot Prompting** produced the most consistent and well-formatted output because the examples fixed the length and structure.
- **Gemini + Zero-Shot Prompting** was the fastest and easiest to use, with acceptable quality.
- **Copilot + Chain-of-Thought Prompting** was the most transparent in its reasoning, but slower and wordier.

Overall, **Claude with Role-Based Prompting** was the most suitable combination for undergraduate educational summaries. For strict format control, ChatGPT with Few-Shot prompting is a strong alternative.
