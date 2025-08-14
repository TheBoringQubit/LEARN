# Pierwsze splątanie – stan Bella

_Tworzenie stanu Bella i pomiary w różnych bazach._

> **Uwaga (Colab):** Uruchom najpierw komórkę instalacyjną:
```python
!pip -q install qiskit qiskit-aer
```

## Kontekst teoretyczny (rozszerzony)
Stany Bella to cztery maksymalnie splątane stany dwóch qubitów, np.
\(|\Phi^{+}\rangle=\tfrac{|00\rangle+|11\rangle}{\sqrt{2}}\),
\(|\Phi^{-}\rangle=\tfrac{|00\rangle-|11\rangle}{\sqrt{2}}\),
\(|\Psi^{+}\rangle=\tfrac{|01\rangle+|10\rangle}{\sqrt{2}}\),
\(|\Psi^{-}\rangle=\tfrac{|01\rangle-|10\rangle}{\sqrt{2}}\).
Splątanie oznacza, że stan całości nie rozkłada się na iloczyn stanów składowych.
Skutkiem są silne korelacje pomiarowe, które łamią nierówności klasyczne (np. CHSH), lecz nie pozwalają na przesyłanie informacji szybszej od światła.

Tworzenie \(|\Phi^{+}\rangle\): zastosuj \(H\) na qubit 0, następnie \(CX(0\rightarrow1)\). Pomiary w bazie \(Z\) dają tylko 00 lub 11.
Po rotacji obu qubitów \(H\) (pomiar w bazie \(X\)) korelacje utrzymują się.

## Cele labu
- Przygotować \(|\Phi^{+}\rangle\).
- Porównać rozkłady w bazie \(Z\) i \(X\).
- Zrozumieć korelacje pomiarowe.

## Kod (gotowy do Colaba)
```python
from qiskit import QuantumCircuit, transpile
from qiskit_aer import AerSimulator
from qiskit.visualization import plot_histogram
import matplotlib.pyplot as plt

def bell_circuit(measure_in_x=False):
    qc = QuantumCircuit(2)
    qc.h(0); qc.cx(0,1)
    if measure_in_x:
        qc.h(0); qc.h(1)  # zmiana bazy na X
    qc.measure_all()
    return qc

sim = AerSimulator()
for label, mx in [("Z-basis", False), ("X-basis", True)]:
    qc = bell_circuit(mx)
    counts = sim.run(transpile(qc, sim), shots=4000).result().get_counts()
    print(label, counts)
    plot_histogram(counts, title=label)
    plt.show()
```

## Zadania dodatkowe
- Zmierz jeden qubit w bazie \(X\), a drugi w \(Z\) — jak zmieniają się korelacje?
- Zmień fazę wprowadzając \(Z\) lub \(RZ(\phi)\) i obserwuj przejście między stanami Bella.
