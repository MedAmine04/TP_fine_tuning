# TP — Fine-tuning LoRA d'un LLM pour la classification de tâches

##  Objectif
Adapter le modèle **Qwen/Qwen2.5-1.5B-Instruct** à une tâche de classification
via **fine-tuning LoRA**. À partir d'une description de tâche en texte libre,
le modèle doit produire un objet JSON contenant trois champs :
`categorie`, `priorite` et `bloquant`.