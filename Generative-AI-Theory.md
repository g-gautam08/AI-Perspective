# Exploring and Evaluating Generative AI

**AI tool used:** ChatGPT (OpenAI)

## Part A — Understanding Generative AI

Use these notes to write one or two sentences per answer in your own words.

1. **Traditional vs. generative AI.** Compare a system designed to classify or predict with one designed to generate new content. Explain what a spam filter returns and what an email-writing assistant returns.
2. **Large language models.** Describe a model trained on large amounts of text that can predict the next token given previous tokens. Examples of families and developers are GPT (OpenAI) and Llama (Meta).
3. **Training and inference.** Training adjusts the model's parameters based on examples. Inference uses the resulting parameters to respond to inputs. Contrast learning text patterns from sample documents with answering a particular question afterward.
4. **Tokens and transformers.** Tokens can be whole words, word pieces, or punctuation. Attention lets a transformer weigh relevant tokens when forming a contextual representation. Try explaining how the words around “bank” help distinguish a riverbank from a financial institution.
5. **Model and application.** Describe what a language model does and what the surrounding application adds. ChatGPT is an example of an application with a chat interface, conversation context, and tools when available.

## Part B — ChatGPT experiments

### 1. Writing

**Prompt:** Write a professional customer service email to someone whose online order is delayed. Acknowledge the inconvenience, explain how to get an update, and keep it under 100 words. Use a calm and empathetic tone. Do not invent a shipping date, reason for the delay, or refund promise.

**ChatGPT output**

> **Subject: Update on your online order**
>
> Hi [Customer Name],
>
> Your order is taking longer than expected. I’m sorry for the delay and any inconvenience it has caused.
>
> You can check the latest status on your order page. If you have questions, reply to this email with your order number and our team can look into it.
>
> Thank you for your patience,
>
> [Customer Service Team]

**Your improvement:** Choose a detail you would add and explain why. Consider whether including a verified tracking link would save the customer time.

### 2. Summarization

**Prompt:** Summarize this passage in exactly three bullet points. Include the complaints, the positive feedback, and management’s goal. Do not add details. “A clothing retailer received an increasing number of customer complaints about incorrect sizing and zipper quality. Customers appreciated the comfortable fabric and fast delivery. Some customers also reported that the product photographs did not accurately represent the actual clothing colors. Management wants to identify the most important issues before planning product improvements.”

**ChatGPT output**

- Complaints increased about sizing and zipper quality. Some customers also reported that the clothing colors differed from the photos.
- Customers liked the comfortable fabric and fast delivery.
- Management wants to prioritize the issues before planning improvements.

**Your accuracy check:** Match each bullet to the passage. Decide whether the summary preserves the difference between the increasing complaints and the color mismatch reported by some customers.

### 3. Data analysis

**Prompt:** For sales changing from 100 to 90 laptops, 80 to 92 tablets, 120 to 96 headphones, and 60 to 66 keyboards, calculate unit changes and percentage changes relative to the previous month. Identify the largest percentage decline and give one limitation.

**ChatGPT output**

| Product | Previous month | Current month | Unit change | Percentage change |
|---|---:|---:|---:|---:|
| Laptop | 100 | 90 | −10 | −10% |
| Tablet | 80 | 92 | +12 | +15% |
| Headphones | 120 | 96 | −24 | −20% |
| Keyboard | 60 | 66 | +6 | +10% |

Headphones had the largest percentage decline at 20%. Two months of sales data show a change, but cannot establish what caused it.

**Independent check to reproduce:** Divide each unit change by its previous-month sales, then multiply by 100. The four checks, in table order, are −10 ÷ 100, 12 ÷ 80, −24 ÷ 120, and 6 ÷ 60. Record your calculation and whether you agree with the output.

### 4. Brainstorming

**Prompt:** Give five low-cost ideas an online clothing retailer can try to reduce sizing complaints. Give one short explanation of the benefit of each idea.

**ChatGPT output**

1. Add garment-specific measurements to each listing so shoppers can compare dimensions before ordering.
2. Show shoppers how to measure a piece of clothing they already own and like.
3. Add fit notes such as “runs small at the waist” after checking samples for that style.
4. Invite buyers to rate whether items run small, true to size, or large so future buyers can compare experiences.
5. Tag returns by sizing reason to identify styles that generate repeated complaints.

**Your choice:** Pick the idea you would try first. Explain what makes it practical for a small retailer and how you would tell whether it helped.

### 5. Reasoning and information retrieval

**Prompt:** Give two possible reasons an online retailer’s sales might decline. Identify one kind of evidence that could test each explanation and one reliable source for checking whether sales changed across the wider retail sector. Label the reasons as hypotheses.

**ChatGPT output**

| Possible explanation | Evidence to test it |
|---|---|
| Popular items went out of stock. | Compare daily inventory records and sales for those items before, during, and after stockouts. |
| Fewer shoppers reached the website after a marketing change. | Compare site visits by traffic source and conversion rates before and after the change. |

Both are hypotheses. The U.S. Census Bureau’s retail sales report can help check whether broader retail sales also moved during the period. Company records are needed to investigate the retailer’s actual cause. [U.S. Census Bureau retail sales report](https://www.census.gov/retail/sales.html)

## Part C — Evaluate the data analysis response

Write your evaluation using these checks.

1. **Accuracy.** Which figures did you recompute from the original table, and what results did you get?
2. **Context and relevance.** Did the response deliver the requested unit changes, percentage changes, largest decline, and a limitation?
3. **Limitations.** Explain what the comparison leaves out. For example, unit sales can fall even while revenue rises if the selling price increases.
4. **Hallucinations and verification.** Check the arithmetic and whether the response introduced a cause or any numbers absent from the prompt. What gave you confidence in the result?
5. **Human judgment.** State what records you would check before making a business decision. Explain what those records could tell you that two months of unit sales cannot.

## Part D — How ChatGPT works

### 1. Identify the system

**Reference notes:** ChatGPT is an OpenAI application for conversational tasks such as answering questions, drafting, and analyzing information. GPT is an OpenAI model family. The exact model used in this interaction was not independently confirmed. Explain the application’s purpose in your own words.

### 2. Explain the technology

| Stage or component | Notes for your explanation |
|---|---|
| Training | The model adjusts parameters while learning patterns from many examples. |
| Post-training | Additional training can improve how the model follows instructions and responds to feedback. |
| Inference | The trained model uses the supplied context to generate a response token by token. |
| Context | The application can supply instructions, earlier messages, and relevant material with the current prompt. |
| External tools or data | The application can make tools available, such as search or a calculator, and pass results into the model’s context. |

[OpenAI overview of how ChatGPT and its foundation models are developed](https://openai.com/policies/how-chatgpt-and-our-foundation-models-are-developed/)

### 3. System diagram

```mermaid
flowchart TD
    A["User prompt"] --> B["ChatGPT application"]
    C["Instructions and conversation context"] --> B
    B --> D["Language model"]
    B --> E["External tools if needed"]
    E -->|"Tool results"| B
    D --> F["Generated response"]
    F --> G["Human review"]
```

### 4. Foundation model, LLM, and application

**Reference notes:** A foundation model is trained broadly enough to be adapted to multiple tasks. An LLM focuses on language and can be a type of foundation model. An AI application combines a model with an interface and may add instructions, tools, or other features. Explain how a retail support application could feed an order status from a verified database into a model that drafts a reply for a person to review.
