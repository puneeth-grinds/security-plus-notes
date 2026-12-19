# Domain 2 - AI Security

The discipline of **identifying and defending against the unique vulnerabilities and attacks that come from AI**.

## 1. Bias and Explainability

**Bias** is when a model gives **unfair, skewed or discriminatory outputs** because the **data it was trained on** was itself unfair or skewed.

### Why bias is a security and business risk

| Risk | What happens |
|---|---|
| **Legal and discrimination risk** | An organization that uses AI to make biased or discriminatory decisions faces **regulatory risk** |
| **Reputational risk** | Major news coverage of biased AI decisions damages the organization's reputation |
| **Attack surface** | An attacker can **exploit the model's bias** to create further attacks |

### Explainability

**Explainability** is being able to clearly explain **why an AI model produced a certain output**.

A **black box model** is one where you can see the **input going in and the output coming out**, but have **very little visibility into what happens in the middle**.

### Addressing the black box problem

| Technique | How it helps |
|---|---|
| **Model documentation** | Records how the model was built, trained and intended to be used |
| **Explainability tools** | Show which factors drove a particular output |
| **Human in the loop** | A person reviews or approves the model's decisions |

🔑 Biased **training data** produces biased **output**. Explainability is how you find out *why*.

> **Exam tip:** "Model treats one group unfairly because of skewed training data" points to bias. "Cannot explain why the model made a decision" points to a black box, and the fix is documentation, explainability tools or human oversight.

## 2. Ethical Considerations

| Principle | What it means |
|---|---|
| **Responsible use** | Deploying AI in ways that **benefit users without causing harm**, by putting **guardrails** in place |
| **Transparency** | Being **open and honest** about how AI is used, **what it was trained on**, and **what its limitations are** |
| **Accountability** | When an AI system makes a mistake, **someone must be responsible** for it |
| **Deepfakes** | AI-generated images or video that **impersonate a real person** |
| **Societal implications** | On social media it becomes **hard to tell what is true** and what is AI-generated |

🔑 AI cannot be held responsible, so **a person or organization always owns the outcome**.

> **Exam tip:** "Who is responsible when the AI gets it wrong" points to accountability. "Disclosing training data and limitations" points to transparency. "Fake video of an executive giving instructions" points to a deepfake.

## 3. Data Loss and Privacy
- Data loss occurs when sensitive information leaks out through AI
- It can occur in two ways:
    1. Model training data - training model with sensitive infromation which the model laters shares with differenrt user 
    2. Models outputs and prompt history - learned from the prompts from different users


Privacy
- How personal data is stored and shared in AI

1. Personally identifianle information - PII
-  Sensitive data that is used for training the model itself 
- With write prompts, model can shgare those infromation 

2. Prompt hostory retention 
- Most AI vendirs like GPT, Claude etc store users conversation to improve models, detect abuse and sell aditional features 

3. User data inference
- Inference attacks where the attackers use the model to gain information about anm specific indiviual opr about the treaionig data 
 