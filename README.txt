MedNER 26-27 - Z1 eta Z2 (MedMentions full)

EXEKUZIO-ORDENA (Google Colab, T4 GPU, Google Drive muntatuta)
1. 00_datuak.ipynb  - datuak deskargatu eta BIO formatura bihurtu
2. 01_Z1.ipynb      - Z1: bert-base-cased vs BiomedBERT (MED)
3. 02_Z2.ipynb      - Z2: G1/G2/G3 (BiomedBERT) eta 3 hazien gelaxka (azkena)

HAZIAK
- Entrenamendu guztiak: 42 hazia.
- Z2 kolapsatutako konparazioa (aldea < 1 F1): 42, 43 eta 44 haziak.

LIBURUTEGIEN BERTSIOAK
- Python 3.13 (Colab)
- torch: TODO
- transformers: TODO
- datasets: TODO
- seqeval: TODO
