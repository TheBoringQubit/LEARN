# Zobacz superpozycję – Bloch i Q-sfera

_Wizualizacja stanów jednego qubita: sfera Blocha i Q-sfera w Qiskit._

> **Uwaga (Colab):** Uruchom najpierw komórkę instalacyjną:
```python
!pip -q install qiskit qiskit-aer
```

## Kontekst teoretyczny (rozszerzony)
Każdy **czysty** stan jednego qubita można zapisać (z dokładnością do fazy globalnej) jako
\(|\psi\rangle = \cos\frac{\theta}{2}\,|0\rangle + e^{i\phi}\sin\frac{\theta}{2}\,|1\rangle\),
co odpowiada punktowi na **sferze Blocha** o współrzędnych \((\theta,\phi)\). Biegun północny (\(\theta=0\)) to \(|0\rangle\), biegun południowy (\(\theta=\pi\)) to \(|1\rangle\).
Rola **fazy globalnej** (mnożnik \(e^{i\gamma}\)) jest fizycznie nieobserwowalna — liczy się tylko **faza względna** między składowymi \(|0\rangle\) i \(|1\rangle\).

- **H** przekształca \(|0\rangle\) w stan na równiku sfery Blocha w kierunku osi \(+X\) (baza \(X\)).
- **Z** dodaje fazę do składowej \(|1\rangle\): \(Z|1\rangle=-|1\rangle\), co obraca punkt wokół osi \(Z\). Nie zmienia to prawdopodobieństw w bazie \(Z\), ale wpływa na interferencję w innych bazach.

**Q-sfera** to alternatywna wizualizacja amplitud dla wielu qubitów: pozycje punktów odpowiadają stanom bazowym, a promień/kolor koduje moduł/fazę amplitudy.

## Cele labu
- Porównasz stany \(|0\rangle\), \(H|0\rangle\) i \(ZH|0\rangle\).
- Zobaczysz ich położenie na sferze Blocha i Q-sferze.
- Zrozumiesz efekt fazy nadanej bramką \(Z\).

## Kod (gotowy do Colaba)
```python
from qiskit import QuantumCircuit
from qiskit.quantum_info import Statevector
from qiskit.visualization import plot_bloch_multivector, plot_state_qsphere
import matplotlib.pyplot as plt

def show_state(qc, title):
    state = Statevector.from_instruction(qc)
    print(title, state)
    plot_bloch_multivector(state)
    plt.show()
    plot_state_qsphere(state)
    plt.show()

qc0 = QuantumCircuit(1)                      # |0>
qcH = QuantumCircuit(1); qcH.h(0)            # H|0>
qcHZ = QuantumCircuit(1); qcHZ.h(0); qcHZ.z(0)

show_state(qc0, "|0>")
show_state(qcH, "H|0>")
show_state(qcHZ, "Z(H|0>)")
```

## Zadania dodatkowe
- Dodaj obroty `rx(θ)`, `ry(θ)`, `rz(θ)` i śledź ścieżki na sferze Blocha.
- Zmierz stany w bazach X i Y (dodając odpowiednie rotacje przed pomiarem).
