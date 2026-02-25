# Do Automated LLM Metrics Actually Predict User Satisfaction?

Evaluating whether common offline evaluation metrics for LLM-generated chatbot responses reliably predict what users actually prefer — and where they break down.

## The Problem

Every AI company needs fast, scalable ways to evaluate model quality. But automated metrics don't always agree with human judgment. A response can score well on ROUGE, have perfect grammar, and hit every keyword — yet still feel unhelpful to a real user.

**This notebook investigates**: Which automated metrics are predictive of human satisfaction, which ones are misleading, and how to design an eval pipeline that gets this right.

## Key Findings

- **Specificity** (how concrete and actionable a response is) is the single strongest predictor of user satisfaction
- **Keyword overlap** — a common "sanity check" metric — is nearly useless
- **LLM-as-judge** is decent but systematically biased toward longer responses
- **Metric importance varies by task type**: factual Q&A, creative writing, and advice tasks each need different eval weightings
- **A non-linear ensemble** of cheap automated metrics can match or beat LLM-as-judge alone
- **Creative tasks** show the highest disagreement between automated and human evals, suggesting human-in-the-loop is still necessary for subjective quality

## Run It

```bash
pip install -r requirements.txt
jupyter notebook llm_eval_metrics.ipynb
```

## Practical Takeaway

The goal isn't to replace human evaluation — it's to build automated metrics that reduce the human eval surface area by 80%+ while catching the cases that matter most.

---

**Author**: Muchiri Kahwai | kahwai.muchiri@gmail.com | [LinkedIn](https://linkedin.com/in/muchiri-kahwai)
