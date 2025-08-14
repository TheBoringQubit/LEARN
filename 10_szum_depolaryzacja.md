# Szum w praktyce – prosty model depolaryzacji

_Jak depolaryzacja wpływa na rozkład wyników dla stanu Bella._

> **Uwaga (Colab):** Uruchom najpierw komórkę instalacyjną:
```python
!pip -q install qiskit qiskit-aer
```

## Kontekst teoretyczny (rozszerzony)
Rzeczywiste urządzenia kwantowe są **nieskończenie głośne**: występują dekoherencja (T1, T2), błędy bramek i pomiarów (SPAM).
Model **depolaryzacji** traktuje błąd jako losowe zastąpienie stanu mieszaniną maksymalnie wymieszaną z prawdopodobieństwem \(p\).
Dla kanału jednocubitowego: \(\mathcal{E}(\rho) = (1-p)\rho + \frac{p}{3}(X\rho X + Y\rho Y + Z\rho Z)\).
Efektem jest „rozmywanie” rozkładów i spadek korelacji w stanach splątanych.

W Qiskit-Aer budujemy **NoiseModel**, do którego dodajemy błędy na zestawach bramek (1- i 2-qubitowych).
Wynik porównujemy z symulacją idealną na tych samych obwodach.

## Cele labu
- Zasymulować stan Bella w modelu idealnym i zaszumionym.
- Zobaczyć spadek ostrości rozkładu przy rosnącym \(p\).
- Zrozumieć, dlaczego bramki dwukubitowe zwykle są bardziej szumne.

## Kod (gotowy do Colaba)
```python
from qiskit import QuantumCircuit, transpile
from qiskit_aer import AerSimulator
from qiskit_aer.noise import NoiseModel, depolarizing_error
from qiskit.visualization import plot_histogram
import matplotlib.pyplot as plt

# Stan Bella
qc = QuantumCircuit(2)
qc.h(0); qc.cx(0,1)
qc.measure_all()

# Idealny
sim_ideal = AerSimulator()
counts_ideal = sim_ideal.run(transpile(qc, sim_ideal), shots=4000).result().get_counts()

# Szum: depolaryzacja na 1- i 2-qubitowych bramkach
p1, p2 = 0.01, 0.02
noise = NoiseModel()
noise.add_all_qubit_quantum_error(depolarizing_error(p1, 1), ['x','h','sx','rz'])
noise.add_all_qubit_quantum_error(depolarizing_error(p2, 2), ['cx'])

sim_noisy = AerSimulator(noise_model=noise)
counts_noisy = sim_noisy.run(transpile(qc, sim_noisy), shots=4000).result().get_counts()

print("Ideal:", counts_ideal)
print("Noisy :", counts_noisy)
plot_histogram([counts_ideal, counts_noisy], title="Bella: ideal vs noisy", legend=['ideal','noisy'])
plt.show()
```

## Zadania dodatkowe
- Zwiększ \(p_1/p_2\) i obserwuj tempo degradacji.
- Dodaj błąd pomiaru (readout) i porównaj wpływ na rozkłady.
