OBA Odor K9
Olfactory Bulb Architecture for Energy‑Efficient Early Termination

Overview
OBA Odor K9 is the olfactory component of the broader OBA (Organism‑Based Architecture) modeling framework.
It implements a pre‑decisional, energy‑aware olfactory module designed to test the hypothesis that:

Fast, binary termination decisions can emerge from continuous, high‑dimensional internal states when coupled to an energy‑constrained soft‑gating mechanism.

Unlike conventional stimulus→action models, Odor K9 treats olfaction as a risk‑modulation system, not a direct behavioral controller.

Core Idea

Odor signals do not trigger actions directly
Odors are encoded as structural risk biases
Energy state (and its curvature) determines whether the system continues or terminates
The same odor can lead to opposite outcomes under different energetic conditions

This design mirrors the functional role of the olfactory bulb in biological systems, while remaining abstract and system‑oriented.

Architecture Summary
Chemical Feature Vector
        ↓
Combinatorial Receptor Bank
        ↓
Odor Mitral Dynamics (temporal integration + inhibition)
        ↓
Risk Bias Vector
        ↓
Energy × Risk Soft‑Gate
        ↓
Binary Early‑Stop (continuation vs termination)

Key properties:

Continuous internal representations
Sparse, combinatorial coding
Energy‑modulated instability detection
Abrupt, energy‑efficient termination


Implemented Components
Each stage is implemented incrementally and testable in isolation:


Chemical Feature Encoding
Abstract, low‑dimensional odor descriptors (risk‑oriented, not semantic).


Receptor Bank (Combinatorial Coding)
Sparse activation across virtual olfactory receptors.


Odor Mitral Layer
Temporal integration and lateral inhibition producing stable odorbular states.


Risk Bias Mapping
Conversion of mitral state into:

soft‑gate threshold bias
instability (Δ2) amplification factor



Energy‑Coupled Soft‑Gate
Δ2‑sensitive termination driven by odor–energy coupling.



Key Results Demonstrated

Identical odor input produces different termination times under different energy states
Δ2‑based instability leads to sudden early termination, not gradual threshold drift
Binary termination emerges without collapsing internal state dimensionality

These results directly support the OBA hypothesis of energy‑efficient, fast decision mechanisms with rich internal dynamics.

Relation to Other OBA Modules
Odor K9 is designed to integrate with other OBA components, including:

Light Sommelier (vision)
Sound Tuner (audition)
Flavor Gourmet (gustation / cost dynamics)

All modules share a common energy‑centered Soft‑Gate philosophy, enabling multimodal comparison and integration.

Status

Fully implemented and validated
Reproducible across environments
Ready for extension and integration


Citation / Attribution
If you use or adapt this model in academic or exploratory work, please reference it as part of the OBA (Organism‑Based Architecture) framework.
