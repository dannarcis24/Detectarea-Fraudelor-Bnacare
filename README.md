# 💳 Credit Card Fraud Detection using SVM and DNN

[![Python](https://img.shields.io/badge/Python-3.8+-3776AB?style=flat&logo=python&logoColor=white)](https://www.python.org/)
[![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-Latest-F7931E?style=flat&logo=scikit-learn&logoColor=white)](https://scikit-learn.org/)
[![TensorFlow](https://img.shields.io/badge/MLP-Neural%20Network-FF6F00?style=flat&logo=tensorflow&logoColor=white)](https://scikit-learn.org/stable/modules/generated/sklearn.neural_network.MLPClassifier.html)

Acest proiect vizează detectarea tranzacțiilor frauduloase cu cardul de credit utilizând tehnici de **Supervised Learning**. Am comparat două arhitecturi diferite: un model bazat pe vectori suport (**SVM**) și o rețea neuronală profundă (**DNN/MLP**).

## 📌 Obiectivele Proiectului
* **Analiza Exploratorie (EDA):** Identificarea tiparelor în tranzacțiile frauduloase față de cele valide.
* **Echilibrarea Datelor:** Gestionarea dezechilibrului masiv al claselor prin tehnica de *undersampling*.
* **Modelare Comparativă:** Evaluarea eficienței SVM față de o rețea neuronală (MLP) în contextul detecției de anomalii financiare.

---

## 🛠️ Stack Tehnologic & Instalare

### Biblioteci utilizate:
* `pandas`, `numpy` — Procesare și manipulare date.
* `matplotlib`, `seaborn` — Vizualizare grafică.
* `scikit-learn` — Scalare, split date, SVM, MLP și metrici de evaluare.

### Instalare:
```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```
## 📊 Pipeline de Procesare a Datelor

Procesul de pregătire a datelor a inclus următoarele etape esențiale:

* **Vizualizare inițială:** Am analizat distribuția claselor (0: Valid, 1: Fraudă) și am observat un dezechilibru critic, unde majoritatea covârșitoare a tranzacțiilor sunt valide.
* **Scalare:** Atributele `Time` și `Amount` au fost scalate folosind `StandardScaler` pentru a asigura convergența rapidă și stabilitatea modelelor.
* **Undersampling:** Pentru a preveni supra-ajustarea (*overfitting*) pe clasa majoritară, am creat un set de date echilibrat conținând un număr egal de tranzacții valide și frauduloase.

---

## 📈 Rezultate și Evaluare

Performanța modelelor a fost evaluată pe un set de testare reprezentând 20% din datele echilibrate.

### I. SVM (Support Vector Machine)
Modelul SVM cu kernel RBF a demonstrat o precizie excelentă în identificarea fraudelor, minimizând alarmele false.
* **Precision (Frauda):** 0.98
* **Recall (Frauda):** 0.83
* **F1-Score:** 0.90

### II. DNN (Deep Neural Network / MLP)
Rețeaua Neuronală (arhitectură 32-16 neuroni) a oferit un echilibru mai bun între metrici, reușind să detecteze mai multe cazuri reale de fraudă.
* **Precision (Frauda):** 0.96
* **Recall (Frauda):** 0.87
* **F1-Score:** 0.91

---

## 🧠 Concluzii

Deși **SVM** are o precizie aproape perfectă (0.98), **DNN (MLP)** este modelul mai robust în acest scenariu, deoarece obține un scor **Recall** mai mare (0.87 față de 0.83). În domeniul detecției fraudelor, este adesea mai critic să identificăm cât mai multe fraude (Recall ridicat), chiar dacă acest lucru crește ușor riscul unor alarme false.
