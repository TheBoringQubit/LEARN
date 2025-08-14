# Dwa qubity – bramka kontrolowana CNOT

_Pierwsza bramka dwukubitowa i zależność między qubitami._

> **Uwaga (Colab):** Uruchom najpierw komórkę instalacyjną:
```python
!pip -q install qiskit qiskit-aer
```

## Kontekst teoretyczny (rozszerzony)
Bramka **CNOT** (\(CX\)) wykonuje \(X\) na qubicie docelowym, gdy qubit kontrolny jest w stanie \(|1\rangle\).
Jej macierz w bazie \(|00\rangle,|01\rangle,|10\rangle,|11\rangle\) to
\(\mathrm{CNOT}=\begin{pmatrix}
1&0&0&0\\
0&1&0&0\\
0&0&0&1\\
0&0&1&0
\end{pmatrix}\).
CNOT jest kluczowa do tworzenia **splątania** oraz realizacji wielu algorytmów (np. teleporacji czy korekcji błędów).
W implementacjach sprzętowych CX bywa „drogą” bramką – kosztowną pod względem czasu i szumu.

## Cele labu
- Zbudować prosty obwód z kontrolą na qubicie 0 i celem 1.
- Zrozumieć tablicę prawdy CNOT i interpretację wyników.

## Kod (gotowy do Colaba)
```python
from qiskit import QuantumCircuit, transpile
from qiskit_aer import AerSimulator
from qiskit.visualization import plot_histogram
import matplotlib.pyplot as plt

qc = QuantumCircuit(2)
qc.x(0)          # ustaw kontrolę na 1
qc.cx(0, 1)      # jeśli q0=1 -> flip q1
qc.measure_all()

sim = AerSimulator()
res = sim.run(transpile(qc, sim), shots=2000).result()
counts = res.get_counts()
print(counts)
plot_histogram(counts, title="CNOT demo")
plt.show()
```

## Zadania dodatkowe
- Zamień rolę kontroli i celu; porównaj wyniki.
- Dodaj `h(0)` przed `cx(0,1)` i sprawdź, czy pojawi się splątanie przy pomiarze.
