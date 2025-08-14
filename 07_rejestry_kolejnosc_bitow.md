# Rejestry i kolejność bitów – dlaczego „prawy bit” to q0

_Zrozumienie mapowania qubitów na ciągi bitowe w Qiskit i ustawiania rejestrów klasycznych._

> **Uwaga (Colab):** Uruchom najpierw komórkę instalacyjną:
```python
!pip -q install qiskit qiskit-aer
```

## Kontekst teoretyczny (rozszerzony)
Qiskit stosuje domyślnie konwencję „little-endian” dla łańcuchów wynikowych: bit najbardziej po prawej odpowiada qubitowi \(q_0\).
Jeśli mierzysz trzy qubity \(q_2,q_1,q_0\), string `'101'` oznacza \(q_2=1, q_1=0, q_0=1\).
Świadome zarządzanie rejestrami jest kluczowe przy większych obwodach, aby poprawnie interpretować wyniki.

Możesz jawnie tworzyć **rejestry klasyczne** i mapować do nich pomiary: `qc.measure(q, c)`.
Pozwala to kontrolować kolejność bitów w wynikach oraz pracę z częściowymi pomiarami.

## Cele labu
- Zobaczyć, jak Qiskit układa bity w wynikowym stringu.
- Wykonać pomiar z własnymi rejestrami klasycznymi.

## Kod (gotowy do Colaba)
```python
from qiskit import QuantumCircuit, ClassicalRegister, QuantumRegister, transpile
from qiskit_aer import AerSimulator

qc = QuantumCircuit(3)   # q2 q1 q0
qc.x(2)                  # ustaw q2 = 1
qc.x(0)                  # ustaw q0 = 1
qc.measure_all()

sim = AerSimulator()
counts = sim.run(transpile(qc, sim), shots=1).result().get_counts()
print("Surowy wynik (q2 q1 q0, q0 po prawej):", counts)
# Oczekujemy '101'

# Własny rejestr klasyczny w innej kolejności
qr = QuantumRegister(3, "q")
cr = ClassicalRegister(3, "c")
qc2 = QuantumCircuit(qr, cr)
qc2.x(qr[2]); qc2.x(qr[0])
qc2.measure(qr[0], cr[2])   # mapowanie ręczne
qc2.measure(qr[1], cr[1])
qc2.measure(qr[2], cr[0])

counts2 = AerSimulator().run(transpile(qc2, AerSimulator()), shots=1).result().get_counts()
print("Własne mapowanie:", counts2)
```

## Zadania dodatkowe
- Dodaj czwarty qubit i pobaw się mapowaniem do rejestru klasycznego.
- Zintegruj własne mapowanie z rysowaniem histogramów i opisami bitów.
