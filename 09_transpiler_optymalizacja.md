# Pierwsze spotkanie z transpilerem – głębokość i optymalizacja

_Jak transpiler upraszcza obwody i dopasowuje je do bramek docelowego backendu._

> **Uwaga (Colab):** Uruchom najpierw komórkę instalacyjną:
```python
!pip -q install qiskit qiskit-aer
```

## Kontekst teoretyczny (rozszerzony)
**Transpiler** w Qiskit przekształca obwód wysokiego poziomu na obwód zgodny z **bazowym zbiorem bramek** i **topologią sprzętu** (coupling map).
Optymalizacja obejmuje m.in.: usuwanie bramek parami odwrotnych (cancellation), łączenie rotacji tego samego typu,
komutację bramek w celu zmniejszenia liczby SWAPów oraz dekompozycję bramek do podstawowych (np. \{RX, RZ, SX, CX\}).

Poziomy `optimization_level` (0–3) sterują agresywnością i czasem optymalizacji.
Miary jakości obwodu to m.in. **głębokość** (`depth`), **rozmiar** (`size`) i licznik operacji (`count_ops`).

## Cele labu
- Porównać metryki obwodu przed/po transpile dla różnych poziomów.
- Zobaczyć wpływ `basis_gates` na wynik.

## Kod (gotowy do Colaba)
```python
from qiskit import QuantumCircuit, transpile
from qiskit_aer import AerSimulator

# Zbuduj nieoptymalny obwód
qc = QuantumCircuit(3)
qc.h(0); qc.h(0)    # H dwa razy = I (do zredukowania)
qc.cx(0,1); qc.cx(0,1)
qc.x(2); qc.x(2)
qc.barrier()
qc.h(1); qc.cx(1,2); qc.h(1)

def metrics(circ):
    return {"depth": circ.depth(), "size": circ.size(), "ops": circ.count_ops()}

sim = AerSimulator()
print("Oryginał:", metrics(qc))
for level in [0,1,2,3]:
    tqc = transpile(qc, sim, optimization_level=level, basis_gates=['rx','rz','x','sx','cx'])
    print(f"Opt level {level}:", metrics(tqc))
```

## Zadania dodatkowe
- Zmień `basis_gates` i porównaj wyniki liczników bramek.
- Zasymuluj oba obwody i porównaj czasy wykonania/prawdopodobieństwa błędów (w modelu szumu).
