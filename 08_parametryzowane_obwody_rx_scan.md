# Parametryzowane obwody – skanowanie θ i krzywa sin²

_Obroty RX(θ), zależność P(|1⟩) od θ i wizualizacja krzywej._

> **Uwaga (Colab):** Uruchom najpierw komórkę instalacyjną:
```python
!pip -q install qiskit qiskit-aer
```

## Kontekst teoretyczny (rozszerzony)
Rotacja wokół osi \(X\) ma postać \(R_X(\theta)=e^{-i\theta X/2} = \cos\frac{\theta}{2}\,I - i\sin\frac{\theta}{2}\,X\).
Zastosowana do \(|0\rangle\) daje \(|\psi\rangle = \cos\frac{\theta}{2}|0\rangle - i\sin\frac{\theta}{2}|1\rangle\).
Pomiar w bazie \(Z\) zwraca więc \(P(1)=\sin^2(\theta/2)\).
Parametryzowane obwody są fundamentem **wariacyjnych** metod (VQE, QAOA), gdzie klasyczny optymalizator aktualizuje parametry, a obwód zwraca koszty/oceny.

## Cele labu
- Zbudować obwód z parametrem \(\theta\).
- Zmierzyć \(P(1)\) dla \(\theta\in[0,2\pi]\).
- Narysować wykres i porównać z teoretyczną krzywą \(\sin^2(\theta/2)\).

## Kod (gotowy do Colaba)
```python
import numpy as np
import matplotlib.pyplot as plt
from qiskit import QuantumCircuit, transpile
from qiskit_aer import AerSimulator

def p1_for_theta(theta, shots=4000):
    qc = QuantumCircuit(1)
    qc.rx(theta, 0)
    qc.measure_all()
    sim = AerSimulator()
    result = sim.run(transpile(qc, sim), shots=shots).result()
    counts = result.get_counts()
    return counts.get('1', 0) / shots

thetas = np.linspace(0, 2*np.pi, 25)
probs = [p1_for_theta(t) for t in thetas]

plt.plot(thetas, probs, marker='o')
plt.xlabel('θ'); plt.ylabel('P(|1⟩)'); plt.title('P(|1⟩) vs θ dla RX(θ)')
plt.grid(True); plt.show()
```

## Zadania dodatkowe
- Podmień `rx` na `ry` i porównaj kształt — nadal \(\sin^2(\theta/2)\).
- Spróbuj dopasować krzywą teoretyczną do danych i policz błąd RMS.
