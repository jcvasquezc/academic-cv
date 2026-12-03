---
title: Comparison of Named Entity Recognition Methods on Real-World and Highly Imbalanced
  Business Document Datasets
authors:
- S.A. Moreno-Acevedo
- me
- J.R Orozco-Arroyave
date: '2022-01-01'
publishDate: '2026-08-10T10:22:36.400846Z'
publication_types:
- paper-conference
publication:
  name: "Applied Computer Sciences in Engineering: 9th Workshop on Engineering Applications, WEA 2022, Bogotá, Colombia, November 30--December 2, 2022, Proceedings"
tags:
- Natural Language Processing
- Named Entity Recognition
hugoblox:
  ids:
    doi: 10.1007/978-3-031-20611-5_4
abstract: "Named Entity Recognition (NER) is a topic of natural language processing that has gained interest in the research community for its applications in different areas, especially industrial environments where the analysis of business documents is very important. Different methods proposed for NER are usually tested in benchmark databases, which gives several advantages to the evaluated methods including a large number of samples with a low number of entities to recognize, and an “artificially” created balance in the dataset. This paper compares and analyzes several models for NER on data collected from real business processes. In the addressed scenarios, the number of samples is limited and there is a large number of imbalanced entities in the documents. Two scenarios are considered for the proposed comparison: (1) a set of German legal documents from court decisions, and (2) a set of Spanish business documents related to the company’s registration at the Colombian chamber of commerce. Both scenarios are evaluated using state-of-the-art methods such as conditional random fields, bidirectional long-short term memory networks, and Transformers. The results in both scenarios indicated that architectures based on Transformers outperformed architectures based on conditional random fields and recurrent neural networks. Additionally, we observed that the performance to accurately recognize certain entities highly depends on different criteria such as the number of available tokens per entity, the average length of the entities within the document, and most importantly on the semantic similarity that exists among tokens per entity and the rest of the document."
---
