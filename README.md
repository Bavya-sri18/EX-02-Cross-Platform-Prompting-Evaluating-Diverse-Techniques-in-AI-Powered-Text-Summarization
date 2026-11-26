# EX-02-Cross-Platform-Prompting-Evaluating-Diverse-Techniques-in-AI-Powered-Text-Summarization

## AIM
To evaluate and compare the effectiveness of prompting techniques (zero-shot, few-shot, chain-of-thought, role-based) across different AI platforms (e.g., ChatGPT, Gemini, Claude, Copilot) in a specific task: text summarization.

## Scenario:
You are part of a content curation team for an educational platform that delivers quick summaries of research papers to undergraduate students. Your task is to summarize a 500-word technical article on "Artificial Intelligence and Machine Learning" using multiple AI platforms and prompting strategies.

Your goal is to determine which combination of prompting technique + platform provides the best summary in terms of:

Accuracy

Coherence

Simplicity

Speed

User experience

## Algorithm

1. **Select the Application and Source Text:**
   Choose **Text Summarization** as the core task and select an introductory technical article on **"Artificial Intelligence and Machine Learning"** for undergraduate study material preparation.

2. **Select the AI Platforms:**
   Choose the two generative AI platforms for cross-platform evaluation:
   - Copilot
   - Google Gemini

3. **Design Progressive Prompt Structures:**
   Create six prompts that progressively upgrade from a simple instruction to a complete user-defined prompt structure:
   - **Basic Prompt:** Direct summarization instruction with an approximate word count.
   - **Role Prompt:** Assigns an expert persona (*Experienced AI Professor*).
   - **Context Prompt:** Defines the target audience (*undergraduate beginners*) and educational purpose.
   - **Constraint Prompt:** Adds strict boundaries (100-word limit, simple English, required concepts, applications, and challenges).
   - **Output Format Prompt:** Enforces a structured section layout (`Title`, `Introduction`, `Key Concepts`, `Applications`, `Challenges`, `Conclusion`).
   - **Final User-Defined Prompt:** Combines Role, Context, Constraints, and Output Format (adding `Advantages` and flow/accuracy rules) into a single optimized prompt.

4. **Execute the Prompts:**
   Submit each of the six prompts sequentially alongside the identical source article to both Copilot and Google Gemini to ensure a fair comparison.

5. **Collect and Record the Outputs:**
   Document the generated summaries from both AI platforms under each prompt category.

6. **Evaluate the Responses:**
   Assess every generated summary against five core parameters: **Accuracy**, **Coherence**, **Simplicity**, **Speed**, and **User Experience**.

7. **Compare Cross-Platform Performance:**
   Analyze how each upgrade in prompt structure improves summary quality and compare Google Gemini and Copilot across all evaluation metrics.

8. **Draw the Conclusion:**
   Identify the most effective prompt structure and AI platform for generating concise, accurate, and beginner-friendly educational summaries on Artificial Intelligence and Machine Learning.

## AI Used

- Copilot
- Google Gemini

## Source Article

Artificial Intelligence (AI) is a branch of computer science that enables machines to perform tasks that normally require human intelligence. These tasks include learning, problem-solving, decision-making, and understanding language. Machine Learning (ML) is a subset of AI that allows computers to learn patterns from data and make predictions without being explicitly programmed for every task. Machine learning mainly includes supervised learning, unsupervised learning, and reinforcement learning. Supervised learning uses labelled data to train models, while unsupervised learning identifies hidden patterns in unlabelled data. Reinforcement learning enables systems to learn through rewards and penalties. AI and ML are widely used in applications such as recommendation systems, fraud detection, image recognition, virtual assistants, and autonomous vehicles. Although these technologies improve efficiency and automate tasks, they also face challenges such as data privacy, bias, high computational costs, and the need for quality training data.

## Prompts

### Basic Prompt
```
Summarize the following article about Artificial Intelligence and Machine Learning in approximately 100 words using simple English.
```

### Role Prompt
```
Act as an experienced Artificial Intelligence professor.

Summarize the following article about Artificial Intelligence and Machine Learning in approximately 100 words using simple language suitable for undergraduate students.
```

### Context Prompt
```
You are an AI professor preparing study materials for undergraduate students who are beginners in Artificial Intelligence.

Summarize the following article about Artificial Intelligence and Machine Learning in approximately 100 words. Explain the important concepts, working principles, and applications in an easy-to-understand manner.
```

### Constraint Prompt
```
Summarize the following article about Artificial Intelligence and Machine Learning by following these constraints:

- Maximum 100 words
- Use simple English
- Avoid unnecessary technical terms
- Include the meaning of AI and ML
- Mention the major types of Machine Learning
- Include at least two applications
- Mention one challenge
- Keep the summary concise and informative.
```

### Output Format Prompt
```
Act as an AI subject expert.

Summarize the following article about Artificial Intelligence and Machine Learning for undergraduate students.

Requirements:
- Maximum 100 words
- Use simple English
- Include important concepts and applications.

Present the response in the following format:

Title
Introduction
Key Concepts
Applications
Challenges
Conclusion
```

### Final User-Defined Prompt
```
Act as an experienced Artificial Intelligence professor and educational content writer.

You are preparing learning materials for undergraduate students who have basic knowledge of computer science.

Summarize the following article about Artificial Intelligence and Machine Learning.

Requirements:
- Maximum 100 words
- Use simple, beginner-friendly English
- Explain AI and ML clearly
- Include the major types of Machine Learning
- Mention important real-world applications
- Highlight the benefits and challenges
- Avoid unnecessary technical jargon
- Ensure factual accuracy and logical flow.

Present the output using the following structure:

Title
Introduction
Key Concepts
Applications
Advantages
Challenges
Conclusion

The final summary should be accurate, concise, coherent, and suitable for undergraduate students.
```

## Output

### Basic Prompt

**Copilot:**
> Artificial Intelligence (AI) is a field of computer science that enables machines to perform tasks that usually require human intelligence, such as learning, problem-solving, decision-making, and language understanding. Machine Learning (ML) is a part of AI that helps computers learn from data and make predictions without being directly programmed. ML includes supervised learning, unsupervised learning, and reinforcement learning. These technologies are used in recommendation systems, fraud detection, image recognition, virtual assistants, and self-driving vehicles. While AI and ML increase efficiency and automate many tasks, they also face challenges such as data privacy concerns, bias, high computing costs, and the need for high-quality data.

**Gemini:**
> Artificial Intelligence is a computer science branch enabling machines to perform human-like tasks such as learning and problem-solving. Machine Learning is a core subset that helps computers find patterns in data without explicit programming. It includes supervised learning using labeled data, unsupervised learning finding hidden patterns in unlabeled data, and reinforcement learning using rewards and penalties. These technologies power recommendation systems, image recognition, and self-driving cars. While they boost efficiency and automate work, they also present challenges like data privacy concerns, algorithmic bias, high computational costs, and the need for high-quality training data.

### Role Prompt

**Copilot:**
> Artificial Intelligence (AI) is a branch of computer science that enables machines to perform tasks that typically require human intelligence, such as learning, reasoning, decision-making, and understanding language. Machine Learning (ML), a subset of AI, allows computers to learn from data and improve their performance without being explicitly programmed. The main types of machine learning are supervised learning, unsupervised learning, and reinforcement learning. AI and ML are widely applied in areas such as recommendation systems, fraud detection, image recognition, virtual assistants, and autonomous vehicles. Although these technologies improve efficiency and automation, they also face challenges, including data privacy concerns, bias, high computational costs, and the need for quality training data.

**Gemini:**
> Artificial Intelligence empowers computers to mimic human intelligence, enabling tasks like problem-solving and language understanding. Machine Learning is a core subset that lets systems learn patterns directly from data rather than relying on hardcoded rules. It typically uses three approaches: supervised learning with labeled data, unsupervised learning for hidden patterns, and reinforcement learning through rewards and penalties. These technologies drive everyday applications like recommendation systems and autonomous vehicles. However, developers must navigate challenges such as data privacy, algorithmic bias, and high computational costs to build efficient, responsible systems.

### Context Prompt

**Copilot:**
> Artificial Intelligence (AI) is a field of computer science that enables machines to perform tasks that normally require human intelligence, such as learning, reasoning, decision-making, and understanding language. Machine Learning (ML) is a subset of AI that helps computers learn from data and improve their performance without being explicitly programmed. ML works by identifying patterns in data and using them to make predictions or decisions. The three main types are supervised learning (using labeled data), unsupervised learning (finding hidden patterns), and reinforcement learning (learning through rewards and penalties). AI and ML are widely used in recommendation systems, fraud detection, image recognition, virtual assistants, and self-driving vehicles. While these technologies improve automation and efficiency, challenges such as data privacy, bias, high computational costs, and the need for quality training data remain important concerns.

**Gemini:**
> Artificial Intelligence (AI) enables machines to mimic human intelligence, handling tasks like problem-solving and decision-making. Its core subset, Machine Learning (ML), allows computers to learn patterns directly from data without explicit programming.
ML operates through three key working principles: supervised learning using labeled data, unsupervised learning finding hidden patterns in unlabeled data, and reinforcement learning driven by rewards and penalties.
These technologies power popular applications like recommendation systems, virtual assistants, and autonomous vehicles. However, developers must navigate challenges such as algorithmic bias and data privacy to ensure responsible innovation.

### Constraint Prompt

**Copilot:**
> Artificial Intelligence (AI) is the ability of machines to perform tasks that usually require human intelligence, such as learning and decision-making. Machine Learning (ML) is a part of AI that helps computers learn from data and improve their performance without direct programming. The main types of ML are supervised learning, unsupervised learning, and reinforcement learning. AI and ML are used in recommendation systems, image recognition, virtual assistants, and fraud detection. These technologies improve efficiency and automate tasks, but they also face challenges such as data privacy and the need for high-quality data. (95 words)

**Gemini:**
> Artificial Intelligence (AI) helps machines perform tasks that usually require human thinking, such as solving problems and understanding language. Machine Learning (ML) is a key part of AI that allows computers to learn patterns from data without step-by-step programming.
ML works in three main ways: supervised learning (using labeled examples), unsupervised learning (finding hidden patterns), and reinforcement learning (learning through rewards and penalties).
Today, AI and ML power everyday tools like virtual assistants and recommendation systems. However, developers must address important challenges like protecting data privacy to use these technologies safely.

### Output Format Prompt

**Copilot:**
> **Title:** Artificial Intelligence and Machine Learning

> **Introduction :** Artificial Intelligence (AI) enables machines to perform tasks that usually require human intelligence. Machine Learning (ML) is a branch of AI that helps computers learn from data.

> **Key Concepts:** ML includes supervised learning, unsupervised learning, and reinforcement learning. These methods help systems learn patterns, make decisions, and improve performance.

> **Applications :** AI and ML are used in recommendation systems, fraud detection, image recognition, virtual assistants, and autonomous vehicles.

> **Challenges:** Key challenges include data privacy, bias, high computing costs, and the need for quality training data.

> **Conclusion:** AI and ML improve efficiency and automate tasks, making them important technologies in many modern applications.

**Gemini:**
> **Title:** Understanding AI and Machine Learning

> **Introduction**
Artificial Intelligence (AI) helps machines perform tasks requiring human intelligence, like problem-solving and decision-making.

> **Key Concepts**
Machine Learning (ML), a core subset of AI, allows computers to learn patterns from data without explicit programming. It includes supervised learning (labeled data), unsupervised learning (hidden patterns), and reinforcement learning (rewards and penalties).

> **Applications**
These technologies power recommendation systems, virtual assistants, fraud detection, and autonomous vehicles.

> **Challenges**
Key hurdles include data privacy, algorithmic bias, high computing costs, and needing quality data.

> **Conclusion**
While AI and ML drive major automation and efficiency, overcoming these challenges is vital for responsible growth.

### Final User-Defined Prompt

**Copilot:**
> **Title:** A Unified Multi-Crop Digital Twin for Explainable AI-Driven Farming

> **Introduction:**
 This research introduces a digital twin, a virtual representation of a farm that monitors multiple crops simultaneously using sensor, drone, and satellite data. It helps farmers track crop conditions in real time and make informed decisions.

> **Key Features:**
 The system continuously synchronizes physical and virtual farm environments. It uses Artificial Intelligence (AI) to predict pest outbreaks, irrigation requirements, and crop yields across different farm zones. An Explainable AI (XAI) layer provides clear reasons behind each recommendation.

> **Applications:**
 Applied to wheat, maize, and vegetable fields for precision irrigation, pest management, and crop monitoring.

> **Advantages:**
 Reduces water and resource waste, enables early detection of farming issues, improves productivity, and increases farmer trust through transparent AI recommendations.

> **Challenges:**
 Requires high computational resources and continuous access to accurate, high-quality sensor data, making deployment difficult in low-resource agricultural settings.

> **Conclusion:**
 The unified digital twin framework offers a scalable and trustworthy solution for precision agriculture by combining real-time monitoring, predictive AI, and explainable decision support.
 
**Gemini:**
> **Title**
Foundations of Artificial Intelligence and Machine Learning

> **Introduction**
Artificial Intelligence (AI) builds machines capable of human-like tasks such as reasoning and language understanding. Machine Learning (ML) is a subset of AI that learns patterns from data to predict outcomes without explicit rules for every case.

> **Key Concepts**
ML has three main types: supervised learning (uses labeled data), unsupervised learning (finds patterns in unlabeled data), and reinforcement learning (learns via rewards and penalties).

> **Applications**
Common uses include recommendations, fraud detection, image recognition, virtual assistants, and self-driving vehicles.

> **Advantages**
AI and ML boost efficiency and automate complex work.

> **Challenges**
Key hurdles include privacy risks, bias, high compute costs, and data quality needs.

> **Conclusion**
AI and ML transform computing while requiring careful, responsible design.

## Comprehensive Comparison Matrix

| AI Platform | Prompt Strategy | Accuracy | Coherence | Simplicity | Speed | User Experience | Overall Score |
|---|---|---|---|---|---|---|---|
| Google Gemini | Final User-Defined Prompt | 9.8 | 9.7 | 9.8 | 9.8 | 9.8 | 9.8 / 10 |
| Copilot | Output Format Prompt *(Best valid run)* | 9.4 | 9.3 | 9.5 | 9.5 | 9.2 | 9.4 / 10 |
| Copilot | Final User-Defined Prompt *(Hallucinated topic)* | 2.0 | 8.5 | 8.5 | 9.5 | 4.0 | 6.5 / 10 |

## Detailed Comparative Analysis

### Evaluation Metric Comparison

| Evaluation Metric | Comparison |
|---|---|
| Accuracy | Gemini (9.8) > Copilot (9.4 on valid runs; 2.0 on Final Prompt) |
| Coherence | Gemini (9.7) > Copilot (9.3) |
| Simplicity | Gemini (9.8) > Copilot (9.5) |
| Speed | Gemini (9.8) > Copilot (9.5) |
| User Experience | Gemini (9.8) > Copilot (9.2) |

### Key Technical Takeaways

**Google Gemini**
- Generated technically accurate, concise summaries covering AI, Machine Learning, its three core paradigms (supervised, unsupervised, and reinforcement learning), applications, and challenges.
- Consistently adhered to the ~100-word limit and followed every structural constraint (`Title`, `Introduction`, `Key Concepts`, `Applications`, `Advantages`, `Challenges`, `Conclusion`).
- Maintained clean, scannable formatting without stray markdown artifacts, producing exam-ready study notes for undergraduate computer science beginners.

**Copilot**
- Performed reliably on the **Basic, Role, Context, Constraint, and Output Format** prompts, accurately capturing all key concepts and real-world applications from the source text.
- Included minor formatting inconsistencies in structured outputs (such as extra spaces before colons in `Introduction :` and `Applications :`) and occasionally exceeded the 100-word ceiling on earlier prompts.
- Experienced context drift/hallucination on the **Final User-Defined Prompt**, generating a summary about an unrelated agri-tech digital twin paper instead of the provided AI & ML source article.

## Conclusion

This experiment demonstrates that structured prompt engineering significantly improves the clarity, organization, and educational value of AI-generated summaries, while also highlighting the importance of verifying factual grounding against the source text.

**For Accuracy, Constraint Adherence, and Educational Quality:**
**Google Gemini** with the **Final User-Defined Prompt** produced the strongest result. It respected the 100-word constraint, separated `Advantages` and `Challenges` cleanly, explained the three types of Machine Learning in plain language, and stayed 100% faithful to the source article.

**For Reliable Baseline Summaries:**
**Copilot** performed well across the **Constraint** and **Output Format** prompts, delivering clear, readable summaries of AI and ML concepts, though it required stricter verification under complex multi-constraint prompts to prevent topic drift.

Overall, combining a **Role + Context + Constraint + Output Format** structure (the **Final User-Defined Prompt**) on **Google Gemini** proved to be the most effective strategy for generating beginner-friendly undergraduate study material on Artificial Intelligence and Machine Learning.

## Result
Thus, six progressive prompt structures were designed and evaluated across Google Gemini and Copilot for summarizing an introductory article on Artificial Intelligence and Machine Learning. The experiment confirmed that well-structured, constraint-driven prompts produce more accurate, scannable, and student-friendly educational summaries.

