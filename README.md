# Triadic Phonosemantic Paper

This repo contains:
- `PAPER.md`: extended paper draft
- `code/triadic_generator.py`: triadic phonosemantic generator + scorer
- `code/phonetic_similarity.py`: position‑weighted phonetic similarity scoring
- `code/breath_model.py`: breath‑cycle mapping for speakable execution
- `code/visualize_similarity.py`: heatmap visualization

## Quick start

```bash
python3 code/triadic_generator.py > data/top_candidates.json
python3 code/phonetic_similarity.py > data/phonetic_scores.json
python3 code/breath_model.py
python3 code/visualize_similarity.py
```

## Notes
- This is a speculative phonosemantic system for research/creative use.
- All outputs are heuristic and not claims of historical certainty.
