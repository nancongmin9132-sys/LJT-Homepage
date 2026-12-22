---
title: "Composing Parameter-Efficient Modules with Arithmetic Operations"
collection: publications
category: conferences
permalink: /publication/2023-05-26-compounding-pe-modules
excerpt: 'Parameter-efficient fine-tuning (PEFT) methods enable efficient finetuning of large language models by updating a small number of parameters. For example, adapters only update about 1% of the parameters and is faster than fine-tuning in practice. We investigate whether such parametrized modules are composable by employing common arithmetic operations such as addition and multiplication. Surprisingly, we observe promising performance and efficiency gain when composing adapter and soft prompt adapters through addition. We study three interesting questions: How composition should be performed? What happens to the original pre-trained weight distribution after composition? Can all PEFT methods be composed with each other? We provide insights into the answers in theory and empirically on nine diverse datasets. Our method automatically selected from these combinations yields new state-of-the-art results on several language understanding tasks. A further step towards compositional application of PEFT modules is enabling software plugins that can compose into a single consolidated function.'
date: 2023-05-26
venue: 'NeurIPS'
paperurl: ''
citation: "Jinghan Zhang, Shiqi Chen, Junteng Liu, and Junxian He. 2023. **Composing Parameter-Efficient Modules with Arithmetic Operations**. In NeurIPS."
bibtexurl: ''
---
The contents above will be part of a list of publications, if the user clicks the link for the publication than the contents of section will be rendered as a full page, allowing you to provide more information about the paper for the reader. When publications are displayed as a single page, the contents of the above \"citation\" field will automatically be included below this section in a smaller font.