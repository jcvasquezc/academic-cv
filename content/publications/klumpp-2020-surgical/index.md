---
title: Surgical mask detection with deep recurrent phonetic models
authors:
- Philipp Klumpp
- Tomás Arias-Vergara
- me
- Paula Andrea
date: '2020-10-25'
publishDate: '2026-08-10T10:22:36.476049Z'
publication_types:
- paper-conference
publication:
  name: 'INTERSPEECH'

tags:
- COVID
- Pathological Speech Processing
hugoblox:
  ids:
    doi: 10.21437/interspeech.2020-1723
links:
- type: pdf
  url: "https://www.isca-archive.org/interspeech_2020/klumpp20_interspeech.pdf"
abstract: "To solve the task of surgical mask detection from audio recordings in the scope of Interspeech’s ComParE challenge, we introduce a phonetic recognizer which is able to differentiate between clear and mask samples. A deep recurrent phoneme recognition model is first trained on spectrograms from a German corpus to learn the spectral properties of different speech sounds. Under the assumption that each phoneme sounds differently among clear and mask speech, the model is then used to compute frame-wise phonetic labels for the challenge data, including information about the presence of a surgical mask. These labels served to train a second phoneme recognition model which is finally able to differentiate between mask and clear phoneme productions. For a single utterance, we can compute a functional representation and learn a random forest classifier to detect whether a speech sample was produced with or without a mask. Our method performed better than the baseline methods on both validation and test set. Furthermore, we could show how wearing a mask influences the speech signal. Certain phoneme groups were clearly affected by the obstruction in front of the vocal tract, while others remained almost unaffected."
---
