# Tema 8 - Inferenta Bayesiana cu PyMC

## Exercitiul 1 - Estimarea ratelor zilnice de conversie

### a) Construirea modelului

Am construit un model Bayesian pentru estimarea probabilitatilor de conversie din cele sapte zile, folosind distributiile Beta(2, 2) si Binomiala. Am generat 8000 de extrageri din distributia a posteriori.

### b) Distributiile a posteriori

| Ziua | Frecventa observata | Media a posteriori | HDI 95% |
| --- | ---: | ---: | --- |
| 1 | 10.00% | 11.5% | [5.8%, 17.6%] |
| 2 | 12.50% | 13.7% | [8.2%, 20.0%] |
| 3 | 13.33% | 14.3% | [8.9%, 19.9%] |
| 4 | 5.56% | 7.5% | [2.7%, 12.8%] |
| 5 | 12.50% | 13.2% | [8.7%, 17.8%] |
| 6 | 10.91% | 12.3% | [6.7%, 18.4%] |
| 7 | 13.85% | 14.9% | [9.2%, 21.3%] |

Rata medie este de 12.5%, cu HDI de 95% [10.5%, 14.7%]. Ziua 4 are cea mai mica medie a posteriori, iar ziua 7 cea mai mare.

### c) Compararea ratelor zilnice

Mediile a posteriori sunt mai mari decat frecventele observate, datorita influentei distributiei a priori Beta(2, 2). In 5844 dintre cele 8000 de extrageri, ziua 4 are rata minima. Probabilitatea estimata este de 73.05%.

### d) Rata ponderata

Rata ponderata este de 12.8%, cu HDI de 95% [10.8%, 14.9%]. Aceasta este putin mai mare decat rata medie (12.5%), deoarece acorda o importanta mai mare zilelor cu mai multi vizitatori.

### e) Distributia predictiva

Pentru 150 de vizitatori noi, folosind rata din ziua 7, numarul mediu de achizitii este de aproximativ 22.39, iar probabilitatea de a obtine cel putin 20 de achizitii este de aproximativ 65.77% (valori teoretice Beta-Binomiale de referinta, nu rezultatele exacte ale simularii).

## Exercitiul 2 - Detectarea schimbarilor in intensitatea traficului

### a) Construirea modelului

Am construit un model Bayesian pe baza datelor din fisierul `traffic.csv`. Modelul foloseste distributii uniforme discrete pentru momentele de schimbare, distributii Gamma(2, 0.1) pentru intensitati si distributia Poisson pentru numarul de masini observate.

Distributia Gamma a fost aleasa deoarece intensitatile sunt pozitive. Media sa este 20, iar varianta este 200, ceea ce permite o gama larga de intensitati posibile.

### b) Estimarea parametrilor

**Momentele cele mai probabile ale schimbarilor**

| Moment | Mod (minute) | Ora |
| --- | ---: | --- |
| tau1 | 186 | 07:06 |
| tau2 | 253 | 08:13 |
| tau3 | 722 | 16:02 |
| tau4 | 893 | 18:53 |

**Intensitatile estimate (masini/minut)**

| Regim | Mod | Media | HDI 95% |
| --- | ---: | ---: | --- |
| 1 | 12.246 | 12.238 | [11.743, 12.748] |
| 2 | 17.871 | 17.949 | [16.891, 18.955] |
| 3 | 13.032 | 12.992 | [12.658, 13.320] |
| 4 | 14.728 | 14.761 | [14.163, 15.336] |
| 5 | 10.190 | 10.173 | [9.826, 10.526] |

Cel mai intens regim este al doilea, cu aproximativ 17.95 masini/minut, iar cel mai putin intens este ultimul, cu aproximativ 10.17 masini/minut. Modurile si mediile sunt apropiate.

### c) Sensul schimbarilor

Toate cele 8000 de extrageri respecta sensurile anticipate ale schimbarilor (crestere, scadere, crestere, scadere). Probabilitatea estimata este de 100%, fara a implica o certitudine absoluta.

### d) Evolutia intensitatii traficului

Graficul evidentiaza cele cinci regimuri de trafic. Banda HDI de 95% este mai larga in apropierea momentelor de schimbare, din cauza incertitudinii privind aceste momente. Banda descrie incertitudinea intensitatii estimate, nu variabilitatea observatiilor.

### e) Verificarea predictiva

Distributia predictiva este apropiata de distributia datelor observate. Banda predictiva este mai larga decat banda HDI a intensitatii, deoarece include si variabilitatea numarului de masini. Pe baza graficelor, modelul Poisson cu cinci regimuri reproduce satisfacator evolutia si variabilitatea globala a traficului observat.

## Biblioteci utilizate

PyMC, ArviZ, NumPy, Pandas, Matplotlib si SciPy.


