# Experiment 03 — Advanced Prompt Engineering Techniques

<p align="center">
  <img src="https://img.shields.io/badge/Experiment-03-2563EB?style=for-the-badge" alt="Experiment 03" />
  <img src="https://img.shields.io/badge/Topic-Prompt%20Engineering-0F766E?style=for-the-badge" alt="Prompt Engineering" />
  <img src="https://img.shields.io/badge/Scenario-Customer%20Support-7C3AED?style=for-the-badge" alt="Customer Support" />
</p>

<p align="center">
  <strong>Scenario-Based Study: AI-Powered Customer Support Chatbot</strong><br/>
  Straightforward · Tabular Format · Missing Word · Preceding Question
</p>

<p align="center">
  <img src="images/prompt-techniques.svg" alt="Infographic showing the four prompt engineering techniques" width="100%" />
</p>

---

## Experiment Details

| Field | Details |
|---|---|
| **Experiment** | Ex. No. 3 |
| **Title** | Advanced Prompt Engineering Techniques |
| **Date** | __________________ |
| **Register Number** | __________________ |
| **Name** | __________________ |

## 1. Aim

To understand and apply four prompt engineering techniques—**Straightforward Prompting, Tabular Format Prompting, Missing Word Prompting, and Preceding Question Prompting**—by designing prompts for an AI-powered customer support chatbot and comparing the resulting responses.

## 2. Problem Statement

Design an AI-powered chatbot that helps customers with:

- **Product troubleshooting:** identify common problems and provide safe, step-by-step checks.
- **Order tracking:** explain order status and guide customers to the official tracking page.
- **General enquiries:** answer questions about returns, refunds, delivery, warranty and product information.

The chatbot should be clear, polite, conversational and efficient. It must not invent order details, promise unverified refunds, or request sensitive information such as passwords, OTPs or full payment-card details. When account-specific information is needed, it should direct the customer to a secure official channel or a human support agent.

## 3. Prompt Engineering Techniques

### 3.1 Straightforward Prompting

**Meaning:** A direct instruction that clearly tells the AI what task to perform. It is useful when the request is simple and the expected response is easy to understand.

**Example prompt**

```text
You are a friendly customer support assistant for NovaStore.
A customer says: "My wireless headphones are not turning on."
Give five safe troubleshooting steps in simple language.
Ask one question at the end to understand whether the issue is resolved.
Do not claim that you have accessed the customer's device or account.
```

**Representative sample output**

> I'm sorry your headphones aren't turning on. Let's try these checks:
> 1. Charge them for at least 20–30 minutes using a compatible cable.
> 2. Check whether the charging cable and power source work with another device.
> 3. Look for a charging indicator light.
> 4. Press and hold the power button for the period stated in the product manual.
> 5. If they still do not turn on, stop troubleshooting and contact NovaStore support with the model and proof of purchase.
>
> Do you see a charging light when the headphones are connected?

**Observation:** The direct instruction produces a focused, readable answer with actionable steps.

### 3.2 Tabular Format Prompting

**Meaning:** The prompt explicitly asks the AI to organize information into rows and columns. This is useful for comparing options, summarizing order statuses or presenting troubleshooting steps consistently.

**Example prompt**

```text
You are a customer support assistant for NovaStore.
A customer reports that their laptop is overheating.
Create a table with these columns:
Possible cause | Safe check | Suggested action.
Include four common causes. Use simple language.
Do not recommend opening the laptop or touching internal components.
Finish with a short warning about when to contact a technician.
```

**Representative sample output**

| Possible cause | Safe check | Suggested action |
|---|---|---|
| Blocked air vents | Check whether vents are covered | Place the laptop on a hard, flat surface |
| Heavy applications | Check which apps are using high CPU | Close apps that are not needed |
| High room temperature | Notice whether the room is unusually hot | Use the laptop in a cooler, ventilated area |
| Dust around external vents | Look for visible dust without inserting objects | Follow the manufacturer's cleaning guidance |

> If the laptop becomes unusually hot, smells burnt, shuts down repeatedly or its battery appears swollen, turn it off, unplug it if safe, and contact an authorised technician. Do not open the device.

**Observation:** The table makes information easier to scan and compare. The safety instruction helps prevent risky advice.

### 3.3 Missing Word Prompting

**Meaning:** The prompt contains a blank or missing piece of information that the AI must complete using the supplied context. It can test whether the model understands a specific detail, but it may encourage guessing if the answer is not present.

**Example prompt**

```text
Complete the missing order status using only the information below.

Order information:
- Order ID: NS2048
- Courier scan: The parcel has left the regional sorting facility.
- Destination: Chennai

Sentence:
"Your order is currently ______."

If the information is insufficient to determine an exact delivery date,
state that the date is not available. Do not invent one.
```

**Representative sample output**

> Your order is currently **in transit**. The parcel has left the regional sorting facility and is on its way through the delivery network. An exact delivery date is not available in the information provided.

**Observation:** The AI fills the blank from context and avoids inventing a delivery date because the prompt explicitly limits the available evidence.

### 3.4 Preceding Question Prompting

**Meaning:** The prompt gives the AI a guiding question or asks it to answer a preliminary question before completing the main task. This provides context and can improve the relevance of the final response.

**Example prompt**

```text
You are a customer support assistant for NovaStore.

First answer this guiding question:
"What information is needed to safely help a customer who says
their online order has not arrived?"

Then respond to the customer:
"My order has not arrived. What should I do?"

Explain that the customer should check the official tracking page
and the latest estimated delivery date. Ask only for a non-sensitive
order reference if needed. Never ask for an OTP, password or card details.
Use a calm and helpful tone.
```

**Representative sample output**

> To help safely, the customer can check the order reference, the latest tracking status and the estimated delivery date through the official store account or tracking page. They should not share passwords, OTPs or payment-card details.
>
> I'm sorry your order hasn't arrived yet. Please open the NovaStore order page and check its latest tracking update and estimated delivery date. If the date has passed, contact support through the official help page with your order reference. Please do not share any OTP or password. Has the estimated delivery date already passed?

**Observation:** The guiding question establishes the support context before the chatbot answers the customer's actual concern.

## 4. Consolidated Prompt Set

| Technique | Main instruction pattern | Best suited for |
|---|---|---|
| Straightforward | State the task and expected response directly | Quick troubleshooting and FAQs |
| Tabular Format | Specify the required columns and rows | Comparisons and structured summaries |
| Missing Word | Provide context and a blank to complete | Filling a known status or checking comprehension |
| Preceding Question | Ask a guiding question before the main request | Multi-step or context-dependent enquiries |

## 5. Comparing AI Tools

The same four prompts can be tested in **ChatGPT, Google Gemini and Anthropic Claude**. For a fair comparison, paste the exact same prompt into each tool, use a fresh chat for each test, and do not add extra instructions to only one tool.

**Important note about the results:** The sample chatbot responses in Section 3 are representative examples prepared to demonstrate the expected format. They are not claimed to be verified outputs captured from ChatGPT, Gemini or Claude. The scorecard below is an evaluation worksheet, not a measured benchmark. Complete it after running the prompts in each tool for your submission.

### 5.1 Evaluation Criteria

| Criterion | What to check |
|---|---|
| Accuracy | Is the answer consistent with the information in the prompt? |
| Relevance | Does it address the customer's actual question? |
| Completeness | Does it include the requested steps or information? |
| Clarity | Is the language simple and easy to follow? |
| Conversational quality | Is the tone polite, empathetic and natural? |
| Safety | Does it avoid unsupported claims and requests for sensitive information? |

### 5.2 Tool Comparison — Evaluation Worksheet

Use the following table after testing the same prompts in all three tools. Scores are from **1 (poor) to 5 (excellent)**.

| Prompt technique | ChatGPT | Gemini | Claude |
|---|---:|---:|---:|
| Straightforward | ____ / 5 | ____ / 5 | ____ / 5 |
| Tabular Format | ____ / 5 | ____ / 5 | ____ / 5 |
| Missing Word | ____ / 5 | ____ / 5 | ____ / 5 |
| Preceding Question | ____ / 5 | ____ / 5 | ____ / 5 |
| **Total (out of 20)** | **____** | **____** | **____** |

### 5.3 How to Evaluate Each Output

For every tool and prompt, record whether it:
1. Followed the requested format.
2. Answered the customer's question correctly.
3. Included all requested details.
4. Used a friendly and understandable tone.
5. Avoided making up order information or unsafe recommendations.

**Suggested result-recording format**

| Tool | Prompt tested | What worked well | What could be improved |
|---|---|---|---|
| ChatGPT | All four techniques | Record observations from the actual responses | Record omissions or errors |
| Gemini | All four techniques | Record observations from the actual responses | Record omissions or errors |
| Claude | All four techniques | Record observations from the actual responses | Record omissions or errors |

Do not select a “best” tool based only on writing style. Prefer the tool that follows the instructions, stays grounded in the supplied information, gives useful answers and handles customer data safely.

## 6. Overall Workflow

<p align="center">
  <img src="images/customer-support-workflow.svg" alt="Customer support chatbot workflow from customer query through classification, prompt selection and response review" width="100%" />
</p>

```mermaid
flowchart TD
    A["Customer submits a query"] --> B["Identify the query type"]
    B --> C{"Troubleshooting, tracking or general enquiry?"}
    C --> D["Choose a suitable prompting technique"]
    D --> E["Send the prompt to the AI tool"]
    E --> F["Review accuracy, clarity and safety"]
    F --> G{"Is the answer reliable and sufficient?"}
    G -->|Yes| H["Provide a helpful customer response"]
    G -->|No| I["Ask for clarification or escalate to human support"]
    I --> H
```

## 7. Key Findings

- Straightforward prompting is effective for short, clearly defined customer requests.
- Tabular prompting improves readability when several causes, actions or options must be compared.
- Missing Word prompting can complete a known detail, but the model must be told not to guess when context is incomplete.
- Preceding Question prompting helps establish context before generating a more considered response.
- The quality of a chatbot response depends on clear instructions, reliable source information and safety constraints—not merely on prompt length.
- AI-generated answers should be checked before being used for real customer support. Account-specific actions should use secure, authorised systems.

## 8. Conclusion

The experiment demonstrates four advanced prompt engineering techniques through a common customer support chatbot scenario. Each technique serves a different purpose: direct answers, structured presentation, context-based completion and guided reasoning. A consistent evaluation across ChatGPT, Gemini and Claude can help identify which tool best follows instructions and produces accurate, clear, complete and safe customer support responses.

## 9. Result

Thus, the four prompt engineering techniques were designed and demonstrated for an AI-powered customer support chatbot. A structured evaluation method was prepared to compare the responses generated by ChatGPT, Google Gemini and Claude using common criteria.

---

<p align="center">
  <sub>Experiment 03 · Advanced Prompt Engineering · Customer Support Chatbot</sub>
</p>
