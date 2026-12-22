---
title: "In-Context Sharpness as Alerts: An Inner Representation Perspective for Hallucination Mitigation"
collection: publications
category: conferences
permalink: /publication/2024-07-19-sharpness-alerts
excerpt: 'Large language models (LLMs) often generate erroneous responses due to hallucinations, leading to the proposal of various hallucination detection techniques. Most existing work focuses on training a detector with additional supervision using an annotated dataset, or unsupervisedly relying on internal representations of LLMs for detection. We take a step back and rethink the problem with minimal assumptions about supervision and internal representation. We analyze pre-trained LLMs and find that different queries yield distinct areas within the latent space, which we term in-context sharpness, with sharp regions corresponding to answers aligned with factual knowledge. This suggests that queries with greater factual uncertainty result in lower sharpness and should serve as good hallucination indicators. Inspired by this observation, we introduce the concept of sharpness score for queries and propose a novel in-context distillation approach to teach frozen LLMs how to predict hallucination likelihoods from sharpness scores alone. Extensive experiments demonstrate that our approach effectively improves the factual correctness across various decoding strategies. Meanwhile, prompt engineering also yields performance comparable to our approach at a much lower computational cost.'
date: 2024-07-19
venue: 'ICML'
paperurl: ''
citation: "Shiqi Chen, Miao Xiong, Junteng Liu, Zhengxuan Wu, Teng Xiao, Siyang Gao, and Junxian He. 2024. **In-Context Sharpness as Alerts: An Inner Representation Perspective for Hallucination Mitigation**. In International Conference on Machine Learning."
bibtexurl: ''
---
The contents above will be part of a list of publications, if the user clicks the link for the publication than the contents of section will be rendered as a full page, allowing you to provide more information about the paper for the reader. When publications are displayed as a single page, the contents of the above \"citation\" field will automatically be included below this section in a smaller font.