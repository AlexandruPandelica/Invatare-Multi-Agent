# Invatare-Multi-Agent
Detecția pneumoniei din radiografii toracice cu ResNet50 (transfer learning, PyTorch), cu Grad-CAM, TTA și cross-entropy ponderată. Proiect de Deep Learning
# Detecția pneumoniei din radiografii toracice (ResNet50)

Proiect 3.2 – curs Invatare Multi-Agent. Clasificare binară (NORMAL / PNEUMONIA)
cu transfer learning, Grad-CAM, Test-Time Augmentation și cross-entropy ponderată.

**Autor:** [Pandelică Ștefan-Alexandru]

## Rezultate principale (set de test oficial, 624 imagini)

| Configurație | Acuratețe | Sensibilitate | Specificitate | ROC-AUC |
|---|---|---|---|---|
| ResNet50, prag 0,5 | 83,33% | 99,49% | 56,41% | 0,9759 |
| + TTA + prag ales pe validare | 88,30% | 99,74% | 69,23% | 0,9836 |

Pe validare, acuratețea a fost 99,2%. Diferența față de test este discutată în raport.

## Date

Chest X-Ray Images (Pneumonia), Kaggle:
https://www.kaggle.com/datasets/paultimothymooney/chest-xray-pneumonia

## Cum rulezi (Google Colab)

1. Deschide `Pneumonia_Detection_DL.ipynb` în Google Colab.
2. `Runtime → Change runtime type → T4 GPU`.
3. Descarcă dataset-ul de pe Kaggle și urcă `chest_xray.zip` în Google Drive,
   în `MyDrive/proiect_dl/` (zip-ul conține direct folderele `train`, `val`, `test`).
4. Rulează celulele în ordine, de sus în jos. Antrenarea durează ~25 de minute pe T4.
5. Seed fix: 42. Hiperparametrii sunt în dicționarul `CONFIG` și în Tabelul 2 din raport.

## Mediu

Python 3.13, PyTorch 2.14.1, torchvision 0.29.1, scikit-learn 1.6.1, grad-cam 1.5.7.

## Conținut

- `Pneumonia_Detection_DL.ipynb` – codul experimentelor
- `Raport_Tehnic_Pneumonia_DL.docx` – raportul tehnic
- `Prezentare_Pneumonia_DL.pptx` – prezentarea

## Limitări

Un singur seed, împărțire pe imagini (nu pe pacienți), set dintr-o singură instituție
pediatrică. Modelul nu este validat clinic și nu se folosește pentru diagnostic.
