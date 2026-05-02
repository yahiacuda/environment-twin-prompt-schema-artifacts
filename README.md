# Environment-Twin Prompt and Schema Artifacts

This repository contains the prompt and schema artifacts used for the single-panorama environment-twin scene-graph generation workflow described in:

> Yahia Boray and Waleed Rasheed Ali, "A Digital Twin-Based Interactive Education Platform With Controllable Human Instructors, 360-Degree Environments, and RAG-Grounded Lesson Generation," IEEE Access manuscript draft, 2026.

The artifacts define the constrained vision-language model (VLM) interface used to convert one indoor 360-degree equirectangular panorama into a structured scene graph for segmentation, object reconstruction, Unity assembly, and lightweight delivery.

## Files

- `system_prompt_scene_graphV7.txt`  
  Gold Standard V7 system prompt for panoramic scene-graph extraction.

- `userpromptV7.txt`  
  V7 user prompt template for applying the scene-graph extraction task to a panorama.

- `structureformatV6.txt`  
  V6 output schema/structure specification for the generated scene graph.

## Intended Use

These artifacts are provided to support reproducibility of the environment-twin prompt-engineering record. They are not a standalone digital-twin system; they should be used together with a VLM, segmentation stage, reconstruction stage, and scene-assembly pipeline.

## Citation

If you use these artifacts, please cite this repository:

```bibtex
@misc{BoraeyPromptSchema2026,
  author       = {Boray, Yahia},
  title        = {Environment-Twin V7 Prompt and V6 Scene-Graph Schema Artifacts},
  howpublished = {GitHub repository},
  year         = {2026},
  url          = {https://github.com/yahiacuda/environment-twin-prompt-schema-artifacts},
  note         = {Companion prompt and schema artifacts for single-panorama environment-twin scene-graph generation}
}
```

## License

The prompt and schema artifacts are released under the Creative Commons Attribution 4.0 International License (CC BY 4.0). See `LICENSE`.
