# Auto Tagging Support Tickets using LLM

## Objective
Automatically classify support tickets into categories using a Large Language Model with zero-shot and few-shot learning techniques.

## Model Used
facebook/bart-large-mnli (Hugging Face Transformers)

## Methodology
- Zero-shot classification
- Multi-label prediction
- Ranking top 3 tags with confidence scores
- Few-shot prompt comparison

## Categories
- Billing Issue
- Technical Problem
- Account Access
- Feature Request
- Complaint
- Refund Request
- Subscription Cancellation

## Key Observations
- Zero-shot learning produced strong classification performance.
- Few-shot prompting slightly altered confidence scores.
- LLM-based classification removes need for labeled training dataset.

## Conclusion
This project demonstrates how LLMs can automate support ticket tagging efficiently using transformer-based zero-shot learning.
