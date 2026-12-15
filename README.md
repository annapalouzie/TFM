
# TFM

Aquest projecte és un Treball Final del Màster de Ciència de Dades de la UOC. L'objectiu d'aquest treball és crear un sistema d'alertes per risc de col·lisió entre vehicles propers.

Aquest projecte ha estat realitzat a l'entorn de Kaggle. Tant el conjunt de dades original com els fitxers processats són públics i es descarreguen automàticament mitjançant kagglehub des del dataset https://www.kaggle.com/datasets/annapalouzi/bcn-sumo-net. De la mateixa manera, els Notebooks d'aquest repositori estan publicats a Kaggle i es poden accedir mitjançant els enllaços:
- https://www.kaggle.com/code/annapalouzi/01-eda-neteja
- https://www.kaggle.com/code/annapalouzi/02-map-matching
- https://www.kaggle.com/code/annapalouzi/03-risc-validacio


## Autora

Anna Palouzié Benedé


## Estructura del repositori

L'estructura del repositori és la següent:
- output:
  - prediccions_detall_test.csv
  - resum_comparativa_horitzons.csv
  - resum_metriques_imm.csv
- 01_EDA_neteja.ipynb
- 02_Map_Matching.ipynb
- 03_risc_validacio.ipynb
- LICENSE
- requirements.txt

01_EDA_neteja.ipynb, 02_Map_Matching.ipynb i 03_risc_validacio.ipynb són els 3 fitxers de codi. A la carpeta `output` es troben els fitxers de sortida del Notebook 03_risc_validacio.ipynb.




## Execució local

Per poder executar tots els Notebooks d'aquest projecte en local s'han d'instal·lar les llibreries esmentades en el fitxer requirements.txt. També cal tenir instal·lat `osmium-tool` al sistema pel Notebook 02_Map_Matching.ipynb.

Cada Notebook pot executar-se de manera independent i no és necessari descarregar cap fitxer de dades ja que tots els conjunts de dades estan penjats en un dataset a Kaggle.

