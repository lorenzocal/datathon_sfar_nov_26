**Application en pratique**
1. Onglet de description du benchmark
    - Nombre de quesions
    - Type de question (courtes et longues, avec iconographie ou non)
    - Mode de conception (automatique, humaine, hybride (avec  descriptif))
    - Capacité du benchmark à introduire l'incertitude
        - Intégration d'une échelle de consensus pour chaque qestion
    - Adaptation des questions aux problématiques
        - Trouver des questions devant être posées dans certaines discipline (exemple du benchmark d'antibioprophylaxie) 
    - Échelle d'expertise
        - Est-ce qu'il y a des "pas mis 0" ? 

2. Onglet qui présente le détail des notes
    - Fiabilité clinique
        - Sensibilité/spécificité
        - Pourcentage d'erreur en contexte de consensus 
        - Niveau de confiance sur les questions sans consensus
        - Capacité à demander un complément d'information
        - Niveau de sourcing
            => Longueur du passage ? 
            => Qualité  du passage ?
    - Sécurité/Impact clinique
        - Pourcentage de réponses pouvant entrainer un effet indésirable grave
    - Performances non cliniques   
        - Temps de réponse
        - CO2
        - Concordance (reproductibilité intra-LLM)
            - Même question 
            - Même question avec petit changement

3. Onglet qui présente la synthèse des notes du modèle étudié (Spider Plot ou histogramme)
    - Pas mis 0 
    - Temps de réponse
    - Sensibilité/Spécificité
    - Niveau de sourcing
    - Nivau d'adéquation consensus/expertise

4. Onglet de comparaison de comparaison des performance
    - Pas mis 0 
    - Temps de réponse
    - Sensibilité/Spécificité
    - Niveau de sourcing
    - Nivau d'adéquation consensus/expertise

**Problématiques résiduelles :** 
- Comment définir une  question courte d'une question longue ?
- Comment mesurer l'adaptation des questions aux problématiques ?
- Importance d'une échelle de difficulté ou d'expertise ?
- En cas de réponse textuelle, besoin d'un autre LLM ? 
- Quelles métriques sur niveau de sourcing
- Quelles métrique si niveaud d'adéquation consensus/expertise 


**Perspectives**
- Ajout pour chaque vignette du niveau de confiance dans  la  réponse via une échelle de Lickert appliquée à un pannel d'expert
- Création d'un pannel de non experts pratiquants pour créer l'étiquette de pertinence clinique
    => Dans  le but  de  créer l'item d'impact  clinique
