# Pomiar i statystyka – siła liczby powtórzeń (shots)

_Jak liczba powtórzeń wpływa na stabilność histogramu i niepewność estymacji._

> **Uwaga (Colab):** Uruchom najpierw komórkę instalacyjną:
```python
!pip -q install qiskit qiskit-aer
```

## Kontekst teoretyczny (rozszerzony)
Pojedynczy pomiar qubita jest wynikiem losowym zgodnym z rozkładem wynikającym z amplitud stanu.
Aby oszacować prawdopodobieństwa, wykonujemy wiele niezależnych powtórzeń (**shots**).
Dla zdarzenia o prawdopodobieństwie \(p\) wariancja estymatora częstości wynosi \(\sigma^2 = p(1-p)/N\), gdzie \(N\) to liczba powtórzeń.
Błąd standardowy maleje więc jak \(1/\sqrt{N}\).

W praktyce oznacza to, że:
- Mała liczba powtórzeń daje „szorstki” histogram.
- Zwiększanie shots wygładza i stabilizuje rozkład.
- W algorytmach VQA i przy kalibracjach doboru parametrów, koszt pomiarowy rośnie właśnie z powodu potrzeby dużego \(N\).

## Cele labu
- Zmierzyć stan o teoretycznie \(p(0)=p(1)=0.5\).
- Porównać histogramy dla \(N=100, 1000, 10000\).
- Zobaczyć zbieżność do wartości oczekiwanych.

## Kod (gotowy do Colaba)
```python
from qiskit import QuantumCircuit, transpile
from qiskit_aer import AerSimulator
from qiskit.visualization import plot_histogram
import matplotlib.pyplot as plt

qc = QuantumCircuit(1)
qc.h(0)          # teoretycznie p(0)=p(1)=0.5
qc.measure_all()

sim = AerSimulator()
for shots in [100, 1000, 10000]:
    tqc = transpile(qc, sim)
    res = sim.run(tqc, shots=shots).result()
    counts = res.get_counts()
    print(f"Shots={shots} -> {counts}")
    plot_histogram(counts, title=f"Shots={shots}")
    plt.show()
```

## Zadania dodatkowe
- Zastąp `h(0)` rotacją `rx(θ)` i sprawdź, jak różne wartości \(p\) wpływają na skalę błędu.
- Oszacuj błąd standardowy dla kilku \(θ\) i porównaj z symulacją.
