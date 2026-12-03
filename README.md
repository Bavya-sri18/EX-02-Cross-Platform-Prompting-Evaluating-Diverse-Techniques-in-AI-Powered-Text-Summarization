# EX-02-Cross-Platform-Prompting-Evaluating-Diverse-Techniques-in-AI-Powered-Text-Summarization

### Name: BAVYA SRI B
### Reg no: 212224230034

## AIM
To design and evaluate different prompt structures using an AI-powered application (Text Summarization), starting from a basic prompt and progressively improving it through Role Prompting, Context Prompting, Constraint Prompting, and Output Format Prompting to generate accurate, clear, and well-structured summaries.

## Algorithm

### Step 1: Select the Application

Select Text Summarization as the application for experimenting with different prompt engineering techniques.

### Step 2: Select the Input Text

Choose a technical article titled "The Basics of Blockchain Technology" containing information about blockchain concepts, working, applications, advantages, and limitations.

### Step 3: Design a Basic Prompt

Provide a simple instruction asking the AI to summarize the given article.

### Step 4: Apply Role Prompting

Assign a specific role to the AI, such as a professional content summarizer, to improve the response.

### Step 5: Apply Context Prompting

Provide background information about the target audience and purpose of the summary.

### Step 6: Apply Constraint Prompting

Add conditions such as word limit, simple language, accuracy, and avoiding unnecessary information.

### Step 7: Apply Output Format Prompting

Specify the required structure of the summary using a title, introduction, key points, and conclusion.

### Step 8: Generate Responses on ChatGPT

Enter all five prompt structures into ChatGPT using the same source text and record each generated summary.

### Step 9: Generate Responses on Google Gemini

Use the same five prompts and identical source text in Google Gemini. Record the responses for a fair comparison.

### Step 10: Compare Outputs

Compare ChatGPT and Gemini summaries based on accuracy, clarity, relevance, conciseness, and formatting.

### Step 11: Prepare the Final Prompt

Combine the prompt structures to create a detailed prompt that satisfies the user's requirements.

### Step 12: Evaluate the Result

Observe how prompt refinement and differences between AI platforms affect the quality and structure of the generated summaries.

---
## INPUT

### The Basics of Blockchain Technology

Blockchain is a decentralized digital ledger that stores information across multiple computers. Unlike traditional databases, it does not depend on a single central authority.

Information is stored in blocks connected using cryptographic hashes, making previous records difficult to modify. Transactions are validated through consensus mechanisms such as Proof of Work (PoW) and Proof of Stake (PoS).

Blockchain is used in cryptocurrencies, supply chain management, healthcare, and digital identity. Its main advantages include transparency, security, and decentralization.

However, blockchain has limitations such as scalability issues, slower transaction processing, high energy consumption in certain networks, and implementation costs.

Overall, blockchain provides a secure and transparent method of managing digital records, but efficiency and scalability remain important challenges.

## OUTPUT


### 1. Basic Prompt

**Prompt:**

> Summarize the following article titled "The Basics of Blockchain Technology".

#### **ChatGPT Output:**

Blockchain is a decentralized digital ledger that stores information across multiple computers without relying on a central authority. It uses cryptographic hashes to connect blocks and protect records from modification. Transactions are verified through consensus mechanisms such as Proof of Work (PoW) and Proof of Stake (PoS).

Blockchain is widely used in cryptocurrencies, healthcare, supply chain management, and digital identity. Its key benefits include security, transparency, and decentralization. However, it faces challenges such as scalability, slow transaction speeds, high energy consumption in some networks, and implementation costs.

Overall, blockchain offers a secure and transparent way to manage digital records, but improving its efficiency and scalability remains essential.

#### **Gemini Output:**

"The Basics of Blockchain Technology" explains that blockchain is a decentralized digital ledger that records data across multiple computers without a central authority.

* **How It Works:** Information is grouped into blocks linked by cryptographic hashes to prevent tampering, and transactions are verified via consensus mechanisms like Proof of Work (PoW) and Proof of Stake (PoS).
* **Applications & Benefits:** Used across cryptocurrencies, supply chains, healthcare, and digital identity, it offers high security, transparency, and decentralization.
* **Limitations:** The technology still faces challenges with scalability, slow transaction speeds, high energy usage, and implementation costs.

Ultimately, while blockchain offers a secure and transparent way to manage digital records, improving its efficiency and scalability remains a key hurdle.

### 2. Role Prompt

**Prompt:**

> Act as a professional content summarizer. Summarize the article "The Basics of Blockchain Technology" by identifying its main ideas and important concepts. Use clear and simple language.

#### **ChatGPT Output:**

##### Summary: The Basics of Blockchain Technology

Blockchain is a decentralized digital technology that stores information securely across multiple computers without depending on a central authority. It works as a distributed digital ledger in which information is organized into blocks connected through cryptographic hashes, making records difficult to alter.

The main concepts of blockchain include:

1. **Decentralization:** Information is shared across multiple computers rather than controlled by one central organization.
2. **Blocks and Hashing:** Data is stored in blocks linked using cryptographic hashes to maintain record security and integrity.
3. **Consensus Mechanisms:** Proof of Work (PoW) and Proof of Stake (PoS) help verify transactions and maintain agreement across the network.
4. **Applications:** Blockchain is used in cryptocurrencies, healthcare, supply chain management, digital identity, and financial transactions.
5. **Advantages:** It provides transparency, security, decentralization, and better tracking of records.
6. **Limitations:** It faces challenges such as scalability issues, slow transaction speeds, high energy consumption in some networks, implementation costs, and privacy concerns.

**Conclusion:** Blockchain is an innovative technology that provides a secure and transparent way to store and manage digital information. Although it offers several benefits, improvements in efficiency, scalability, and practical implementation are necessary for wider adoption.

#### **Gemini Output:**

"The Basics of Blockchain Technology" introduces blockchain as a decentralized digital record-keeping system that operates across a network of computers without needing a single central authority.

* **Core Mechanics:** Data is organized into blocks secured by cryptographic hashes, making past entries nearly impossible to alter. The network confirms transactions using validation methods like Proof of Work (PoW) and Proof of Stake (PoS).
* **Benefits & Uses:** Its core strengths—security, transparency, and decentralization—make it useful for cryptocurrencies, healthcare, supply chain tracking, and digital identity.
* **Key Challenges:** Despite its advantages, the technology struggles with slow processing speeds, high energy use, steep setup costs, and difficulty scaling up.

While blockchain offers a trustworthy and open way to manage digital data, solving its speed and efficiency hurdles remains essential for wider adoption.

### 3. Context Prompt

**Prompt:**

> You are preparing educational materials for undergraduate students who have limited knowledge of blockchain technology. Summarize the article "The Basics of Blockchain Technology" to help them understand its fundamental concepts, working, applications, advantages, and limitations. Use simple English and explain technical terms clearly.

#### **ChatGPT Output:**

##### The Basics of Blockchain Technology – Summary

**1. Introduction**

Blockchain is a digital technology used to store and manage information securely across a network of computers. It is a **decentralized system**, which means that no single person or organization has complete control over the data. Instead, information is shared among multiple participants.

Unlike traditional databases, blockchain allows different users to maintain and access the same digital records.

**2. How Blockchain Works**

Blockchain stores information in groups called **blocks**. Each block contains:

- **Transaction Data:** Information about activities or transactions.
- **Timestamp:** The date and time when the information is recorded.
- **Cryptographic Hash:** A unique digital code that connects one block to another.

Each block is linked to the previous block through its hash. If someone changes the information in an existing block, its hash also changes, which can break the connection between blocks. This makes blockchain records difficult to modify.

Blockchain uses two important methods to verify transactions:

- **Proof of Work (PoW):** Computers solve complex mathematical problems to validate transactions and add new blocks.
- **Proof of Stake (PoS):** Validators are selected partly based on the cryptocurrency they commit to the network.

These methods are called **consensus mechanisms** because they help network participants agree on which transactions are valid.

**3. Applications of Blockchain**

Blockchain technology is used in several areas:

1. **Cryptocurrency:** Supports digital currencies such as Bitcoin.
2. **Supply Chain Management:** Helps track products from manufacturers to customers.
3. **Healthcare:** Supports secure management and sharing of medical records.
4. **Digital Identity:** Helps manage and verify digital identities.
5. **Financial Services:** Supports secure and transparent financial transactions.
6. **Smart Contracts:** Allows agreements to execute automatically when specific conditions are met.

**4. Advantages of Blockchain**

The major advantages of blockchain technology include:

- **Security:** Cryptographic techniques help protect stored information.
- **Transparency:** Participants can view shared records according to network permissions.
- **Decentralization:** It reduces dependence on a single central authority.
- **Traceability:** Transactions and records can be tracked easily.
- **Data Integrity:** Changes to recorded information can be detected.

**5. Limitations of Blockchain**

Despite its benefits, blockchain has some challenges:

- **Scalability:** Some networks struggle to handle large numbers of transactions.
- **Slow Processing:** Transactions may take longer to complete.
- **High Energy Consumption:** Proof of Work networks can require large amounts of electricity.
- **Implementation Costs:** Developing and maintaining blockchain systems can be expensive.
- **Privacy Concerns:** Public blockchain records may expose transaction information.
- **Regulatory Uncertainty:** Different countries have different rules and regulations regarding blockchain technology.

**6. Conclusion**

Blockchain is an innovative digital technology that provides a decentralized, secure, and transparent way to store and manage information. It works by connecting blocks of data using cryptographic hashes and verifying transactions through consensus mechanisms such as Proof of Work and Proof of Stake.

It has important applications in cryptocurrency, healthcare, finance, supply chain management, and digital identity. Although blockchain offers benefits such as security, transparency, and traceability, challenges related to scalability, energy consumption, cost, and privacy still need to be addressed.

**Overall, blockchain has the potential to transform how digital information is stored, shared, and managed across different industries.**

#### **Gemini Output:**

**The Basics of Blockchain Technology** introduces a secure, shared way of storing digital information without relying on a single company or government to manage it.

* **Fundamental Concept:** At its core, a blockchain is a **decentralized digital ledger**—think of it as a shared digital notebook copied across thousands of computers. Because everyone has a copy, no single central authority controls the data.
* **How It Works:** New information is grouped into digital "blocks." Each block is locked and linked to the previous one using a **cryptographic hash** (a unique digital fingerprint created by complex math). If someone tries to change old data, the fingerprint breaks, alerting the network. Before a new block is added, the network verifies it using **consensus mechanisms**—automated rules like Proof of Work (PoW) or Proof of Stake (PoS) that ensure all computers agree the transaction is valid.
* **Applications:** Beyond powering cryptocurrencies like Bitcoin, blockchain is used to track products in supply chains, secure patient records in healthcare, and verify digital identities.
* **Advantages:** Because the data is shared and locked with math, blockchain offers high security, transparency (anyone on the network can inspect the records), and true decentralization.
* **Limitations:** The technology still faces major hurdles, including **scalability** (struggling to handle massive numbers of users at once), slower processing speeds than traditional databases, high setup costs, and heavy electricity use in certain networks.

While blockchain provides a tamper-resistant and transparent way to manage digital records, making it faster and more energy-efficient remains a major challenge for developers.

### 4. Constraint Prompt

**Prompt:**

> Summarize the article "The Basics of Blockchain Technology" for undergraduate students.
>
> Follow these constraints:
> - Use 100–120 words.
> - Write in simple English.
> - Include blockchain, blocks, hashing, consensus, applications, benefits, and limitations.
> - Avoid unnecessary details.
> - Do not include information that is not present in the original article.

#### **ChatGPT Output:**

Blockchain is a decentralized digital technology that stores information securely across multiple computers without a central authority. Data is organized into blocks containing transaction details, timestamps, and cryptographic hashes. Hashing connects each block to the previous one, making stored records difficult to change. Consensus mechanisms, such as Proof of Work (PoW) and Proof of Stake (PoS), help verify transactions and maintain agreement across the network. Blockchain is used in cryptocurrencies, healthcare, supply chain management, digital identity, and financial transactions. Its main benefits include security, transparency, decentralization, and traceability. However, it has limitations such as scalability issues, slow transaction processing, high energy consumption in some networks, implementation costs, and privacy concerns.

#### **Gemini Output:**

The Basics of Blockchain Technology explains that blockchain is a decentralized digital ledger that stores information across multiple computers without a central authority. Data is grouped into blocks and linked using cryptographic hashing, which makes previous records difficult to change. Transactions are verified through consensus mechanisms like Proof of Work and Proof of Stake. This technology is used in cryptocurrencies, supply chain management, healthcare, and digital identity. Its main benefits include strong security, transparency, and decentralization. However, blockchain faces significant limitations, such as scalability issues, slower transaction processing, high energy consumption in certain networks, and implementation costs. Overall, while blockchain offers a secure and transparent way to manage digital records, improving its speed and scalability remains a key challenge.

### 5. Output Format Prompt

**Prompt:**

> Act as an academic content summarizer for undergraduate students. Summarize the article "The Basics of Blockchain Technology" in 100–120 words using simple English.
>
> Present the output in the following format:
> - Title
> - Introduction
> - Key Points (bullet points)
> - Conclusion
>
> Include the working, important concepts, applications, advantages, and limitations. Ensure accuracy and avoid unnecessary information.

#### **ChatGPT Output:**

#### The Basics of Blockchain Technology

**Introduction**

Blockchain is a decentralized digital ledger that stores information securely across multiple computers without a central authority.

**Key Points**

- **Working:** Information is stored in blocks linked through cryptographic hashes, making records difficult to change.
- **Consensus:** Proof of Work (PoW) and Proof of Stake (PoS) validate transactions and maintain agreement.
- **Applications:** Used in cryptocurrencies, healthcare, supply chain management, digital identity, and finance.
- **Advantages:** Provides security, transparency, decentralization, and traceability.
- **Limitations:** Faces scalability issues, slow transaction processing, high energy consumption in some networks, implementation costs, and privacy concerns.

**Conclusion**

Blockchain offers secure and transparent record management, but efficiency and scalability remain important challenges.

#### **Gemini Output:**

**The Basics of Blockchain Technology**

**Introduction**
Blockchain is a decentralized digital ledger that stores data across multiple computers without needing a single central authority.

**Key Points**

* **Working & Concepts:** Data is grouped into blocks linked by cryptographic hashes, making past records hard to alter. Networks verify transactions using consensus mechanisms like Proof of Work and Proof of Stake.
* **Applications:** It is used in cryptocurrencies, supply chains, healthcare, and digital identity.
* **Advantages:** Its primary benefits are security, transparency, and decentralization.
* **Limitations:** Major challenges include scalability issues, slow processing speeds, high energy use, and implementation costs.

**Conclusion**
While blockchain provides a secure and transparent way to manage digital records, improving its speed and scalability remains essential.


## CROSS-PLATFORM OBSERVATION

Compare the actual ChatGPT and Gemini responses for each prompt type. Record which platform follows the instructions more accurately, produces clearer summaries, and formats the content more effectively. Do not assign platform rankings or response-speed ratings without testing them.

## Result
Different prompt engineering techniques, including Basic Prompt, Role Prompt, Context Prompt, Constraint Prompt, and Output Format Prompt, were successfully designed and tested using the application of text summarization. The prompts were progressively refined, resulting in improved clarity, relevance, conciseness, and structure of AI-generated summaries. The final combined prompt produced a more accurate, organized, and user-oriented summary according to the specified requirements.
