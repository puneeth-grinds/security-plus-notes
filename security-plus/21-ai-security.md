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

**Data loss** happens when sensitive information **leaks out through AI**. It can happen in two ways:

| Route | How it happens |
|---|---|
| **Model training data** | The model is trained on sensitive information and **later shares it with a different user** |
| **Model outputs and prompt history** | The model **learns from the prompts of different users**, and that information can come back out |

### Privacy: how personal data is stored and shared in AI

| Concern | What it means |
|---|---|
| **PII in training data** | **Personally identifiable information** used to train the model itself. With the right prompts, the model can **reveal that information** |
| **Prompt history retention** | Most AI vendors (ChatGPT, Claude and others) **store user conversations** to improve the models, detect abuse and offer additional features |
| **User data inference** | **Inference attacks**: the attacker uses the model to learn information about a **specific individual** or about the **training data** |

🔑 Anything typed into an AI tool may be **stored and reused**. Treat prompts as data leaving your control.

> **Exam tip:** "Employee pastes confidential data into a public AI tool" points to data loss through prompt history. "Attacker queries the model to learn about someone in its training set" points to an inference attack.

## 4. Hallucinations

A model generates **plausible information with full confidence, but the information is wrong**.

| Risk | What happens |
|---|---|
| **Misinformation** | Users are given **wrong information** |
| **Bad code** | The model suggests flawed code or packages that do not exist (e.g. **slopsquatting**) |
| **Bad security advice** | The model gives **incorrect security guidance** |
| **Downstream automation risk** | If the AI **feeds automated tasks**, a hallucination can trigger serious, wrongful actions with no one checking |

### Preventions

| Control | How it helps |
|---|---|
| **RAG** (Retrieval-Augmented Generation) | Grounds answers in **trusted, retrieved source documents** instead of the model's memory alone |
| **Human in the loop** | A person checks the output before it is used or acted on |
| **Output validation** | Automatically checks the output (format, facts, safe values) before it is used |
| **User training** | Teaches users **not to trust AI output blindly** |

🔑 The danger is the **confidence**: a hallucination looks exactly as convincing as a correct answer.

> **Exam tip:** "AI confidently cites a source or package that does not exist" points to a hallucination. "Answers grounded in the company's own documents" points to RAG. "AI output drives an automated action" points to the need for validation or a human in the loop.

## 5. Jail breaking 
- The act of by passing the built in guard reais of a model in order to get it to preoduce coontet or behavior that the modl is desifgned to refuse 

1. Role-play attacks
- The attackers tells the model to be a role ogten a bad one 

2. Hypothertical framing 
- an attacker reframing a bad intent in a fictional way 

3. Prompt obfuscation
0 Attacker ghides the harmfui request inside a differnt lang

4. token splitting and instruction smuggliunhg 
- the attascker vreaks a forbiden word across multiople tokens ides it inside a speiocal character

5. Multi-turen manipulation 
- the attacker will spoend ten or fiffteen trurn gfradually building a rapport or redeidning to shifiting the conversation 

6. 