1. Introduction (~ 1 page)
   - paradigm shift: what is intermittent computing? Shift from battery-powered to energy-harvesting (RF, solar, kinetic, thermal) devices
   - why are those devices different from traditional IoT devices?
   - t shape scope: surveying the broad landscape of threats with a detailed, intensive focus on state inconsistency and checkpointing vulnerabilities.
2. System Model & Anatomy of a Battery-less Device (~ 1.5 pages)
   - Hardware Architecture: Harvester, energy buffer, microcontroller, non volatile memory
   - Execution Model: “compute, die, restore” lifecycle. Checkpointing and continuous timekeeping challenges
3. Broad Attack Surface & General Mitigations (~ 3 pages)
   - power/physical layer:
     - denial of sleep, energy depletion, fault injection via power manipulation
     - mitigations: hardware anomaly detectors, energy-aware scheduling
   - network communication layer
     - backscatter eavesdropping, Bluetooth Low Energy spoofing
     - mitigations: ultra lightweight cryptography (why it is hard)
   - time & sync
     - replay attacks, logic flaws due to the lack of continuous real time clock
     - remanence timekeepers
4. Deep Focus: State Inconsistency & Checkpointing (~ 3 pages)
   - the mechanisms of the threat
   - specific attack vectors
   - in depth mitigations
5. Research Gaps & Future Directions (~ 1.5 pages)
6. Conclusion (~ 0.5 page)
