### Empirisches Fazit

Ziel dieses Projekts war es, anhand von Open Government Data der Stadt Zürich vorherzusagen, ob Gastronomiebetriebe im Folgejahr weiterhin bestehen oder den Markt verlassen. Dafür wurden insbesondere Standort-, Konkurrenz- und Strukturmerkmale verwendet und verschiedene Machine-Learning-Ansätze getestet.

Die Ergebnisse zeigen, dass die verwendeten Merkmale nur eine begrenzte Vorhersagekraft besitzen. Sowohl das Baseline-Modell als auch ein verbessertes Random-Forest-Modell mit angepasster Klassenbalance erzielten ROC-AUC-Werte nur knapp über dem Zufallsniveau. Zwar konnte durch Threshold Tuning die Erkennung gefährdeter Betriebe verbessert werden, dies führte jedoch gleichzeitig zu einer hohen Anzahl von Fehlklassifikationen.

Die Analyse deutet darauf hin, dass Standort- und Konkurrenzdaten alleine nicht ausreichen, um das Überleben von Gastronomiebetrieben zuverlässig zu erklären. Faktoren wie betriebliche Qualität, Preisniveau, Kundenbewertungen, Management, Mietkosten oder Kundenfrequenz dürften eine wesentlich grössere Rolle spielen, sind jedoch in den verfügbaren Open Government Data nicht enthalten.

Trotz der begrenzten Modellperformance liefert das Projekt einen wichtigen empirischen Befund: Die Überlebenswahrscheinlichkeit von Gastronomiebetrieben lässt sich mit rein räumlichen und strukturellen OGD-Daten nur eingeschränkt modellieren. Gleichzeitig zeigt das Projekt, wie Open Data, Feature Engineering und Machine Learning genutzt werden können, um urbane Wirtschaftsstrukturen datenbasiert zu untersuchen.

Für zukünftige Arbeiten könnten zusätzliche Datenquellen wie Online-Bewertungen, Mietpreisdaten, Tourismuskennzahlen oder Fussgängerfrequenzen integriert werden, um die Vorhersagekraft weiter zu verbessern.
