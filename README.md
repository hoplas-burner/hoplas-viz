# HOPLAS: WN18RR Subgraph Explorer

Interactive companion visualization for the paper *Hypercomplex Operational
Latent Spaces* (under review).

**[View the live demo](https://hoplas-burner.github.io/hoplas-viz/)**

- **Graph View**: a 1,000-entity breadth-first sample of the WN18RR training
  graph around `dog.n.01`, with relation types color-coded. Drag, zoom, hover
  for WordNet definitions.
- **Embeddings View**: the same synsets' entity embeddings from the paper's
  best-scoring WN18RR configuration (PH order 4, nd=512), projected by a 3D
  PCA computed over all 40,559 entities, colored by WordNet lexical category.
  Quaternion-based rotation (no gimbal lock).

Code and paper materials: https://anonymous.4open.science/r/hoplas-F32B
