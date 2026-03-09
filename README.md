TP1 : Prompt Engineering for Multi-Agent Systems

Description : 
    Ce TP explore les fondamentaux de l'Intelligence Artificielle Distribuée et les techniques avancées d'Ingénierie des Prompts. 

L'objectif est de comprendre comment concevoir, évaluer et optimiser des instructions pour les Grands Modèles de Langage (LLMs) afin de réaliser des tâches spécifiques, comme l'analyse de sentiment, en utilisant des frameworks comme LangChain.

Concepts Clés Abordés : 
Systèmes Multi-Agents: Modélisation des interactions entre agents intelligents pour une intelligence collective
Techniques de Prompting :
    Zero-shot : Classification sans exemples préalables.
    Few-shot : Utilisation d'exemples (paires Input-Output) pour guider le modèle.
    Chain-of-Thought (CoT) : Instructions étape par étape demandant au modèle de "réfléchir" avant de répondre.
    RAG (Retrieval Augmented Generation) : Architecture combinant LLM et bases de données vectorielles pour enrichir les réponses avec un contexte externe.

Configuration Technique : 
    Prérequis : 
        Python 3.x
        Clés API : OpenAI, Groq, Ollama (pour les modèles locaux comme qwen3.5:cloud).
        Installation des dépendances: 
            Bashpip install langchain langchain_openai langchain_groq langchain_ollama pandas tiktoken scikit-learn tqdm python-dotenv
        Variables d'environnement : 
            Créez un fichier .env à la racine du projet : 
                PlaintextOPENAI_API_KEY = votre_cle_openai
                GROQ_API_KEY=votre_cle_groq

Méthodologie d'Évaluation : 
Le projet utilise le jeu de données IMDB pour évaluer la performance des prompts via les métriques suivantes:
    Score Micro-F1 : Utilisé pour mesurer la précision globale en tenant compte des vrais positifs, faux positifs et faux négatifs.
    Échantillonnage Dynamique : Sélection aléatoire d'exemples few-shot pour éviter les biais de récence ou d'étiquette majoritaire.
    UtilisationInitialisation : Charger les données IMDB et les diviser en Examples et Gold Examples.
    Création du Prompt : Configurer les SystemMessage et HumanMessage.Exécution : Lancer l'évaluation sur 10 itérations pour observer la variabilité du modèle.

Résultats : Calcul de la moyenne et de l'écart-type du score F1