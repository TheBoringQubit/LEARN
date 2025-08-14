# Hello, Qubit! – pierwszy obwód i pomiar

_Twój pierwszy obwód w Qiskit: bramki X i H, pomiar oraz histogram wyników._

> **Uwaga (Colab):** Uruchom najpierw komórkę instalacyjną:
```python
!pip -q install qiskit qiskit-aer
```

## Kontekst teoretyczny (rozszerzony)
Qubit jest wektorem w dwuwymiarowej przestrzeni Hilberta nad liczbami zespolonymi. Ogólny stan czystego qubita zapisujemy jako
\(|\psi\rangle = \alpha\,|0\rangle + \beta\,|1\rangle\), gdzie \(\alpha, \beta \in \mathbb{C}\) i \(|\alpha|^2 + |\beta|^2 = 1\).
Pomiar w bazie obliczeniowej (Z) zwraca: \(0\) z prawdopodobieństwem \(|\alpha|^2\) oraz \(1\) z prawdopodobieństwem \(|\beta|^2\) – to zasada Borna.
Operacje na qubitach są opisywane przez **jednostkowe** (unitarne) macierze 2×2. Kluczowe bramki:

- **X** (NOT kwantowy): \(X = \begin{pmatrix}0&1\\1&0\end{pmatrix}\) zamienia |0⟩↔|1⟩.
- **H** (Hadamarda): \(H = \tfrac{1}{\sqrt{2}}\begin{pmatrix}1&1\\1&-1\end{pmatrix}\) — tworzy superpozycję, np. \(H|0\rangle = \tfrac{|0\rangle + |1\rangle}{\sqrt{2}}\).
- **Pomiar** nie jest unitarny – kolapsuje stan do wektora bazowego zgodnie z rozkładem amplitud.

W praktyce wyniki pomiarów są zliczane w wielu powtórzeniach (**shots**). Dla stanu \(H|0\rangle\) oczekujemy około 50/50 zer i jedynek,
ale dla skończonej liczby powtórzeń obserwujemy fluktuacje statystyczne ~\(\sqrt{p(1-p)/N}\).

## Cele labu
- Zbudujesz pierwszy obwód z 1 qubitem.
- Zastosujesz bramki X i H.
- Wykonasz pomiar i narysujesz histogram wyników.

## Kroki
1. Utwórz obwody: jeden z **X**, drugi z **H**.
2. Zmierz stan i uruchom symulator AER z np. 2000 powtórzeniami.
3. Porównaj rozkłady wyników.

## Kod (gotowy do Colaba)
```python
from qiskit import QuantumCircuit, transpile
from qiskit_aer import AerSimulator
from qiskit.visualization import plot_histogram
import matplotlib.pyplot as plt

# 1) X na |0> -> spodziewamy się '1'
qc1 = QuantumCircuit(1)
qc1.x(0)
qc1.measure_all()

# 2) H na |0> -> ~50% '0' i '1'
qc2 = QuantumCircuit(1)
qc2.h(0)
qc2.measure_all()

sim = AerSimulator()
counts = {}
for name, qc in {'X': qc1, 'H': qc2}.items():
    tqc = transpile(qc, sim)
    res = sim.run(tqc, shots=2000).result()
    counts[name] = res.get_counts()

for name, c in counts.items():
    print(name, c)
    plot_histogram(c)
    plt.show()
```

## Zadania dodatkowe
- Połącz `h` i `x` w różnych kolejnościach i porównaj histogramy.
- Zmień liczbę \(\text{shots}\) i zobacz na ile stabilne są proporcje wyników.
