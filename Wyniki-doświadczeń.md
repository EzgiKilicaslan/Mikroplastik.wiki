Dzięki podziałowi zbioru danych na 80% zbiór treningowy, 10% walidacyjny, i 10% testowy mogłam przeprowadzić doświadczenia weryfikujące skuteczność zaproponowanego rozwiązania.

Zbiór testowy był niewidziany przez model podczas treningu czy walidacji.

Wyniki dla modelu I:
| Metryka | Wynik |
--|--
Test - Binary Accuracy | 1
Test - BinaryAveragePrecision | 1
Test - BinaryF1Score | 1
Test - zbalansowane Accuracy | 0.9264705777168274
Test - Loss | 0.0002504298463463783

Wyniki dla modelu II:

| Metryka | Wynik |
--|--
Test - Binary Accuracy | 0.970588207244873
Test - BinaryAveragePrecision | 0.970588207244873
Test - BinaryF1Score | 0.9831932187080384
Test - zbalansowane Accuracy | 0.7426470518112183
Test - Loss | 1.171309232711792
