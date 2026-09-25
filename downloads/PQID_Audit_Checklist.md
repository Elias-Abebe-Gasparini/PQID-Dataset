# PQID reusable audit checklist

Use this checklist with your own examples. Preserve the original code and record changes separately.

## Quantum circuit audit
- State the task, initial state, requested output and constraints.
- Compare the response with that task and, when supplied, its original instruction.
- Check the gate sequence and the scope of each explanation.
- Record the environment, original/edited code and execution result separately.
- A successful run is not proof of task correctness. Equal probabilities do not establish equal quantum states.
- Use N/A only when a criterion does not apply; use Unverifiable when an applicable claim lacks evidence.

## Data governance
- Compare the exact entry/release IDs, repository, path and revision.
- Preserve original provenance when creating repaired derivatives.
- Compare reported validation with its identified receipt, including failed runs.
- Check applicable lineage and artifact access without inventing missing evidence.
- Record the location, expected value, observed value and evidence for each discrepancy.
- Technical correctness, benchmark readiness and permission to redistribute are separate questions.

## Document a correction
Keep the original version, corrected version, repair rationale, environment and validation evidence. Record who reviewed the repair. Preserve uncertainty where the evidence is insufficient.

## References
- Qiskit bit ordering: https://quantum.cloud.ibm.com/docs/en/guides/bit-ordering
- Qiskit QuantumCircuit API: https://quantum.cloud.ibm.com/docs/en/api/qiskit/qiskit.circuit.QuantumCircuit
- PQID project: https://github.com/Elias-Abebe-Gasparini/PQID-Dataset

Authored synthetic learning material by the PQID project. Toolkit text and authored example code: CC0-1.0. Qiskit and linked resources retain their own licences. No private assessment cases or answer keys are included.
