<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=27&duration=3000&pause=1000&color=F7B801&center=true&vCenter=true&width=800&lines=Hi%2C+I'm+Youssra+Abouelmawahib;Deep+Learning+%7C+Sequence+Models+%7C+AI+for+Biology" alt="Typing SVG" />

*M2 Data Science (research track) @ Nantes Université – Polytech Nantes*

[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:youssra.abouelmawahib.19999@gmail.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/youssra-abouelmawahib-026b04404/)

![Profile views](https://komarev.com/ghpvc/?username=youssra-abouelmawahib&label=Profile%20views&color=F7B801&style=for-the-badge)

</div>

---

## About me

I work on **sequence models** — transformers trained to predict what comes next, or what was hidden. Most of my projects so far have been about user behaviour. I'm now moving that same toolkit toward **biological sequences**, where the hidden token is an amino acid and the question is what a protein does.

What I care about is not running a model but testing it honestly: choosing the right baseline, finding where the evaluation flatters the result, and understanding where the model fails.

Background: engineering degree in Information Systems & Big Data (ENSA Berrechid) · MITx MicroMasters in Statistics and Data Science · ML engineering internship at UM6P (LLM serving) · 18 months as a data analyst · Climate Change AI Summer School 2024.

🎯 **Looking for a 6-month research internship from February 2027 — machine learning for biology, drug discovery, or AI for science.**

---

## Projects

### 🧬 [Protein Thermostability from ESM-2 Embeddings](https://github.com/youssra-abouelmawahib/esm2-thermostability)
Predicting protein melting temperature from sequence with a frozen protein language model, and measuring how much apparent accuracy comes from **homology leakage**.

- Same data, same model, two splits: random versus held-out similarity clusters. Spearman fell from **0.412 to 0.360**.
- The gap is smaller than I expected, and the cluster-size distribution explains why — which turns it into a testable prediction for the full dataset.
- Includes a masked-residue scan: ESM-2's own training objective, read as a prior over sequences.

`PyTorch` `ESM-2` `Protein Language Models` `Evaluation Design`

### 🔁 Transformer-Based Sequential Recommendation — *in progress*
Implementing SASRec and BERT4Rec in PyTorch for next-item prediction on MovieLens-1M, compared with GRU4Rec and popularity baselines (HR@10, NDCG@10).

BERT4Rec is trained by masking items in a sequence and predicting them — the same objective that protein language models use on amino acids. This project is where that intuition came from.

`PyTorch` `Transformers` `Masked Modeling` `Recommender Systems`

### 🔎 Two-Tower Hybrid Recommender for Cold-Start Items — *in progress*
Two-tower retrieval combining collaborative signals with transformer item embeddings, plus a cross-encoder re-ranking stage, evaluated against matrix factorization on items the model has never seen.

`PyTorch` `Sentence-Transformers` `FAISS` `Retrieval`

### 🔬 VISAtlas — Research Paper Reproduction
Reproduced **VISAtlas**, a system that uses neural image embeddings to search large visualization collections.
- Ran and debugged the authors' implementation, then tested it on new image inputs.
- Studied how CNN embeddings, cross-entropy and triplet loss shape similarity retrieval.
- Analyzed practical limitations and how the experiments support the paper's conclusions.

`Python` `CNN Embeddings` `Representation Learning`

---

## Toolkit

<div align="center">

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging%20Face-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Spark](https://img.shields.io/badge/Spark-E25A1C?style=for-the-badge&logo=apachespark&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=postgresql&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)

</div>

**Currently learning:** protein language models (ESM) · structure prediction and co-folding (AlphaFold 3) · generative models for design — diffusion, normalizing flows, flow matching · graph neural networks

---

## GitHub Stats

<div align="center">

<img height="165" src="https://github-readme-stats.vercel.app/api?username=youssra-abouelmawahib&show_icons=true&include_all_commits=true&count_private=true&hide_border=true&theme=transparent&title_color=F7B801&icon_color=F7B801" alt="GitHub stats" />
<img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=youssra-abouelmawahib&layout=compact&langs_count=6&hide_border=true&theme=transparent&title_color=F7B801" alt="Top languages" />

<img src="https://streak-stats.demolab.com?user=youssra-abouelmawahib&hide_border=true&theme=transparent&ring=F7B801&fire=F7B801&currStreakLabel=F7B801" alt="GitHub streak" />

</div>

---

<div align="center">

📧 [Email](mailto:youssra.abouelmawahib.19999@gmail.com) &nbsp;•&nbsp; 💼 [LinkedIn](https://www.linkedin.com/in/youssra-abouelmawahib-026b04404/)

</div>
