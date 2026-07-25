# Hybrid Cognitive Cell Network (HCCN) v1.0

A novel knowledge graph data structure built for cognitive AI systems.
Built by Vishnu Varma Chintala Palli Patta

---

## What is HCCN?

HCCN stores knowledge as connected Neurons.
Each Neuron has two levels:
- Core Knowledge: properties shared by all instances
- Sub Information: category-specific details

Neurons connect via Synapses with 11 semantic relationship types.
A three-index hash system gives O(1) lookup by UUID, name, and type.

---

## Benchmark vs NetworkX (100,000 nodes)

Operation      | HCCN v1.0     | NetworkX       | Result
---------------|---------------|----------------|-------------------
UUID Lookup    | 0.705 us      | 3.137 us       | HCCN 4.45x faster
Name Lookup    | 1.632 us      | 4336.605 us    | HCCN 2657x faster
Type Lookup    | 10329 us      | 10963 us       | HCCN 1.06x faster
Load           | 2.155 s       | 8.866 s        | HCCN 4.1x faster
Save           | 3.675 s       | 0.343 s        | NetworkX faster
Memory         | 152.50 MB     | 109.36 MB      | NetworkX lighter

---

## Files

neuron.py      - Knowledge Cell (stores one concept)
synapse.py     - Connection between two neurons
hash_index.py  - Fast lookup by UUID, name, type
brain.py       - Central manager owns everything

---

## Quick Start

from brain import Brain
from synapse import Relationship

brain = Brain()

cat = brain.create_neuron("Cat", "Animal")
cat.add_core_knowledge("limbs", 4)
cat.add_sub_information("legs", {"length": 30})

dog = brain.create_neuron("Dog", "Animal")

brain.connect_neurons(
    cat.uuid,
    dog.uuid,
    relationship=Relationship.SIMILAR_TO,
    strength=0.8
)

results = brain.search_by_name("Cat")
animals = brain.search_by_type("Animal")

brain.save("brain.pkl")
loaded = Brain.load("brain.pkl")

---

## Relationship Types

IS_A, HAS_PART, PART_OF, SIMILAR_TO,
DIFFERENT_FROM, RELATED_TO, USES,
CREATED_BY, HUNTS, EATS, LIVES_IN, CUSTOM

---

## Stress Test

Nodes      | Insert Time | Memory
-----------|-------------|----------
200,000    | 25.5 s      | 305 MB
400,000    | 44.0 s      | 610 MB
600,000    | 73.0 s      | 871 MB
800,000    | 90.2 s      | 1,221 MB
1,000,000  | 123.7 s     | 1,482 MB

---

## Coming in v2.0

- Hebbian learning (strengthen on use, decay when unused)
- Fuzzy matching with configurable tolerance
- Semantic tag indexing
- Polygon shape encoding
- BFS/DFS traversal with reasoning stack
- Memory optimization under 500 bytes per neuron

---

## Author

Vishnu Varma Chintala Palli Patta
github.com/vishnuvarma9607

## 📜 License

Hybrid Cognitive Cell Network (HCCN) is **dual-licensed**.

You may use this software under **either** of the following licenses:

- **MIT License** – A permissive open-source license that allows commercial and non-commercial use.
- **GNU General Public License v3.0 (GPL-3.0)** – A copyleft license that requires derivative works to remain open source.

Please see the following files for the complete license texts:

- `LICENSE`
- `LICENSE-MIT`
- `LICENSE-GPL`

## © Copyright

Copyright © 2026 Vishnu Varma Chintala Palli Patta

Hybrid Cognitive Cell Network (HCCN) is an original research project developed for cognitive AI and future AGI-oriented memory systems.