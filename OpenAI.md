# Pricing
https://openai.com/pricing

# Estimation of GPT-3 base models size:
From: https://blog.eleuther.ai/gpt3-model-sizes/
* OpenAI hasn't officially said anything about their API model sizes, which naturally leads to the question of just how big they are. Thankfully, we can use [eval harness](https://github.com/EleutherAI/lm-evaluation-harness) to evaluate the API models on a bunch of tasks and compare to the figures in the GPT-3 paper.
* Ada, Babbage, Curie and Davinci line up closely with 350M, 1.3B, 6.7B, and 175B respectively. Obviously this isn't ironclad evidence that the models are those sizes, but it's pretty suggestive.

# Embedding
Main page: https://platform.openai.com/docs/guides/embeddings/what-are-embeddings

* New Ada-002 model; from: https://openai.com/blog/new-and-improved-embedding-model
* The new model, text-embedding-ada-002, replaces five separate models for text search, text similarity, and code search, and outperforms our previous most capable model, Davinci, at most tasks, while being priced 99.8% lower.
* Evaluated performance based on methods in [Text and Code Embeddings by Contrastive Pre-Training](https://arxiv.org/abs/2201.10005)

# Fine Tuning
https://platform.openai.com/docs/guides/fine-tuning
