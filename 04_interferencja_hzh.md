# Interferencja – magia H Z H

_Jak faza wprowadzona przez Z zmienia wynik po powrocie do bazy Z._

> **Uwaga (Colab):** Uruchom najpierw komórkę instalacyjną:
```python
!pip -q install qiskit qiskit-aer
```

## Kontekst teoretyczny (rozszerzony)
Interferencja jest efektem falowej natury funkcji falowej. Operator \(H\) zmienia bazę z \(Z\) na \(X\).
Sekwencja \(H-Z-H\) odpowiada implementacji bramki \(X\) (z dokładnością do fazy globalnej), bo \(HZH = X\).
Intuicyjnie: \(H\) tworzy superpozycję \((|0\rangle + |1\rangle)/\sqrt{2}\). Bramką \(Z\) nadajemy składowej \(|1\rangle\) fazę \(-1\), co zmienia interferencję przy powrocie \(H\) do bazy \(Z\).

Różnice między bramkami:
- \(H-H = I\) (powrót do stanu wejściowego).
- \(H-Z-H = X\) — zmienia wynik na przeciwny.
- \(H-X-H = Z\) — dualność przez zmianę bazy.

Tożsamości te wynikają z relacji macierzowych między generatorami grupy Pauli i transformatą Hadamarda.

## Cele labu
- Porównać obwody \(H-H\) vs \(H-Z-H\).
- Zobaczyć, że faza wpływa na rozkład wyników po zmianie bazy.

## Kod (gotowy do Colaba)
```python
from qiskit import QuantumCircuit, transpile
from qiskit_aer import AerSimulator
from qiskit.visualization import plot_histogram
import matplotlib.pyplot as plt

def run(qc):
    sim = AerSimulator()
    tqc = transpile(qc, sim)
    return sim.run(tqc, shots=2000).result().get_counts()

qc_noZ = QuantumCircuit(1)
qc_noZ.h(0); qc_noZ.h(0); qc_noZ.measure_all()

qc_Z = QuantumCircuit(1)
qc_Z.h(0); qc_Z.z(0); qc_Z.h(0); qc_Z.measure_all()

for name, qc in {"H-H": qc_noZ, "H-Z-H": qc_Z}.items():
    counts = run(qc)
    print(name, counts)
    plot_histogram(counts, title=name)
    plt.show()
```

## Zadania dodatkowe
- Sprawdź \(H-X-H\) i \(H-Y-H\) oraz porównaj z odpowiednimi Pauli.
- Dodaj obroty fazowe \(RZ(\phi)\) zamiast \(Z\) i zobacz, dla jakiej \(\phi\) uzyskasz maksimum/minimum interferencji.
