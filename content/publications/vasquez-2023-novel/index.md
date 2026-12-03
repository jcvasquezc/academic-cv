---
title: 'Novel speech recognition systems applied to forensics within child exploitation:
  Wav2vec2. 0 vs. whisper'
authors:
- me
- Aitor Álvarez Muniain
date: '2023-01-01'
publishDate: '2026-08-10T10:22:36.135501Z'
publication_types:
- article-journal
publication:
  name: 'Sensors'

peer_reviewed: true
open_access: true

funding: 
  - funder: European Commission
    grant: GRACE (8833417)

abstract: The growth in online child exploitation material is a significant challenge for European Law Enforcement Agencies (LEAs). One of the most important sources of such online information corresponds to audio material that needs to be analyzed to find evidence in a timely and practical manner. That is why LEAs require a next-generation AI-powered platform to process audio data from online sources. We propose the use of speech recognition and keyword spotting to transcribe audiovisual data and to detect the presence of keywords related to child abuse. The considered models are based on two of the most accurate neural-based architectures to date -  Wav2vec2.0 and Whisper. The systems were tested under an extensive set of scenarios in different languages. Additionally, keeping in mind that obtaining data from LEAs are very sensitive, we explore the use of federated learning to provide more robust systems for the addressed application, while maintaining the privacy of the data from LEAs. The considered models achieved a word error rate between 11% and 25%, depending on the language. In addition, the systems are able to recognize a set of spotted words with true-positive rates between 82% and 98%, depending on the language. Finally, federated learning strategies show that they can maintain and even improve the performance of the systems when compared to centralized trained models. The proposed systems set the basis for an AI-powered platform for automatic analysis of audio in the context of forensic applications of child abuse. The use of federated learning is also promising for the addressed scenario, where data privacy is an important issue to be managed.

tags:
- Automatic Speech Recognition
- Keyword spotting
- Digital Security
- Federated Learning

featured: false


hugoblox:
  ids:
    doi: 10.3390/s23041843

links: 
- type: pdf
  url: "https://www.mdpi.com/1424-8220/23/4/1843/pdf"
- type: source
  url: https://www.mdpi.com/1424-8220/23/4/1843



# Associated Projects (optional).
#   Associate this publication with one or more of your projects.
#   Simply enter your project's folder or file name without extension.
#   E.g. `internal-project` references `content/projects/internal-project/index.md`.
#   Otherwise, set `projects: []`.
projects:
 - GRACE

---
