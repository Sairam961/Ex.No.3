# Ex.No.3 - Scenario-Based Report Development Utilizing Diverse Prompting Techniques

**DATE:** 26-11-2026  
**REGISTER NUMBER:** 212225040358  

---

## Aim
To write and understand Advanced Prompt Engineering Techniques by designing an AI-powered customer support chatbot using **Straightforward Prompts**, **Tabular Format Prompting**, **Preceding Question Prompting**, and **Missing Word Prompting**, and evaluating the generated outputs.

---

## Scenario / Use Case Explanation
**Use Case:** AI-Powered Customer Support Chatbot  
The objective is to design an intelligent customer service assistant capable of resolving issues related to **product troubleshooting**, **order tracking**, and **general inquiries** (such as returns and warranties). The chatbot must handle diverse customer queries efficiently while maintaining a polite, conversational, and user-friendly tone.

---

## Procedure & Execution

### 1. Straightforward Prompts
**Concept:** Direct, unambiguous instructions without complex constraints, used for handling standard, everyday customer inquiries quickly and clearly.

> **Prompt Used:**  
> "Act as a friendly customer support chatbot for an electronics store. A customer asks: 'What is your return policy for wireless headphones?' Provide a clear, polite, and helpful response in 3 sentences."

**Generated Output:**  
> "Hi there! You can return your wireless headphones within 30 days of delivery for a full refund or exchange, as long as they are in their original packaging and undamaged. Simply visit our online Returns Portal with your order number to generate a free return shipping label. Please let me know if you need help starting your return!"

---

### 2. Tabular Format Prompting
**Concept:** Instructing the AI to organize structured information—such as order tracking statuses or troubleshooting steps—into rows and columns for easy reading.

> **Prompt Used:**  
> "Act as a customer support assistant. Create a Markdown table showing the order tracking status for Order #ORD-8842. Include columns for Stage, Date, Location, and Status across four stages: Order Placed, Shipped, Out for Delivery, and Delivered. Keep the tone helpful and add a brief friendly closing sentence below the table."

**Generated Output:**  

| Stage | Date | Location | Status |
| :--- | :--- | :--- | :--- |
| Order Placed | Nov 22, 2026 | Chennai Warehouse | Completed |
| Shipped | Nov 23, 2026 | Regional Sorting Hub | Completed |
| Out for Delivery | Nov 26, 2026 | Local Delivery Center | In Progress |
| Delivered | Nov 26, 2026 | Customer Address | Expected by 6:00 PM |

> Your package is currently out for delivery and should arrive at your doorstep later today—let me know if you have any questions!

---

### 3. Preceding Question Prompting
**Concept:** Directing the chatbot to ask diagnostic clarifying questions *before* offering a final solution, preventing generic guesses during product troubleshooting.

> **Prompt Used:**  
> "Act as a friendly technical support chatbot. A customer says: 'My new Bluetooth speaker won't turn on.' Before giving a troubleshooting solution, ask 3 short, polite diagnostic questions to identify the root cause. Wait for the user's reply before suggesting fixes."

**Generated Output:**  
> "I'm sorry to hear your Bluetooth speaker isn't turning on—I'd be happy to help you get that sorted out! Before we jump into troubleshooting, could you quickly check a few things for me?  
> 1. Have you charged the speaker for at least 30 minutes using the original charging cable?  
> 2. Do you see any LED indicator lights blinking or glowing when it is plugged into power?  
> 3. Did the speaker recently get exposed to water or suffer an accidental drop?  
>  
> Let me know what you find, and we'll take the next step together!"

---

### 4. Missing Word Prompting
**Concept:** Using fill-in-the-blank style prompts to standardize automated support templates, canned responses, and quick status updates while enforcing consistent brand tone.

> **Prompt Used:**  
> "Act as a customer support AI. Complete the missing words (marked as `___`) in the following customer support response templates so they sound warm, reassuring, and professional. Output only the completed sentences:  
> 1. 'We sincerely ___ for the delay in your shipment and have issued a ___% discount code for your next purchase.'  
> 2. 'To reset your smart watch, press and hold the side button for ___ seconds until the brand ___ appears on the screen.'"

**Generated Output:**  
> 1. "We sincerely **apologize** for the delay in your shipment and have issued a **10%** discount code for your next purchase."  
> 2. "To reset your smart watch, press and hold the side button for **10** seconds until the brand **logo** appears on the screen."

---

## Evaluation of Prompting Techniques

| Prompting Technique | Chatbot Use Case | Effectiveness & Evaluation |
| :--- | :--- | :--- |
| **Straightforward Prompt** | General Policy Inquiries | **High Clarity & Speed:** Delivers immediate, accurate answers for routine FAQs without unnecessary complexity. |
| **Tabular Format Prompt** | Order Tracking Updates | **High Readability:** Eliminates walls of text, allowing customers to scan shipping stages and dates effortlessly. |
| **Preceding Question Prompt** | Product Troubleshooting | **High Accuracy & Relevance:** Prevents generic troubleshooting steps by narrowing down hardware issues first. |
| **Missing Word Prompt** | Standardized Support Replies | **High Consistency:** Ensures uniform, polite brand messaging across repetitive support notifications. |

---

## Conclusion
By combining **Straightforward**, **Tabular Format**, **Preceding Question**, and **Missing Word** prompting techniques, an AI customer support chatbot can adapt its response structure to match the exact needs of each user query—ranging from instant FAQ replies and scannable tracking tables to interactive diagnostic troubleshooting.

## Result
Thus, the scenario-based prompts for the AI-powered customer support chatbot were designed, executed, and evaluated successfully.
