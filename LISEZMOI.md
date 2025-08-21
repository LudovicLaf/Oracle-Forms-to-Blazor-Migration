![alt text](https://github.com/LudovicLaf/forms-migration-pipeline2/blob/main/media/logo.png "logo")

Un outil d'automatisation qui transforme les applications Oracle Forms héritées en applications web .NET 9 Blazor modernes avec une sécurité de type complète, une validation et des points d'accès API.

![alt text](https://github.com/LudovicLaf/forms-migration-pipeline2/blob/main/media/regog.PNG "original")

<p float="left">
  <img src="https://github.com/LudovicLaf/forms-migration-pipeline2/blob/main/media/regoff.PNG" width="32%" />
  <img src="https://github.com/LudovicLaf/forms-migration-pipeline2/blob/main/media/regai.PNG" width="32%" />
  <img src="https://github.com/LudovicLaf/forms-migration-pipeline2/blob/main/media/regcl.PNG" width="32%" />
</p>

## Aperçu

Ce pipeline de migration répond au besoin critique de moderniser les applications Oracle Forms héritées sans perdre la logique métier ou l'expérience utilisateur. L'outil analyse automatiquement les exports XML d'Oracle Forms et génère des applications web .NET 9 Blazor complètes et compilables avec des fonctionnalités équivalentes.

### Fonctionnalités Clés

- **Analyse XML Automatisée** : Extraction intelligente de la structure des formulaires, des règles de validation et de la logique métier
- **Modes de Génération Doubles** : Génération alimentée par LLM (Claude/OpenAI) ou basée sur des modèles
- **Modèles Type-Safe** : Génération automatique de modèles C# avec annotations de données appropriées
- **Composants UI Modernes** : Blazor EditForm avec validation, composants d'entrée et design réactif
- **APIs CRUD Complètes** : Points d'accès RESTful avec documentation OpenAPI
- **Intégration Base de Données** : EF Core 9 avec fournisseurs SQLite/InMemory
- **Pipeline de Validation** : Vérifications qualité automatisées et rapports de migration
- **🆕 Intégration d'Agents IA** : Architecture extensible pour les workflows CrewAI, MCP et Roo Code

![alt text](https://github.com/LudovicLaf/forms-migration-pipeline2/blob/main/media/sixpoint.png "6 graph")

## Architecture Technique

### Composants du Pipeline

```mermaid
graph LR
    A[Oracle Forms XML] --> B[Analyseur]
    B --> C[Schéma]
    C --> D[Générateur]
    D --> E[Projet Blazor]
    E --> F[Validation & QA]
```

1. **Analyseur XML** : Extrait les métadonnées des formulaires, définitions de champs, règles de validation et déclencheurs
2. **Normalisateur de Schéma** : Convertit la structure Oracle Forms en format de schéma neutre
3. **Moteur d'Association d'Étiquettes** : Mappe intelligemment les étiquettes de formulaire aux champs d'entrée via analyse spatiale et sémantique
4. **Générateur de Code** : Produit des projets .NET 9 complets utilisant des modèles modernes
5. **Moteur de Validation** : Assure la qualité et la complétude de la migration

![alt text](https://github.com/LudovicLaf/forms-migration-pipeline2/blob/main/media/pipeline.png "pipeline")

## 🤖 Intégration d'Agents IA de Nouvelle Génération

### Évolution Architecturale : D'un Agent Unique à l'Orchestration Multi-Agents

Ce pipeline représente l'architecture fondamentale pour la collaboration d'agents IA à l'échelle entreprise. L'implémentation actuelle démontre les concepts de base qui s'adaptent naturellement aux systèmes multi-agents de production.

#### **Intégration du Protocole de Contexte de Modèle (MCP)**

**Implémentation Actuelle** : Intégration API directe pour la génération de code
**Évolution MCP** : Protocole standardisé pour le partage d'outils et de ressources

```python
# Architecture Future du Serveur MCP
class FormsMigrationMCPServer:
    def __init__(self):
        self.tools = {
            "parse_oracle_forms": self.parse_forms_xml,
            "generate_blazor_component": self.generate_component,
            "validate_migration": self.run_validation,
            "analyze_business_logic": self.extract_triggers
        }

    def expose_resources(self):
        return {
            "forms_schema": self.current_schema,
            "migration_patterns": self.pattern_library,
            "validation_rules": self.quality_metrics
        }
```

**Proposition de Valeur** :

- **Accès Universel aux Outils** : Tout agent compatible MCP peut exploiter les capacités d'analyse Forms
- **Persistance du Contexte** : Connaissances de migration partagées entre les sessions d'agents
- **Intégration Écosystème** : Intégration native avec VSCode, Claude Desktop et outils d'entreprise

#### **Orchestration Multi-Agents CrewAI**

**Limitation Actuelle** : Traitement séquentiel, mono-thread
**Amélioration CrewAI** : Équipes d'agents spécialisés avec collaboration basée sur les rôles

```yaml
# Configuration Future d'Équipe d'Agents
migration_crew:
  agents:
    - name: "Analyseur Forms"
      role: "Expert Systèmes Hérités"
      goal: "Analyser et catégoriser les composants Oracle Forms"
      tools: [forms_parser, schema_extractor, trigger_analyzer]

    - name: "Concepteur Architecture"
      role: "Stratège Modernisation"
      goal: "Mapper les modèles hérités vers des équivalents Blazor modernes"
      tools: [pattern_matcher, ui_designer, api_architect]

    - name: "Générateur Code"
      role: "Développeur Full-Stack"
      goal: "Générer des applications Blazor prêtes pour la production"
      tools: [blazor_generator, ef_modeler, api_builder]

    - name: "Assurance Qualité"
      role: "Validateur Migration"
      goal: "Assurer la parité fonctionnelle et la qualité du code"
      tools: [test_runner, validator, performance_analyzer]

  process: "hierarchical" # Manager coordonne les équipes spécialisées
  memory: true # Contexte persistant entre migrations
```

**Bénéfices Opérationnels** :

- **Traitement Parallèle** : Plusieurs formulaires analysés simultanément
- **Expertise Spécialisée** : Chaque agent optimisé pour des connaissances de domaine spécifiques
- **Apprentissage Adaptatif** : Performance de l'équipe s'améliore avec chaque projet de migration
- **Humain-dans-la-Boucle** : Escalade transparente pour décisions de logique métier complexes

#### **Intégration Développement Autonome Roo Code**

**Approche Actuelle** : Workflow génération-et-validation
**Amélioration Roo Code** : Développement continu, conscient du contexte

```python
# Intégration Future Roo Code
class AutonomousMigrationAgent:
    def __init__(self):
        self.memory_bank = MigrationMemoryBank()
        self.context_manager = ProjectContextManager()

    async def autonomous_migration(self, forms_xml):
        # Roo Code maintient le contexte projet entre itérations
        await self.setup_project_context(forms_xml)

        # Développement itératif avec persistance mémoire
        while not self.migration_complete():
            generated_code = await self.generate_next_component()
            test_results = await self.run_validation_tests()

            if test_results.failed:
                await self.debug_and_refine(test_results)

            # Mise à jour banque mémoire avec apprentissages
            self.memory_bank.store_pattern(
                pattern=self.current_pattern,
                solution=generated_code,
                validation=test_results
            )
```

**Avantages Stratégiques** :

- **Mémoire Contextuelle** : Chaque migration s'appuie sur les apprentissages de projets précédents
- **Code Auto-Réparant** : Cycles automatiques de débogage et raffinement
- **Intégration Entreprise** : Intégration directe avec CI/CD et workflows de développement
- **Amélioration Continue** : Qualité de migration s'améliore de manière autonome

### Modèle de Collaboration Humain-IA Hybride

```mermaid
graph TB
    subgraph "Expertise Humaine"
        H1[Révision Logique Métier]
        H2[Décisions Architecture]
        H3[Approbation Qualité]
    end

    subgraph "Couche Agents IA"
        A1[Agent Analyseur Forms]
        A2[Agent Générateur Code]
        A3[Agent Validation]
        A4[Agent Intégration]
    end

    subgraph "Couche Protocole MCP"
        M1[Registre Outils]
        M2[Dépôt Ressources]
        M3[Gestionnaire Contexte]
    end

    H1 -.->|Guidance| A1
    A1 -->|Outils| M1
    A2 -->|Code| M2
    A3 -->|Résultats| H3
    M3 -->|Contexte| A4
```

### Migration vers Architecture Agents de Production

**Phase 1** : Pipeline actuel (✅ Terminé)

- Génération mono-agent avec modes template/LLM
- Vérifications de validation et qualité de base
- Preuve de concept pour transformation Oracle Forms

**Phase 2** : Intégration MCP (🔄 Prêt pour Développement)

- Exposer outils de migration comme serveurs MCP
- Permettre partage de ressources inter-agents
- Intégration avec Roo Code et IDEs d'entreprise

**Phase 3** : Orchestration CrewAI (📋 Planifié)

- Déployer équipes d'agents spécialisés
- Implémenter délégation de tâches hiérarchique
- Ajouter workflows d'approbation humain-dans-la-boucle

**Phase 4** : Opérations Autonomes (🚀 Vision)

- Qualité de migration auto-améliorante
- Traitement parallèle à l'échelle entreprise
- Modernisation continue des systèmes hérités

### Structure Projet Généré

```
ProjectName/
├── ProjectNameApp.csproj          # Fichier projet .NET 9 Web App
├── Program.cs                     # Configuration hébergement Blazor Web App
├── App.razor                      # Composant racine avec routage
├── Components/
│   ├── Layout/MainLayout.razor    # Layout application
│   └── ProjectNameForm.razor      # Composant formulaire principal
├── Models/ProjectNameRecord.cs    # Modèle de données type-safe
├── Data/ProjectNameContext.cs     # EF Core DbContext
├── Api/ProjectNameApi.cs          # Points d'accès Minimal API
├── wwwroot/css/site.css          # Style moderne
└── .mcp/                         # 🆕 Intégration MCP
    ├── tools.json               # Outils migration exposés
    └── resources.json           # Ressources projet partagées
```

![alt text](https://github.com/LudovicLaf/forms-migration-pipeline2/blob/main/media/structure.PNG "structure")

## Démarrage Rapide

### Prérequis

- Python 3.11+
- .NET 9 SDK (optionnel, pour tests de compilation)
- Clé API pour Claude ou OpenAI (pour génération LLM)

## Extraction Oracle Forms vers XML

```powershell
Get-ChildItem ".\Forms\*.fmb" | ForEach-Object {
    & "C:\Oracle\Middleware\Oracle_Home\forms\templates\scripts\frmf2xml.bat" OVERWRITE=YES $_.FullName
}
```

### Installation

```bash
# Cloner le dépôt
git clone <repository-url>
cd forms-migration-pipeline

# Configurer environnement Python
python -m venv venv
source venv/bin/activate  # Sur Windows: venv\Scripts\activate

# Installer dépendances
pip install -r requirements.txt

# Configurer environnement
cp .env.example .env
# Éditer .env avec vos clés API
```

### Configuration

```env
# Fournisseur LLM (claude ou openai)
PROVIDER=claude
CLAUDE_API_KEY=your_key_here
OPENAI_API_KEY=your_key_here

# Mode génération (true pour LLM, false pour templates)
USE_LLM=true

# Fournisseur base de données
DEFAULT_DB=sqlite

# 🆕 Intégration Framework Agents
ENABLE_MCP=false           # Activer mode serveur MCP
ENABLE_CREWAI=false        # Activer orchestration multi-agents
ROO_CODE_INTEGRATION=false # Activer mode autonome Roo Code
```

### Utilisation

1. **Placer les exports XML Oracle Forms** dans `input/xml-files/`
2. **Exécuter le pipeline de migration** :
   ```bash
   python scripts/migration_pipeline.py
   ```
3. **Trouver les projets générés** dans `output/blazor-projects/`

![alt text](https://github.com/LudovicLaf/forms-migration-pipeline2/blob/main/media/process.png "process")

## Exemples de Migration

### Formulaire Page d'Accueil Client

**Formulaire Oracle Source** : Interface client-serveur traditionnelle avec boutons de navigation multiples

**Application Blazor Générée** : Application web moderne avec :

- Rendu côté serveur avec composants interactifs
- Layout de grille de boutons réactif
- Calculateur d'intérêts intégré avec validation temps réel
- Journalisation d'actions avec persistance base de données
- Points d'accès API RESTful

### Avant & Après : Modernisation de Formulaire

<p float="left">
  <img src="https://github.com/LudovicLaf/forms-migration-pipeline2/blob/main/media/detailsog.PNG" width="49%" />
  <img src="https://github.com/LudovicLaf/forms-migration-pipeline2/blob/main/media/detailscl.PNG" width="49%" />
</p>

### Intelligence de Mappage de Champs

Le pipeline gère automatiquement les mappages de champs complexes :

| Propriété Oracle Forms | Composant Blazor              | Validation                    |
| ---------------------- | ----------------------------- | ----------------------------- |
| `DataType="Number"`    | `<InputNumber>`               | Attributs `[Range]`           |
| `DataType="Date"`      | `<InputDate>` avec `DateOnly` | Validation de date            |
| `Required="true"`      | Attribut `[Required]`         | Validation client & serveur   |
| `MaximumLength="50"`   | `[StringLength(50)]`          | Validation de longueur        |
| `ItemType="List Item"` | `<InputSelect>`               | Liste déroulante avec options |

## Comparaison des Modes de Génération

### Génération Alimentée par LLM vs Basée sur Templates

![alt text](https://github.com/LudovicLaf/forms-migration-pipeline2/blob/main/media/comp.png "comp")

**Original**

![alt text](https://github.com/LudovicLaf/forms-migration-pipeline2/blob/main/media/managerog.PNG "process")

**Hors ligne et Anthropic**

<p float="left">
  <img src="https://github.com/LudovicLaf/forms-migration-pipeline2/blob/main/media/manageroff.PNG" width="49%" />
  <img src="https://github.com/LudovicLaf/forms-migration-pipeline2/blob/main/media/managercl.PNG" width="49%" />
</p>

## Fonctionnalités Avancées

### Algorithme d'Association d'Étiquettes

Le pipeline utilise une analyse spatiale et sémantique sophistiquée pour mapper les étiquettes de formulaire aux champs d'entrée :

1. **Analyse Spatiale** : Considère le positionnement X/Y et les relations de canvas
2. **Correspondance Sémantique** : Correspondance de chaînes floue avec synonymes spécifiques au domaine
3. **Résolution de Conflits** : Assure des relations étiquette-champ un-à-un
4. **Score de Qualité** : Classe les associations par niveau de confiance

![alt text](https://github.com/LudovicLaf/forms-migration-pipeline2/blob/main/media/algo.png "algo")

### Pipeline de Validation

L'assurance qualité complète garantit la précision de la migration :

```mermaid
graph LR
    A[Projet Généré] --> B[Vérification Structure Fichier]
    B --> C[Analyse Composant]
    C --> D[Validation API]
    D --> E[Rapport]
```

**Métriques de Validation** :

- Complétude des fichiers (fichiers projet requis)
- Détection et mappage des champs d'entrée
- Préservation des règles de validation
- Génération de points d'accès API
- Préparation à la compilation

![alt text](https://github.com/LudovicLaf/forms-migration-pipeline2/blob/main/media/valid.PNG "validation")

## Comparaison de la Stack Technologique

### Du Hérité au Moderne

- **Ère Oracle Forms** : Client-serveur, bureau uniquement, propriétaire
- **Pont de Migration** : Pipeline de transformation automatisé
- **Blazor Moderne** : Basé web, réactif, prêt cloud, open-source

![alt text](https://github.com/LudovicLaf/forms-migration-pipeline2/blob/main/media/stack.png "stack")

## Options de Fournisseur de Base de Données

![alt text](https://github.com/LudovicLaf/forms-migration-pipeline2/blob/main/media/data.png "databases")

## Vitrine de Migration Réelle

### OpenAI

<p float="left">
  <img src="https://github.com/LudovicLaf/forms-migration-pipeline2/blob/main/media/loginog.PNG" width="49%" />
  <img src="https://github.com/LudovicLaf/forms-migration-pipeline2/blob/main/media/loginai.PNG" width="49%" />
</p>

### Anthropic

<p float="left">
  <img src="https://github.com/LudovicLaf/forms-migration-pipeline2/blob/main/media/detailsog.PNG" width="49%" />
  <img src="https://github.com/LudovicLaf/forms-migration-pipeline2/blob/main/media/detailscl.PNG" width="49%" />
</p>

### Hors ligne

<p float="left">
  <img src="https://github.com/LudovicLaf/forms-migration-pipeline2/blob/main/media/transog.PNG" width="49%" />
  <img src="https://github.com/LudovicLaf/forms-migration-pipeline2/blob/main/media/transoff.PNG" width="49%" />
</p>

## Dépannage

### Problèmes Courants

**Erreurs d'Analyse XML** :

- Vérifier la validité du fichier XML et le format d'export Oracle Forms
- Vérifier les caractères spéciaux dans les noms de champs ou étiquettes

**Échecs de Génération LLM** :

- Vérifier la configuration de la clé API
- Vérifier les limites de taux et la disponibilité du modèle
- Revenir au mode template si nécessaire

**Erreurs de Compilation** :

- S'assurer que .NET 9 SDK est installé
- Vérifier les instructions using générées et les namespaces
- Réviser les exigences d'attributs de validation

### Mode Debug

Activer la journalisation verbeuse :

```bash
DEBUG=true python scripts/migration_pipeline.py
```

## Feuille de Route Future

![alt text](https://github.com/LudovicLaf/forms-migration-pipeline2/blob/main/media/road.png "roadmap")

### 🎯 Feuille de Route Agents IA Entreprise

**1** : Implémentation Serveur MCP

- Exposer outils de migration comme services MCP standardisés
- Intégration avec Claude Desktop et VSCode
- Partage de ressources pour apprentissage inter-projets

**2** : Architecture Multi-Agents CrewAI

- Déployer équipes d'agents spécialisés pour traitement parallèle
- Implémenter coordination de tâches hiérarchique
- Ajouter workflows d'approbation humain-dans-la-boucle

**3** : Intégration Autonome Roo Code

- Développement de projet conscient du contexte
- Génération de code auto-réparant et raffinement
- Intégration pipeline CI/CD d'entreprise

**4** : Déploiement Échelle Production

- Fonctionnalités sécurité et conformité entreprise
- Architecture de déploiement cloud évolutive
- Analyse avancée et surveillance performance

## Licence

Ce projet et toute propriété intellectuelle associée sont propriétaires et confidentiels. Tous droits réservés. L'utilisation, reproduction ou distribution non autorisée est strictement interdite.

## Support

Pour questions techniques, demandes de licence ou support entreprise, veuillez contacter notre équipe directement.

---

**Transformez des décennies d'investissement Oracle Forms en applications web modernes. Du bureau hérité au cloud-natif en minutes, pas en mois.**

**🚀 Prêt pour l'orchestration d'agents IA à l'échelle entreprise et les workflows de développement autonomes.**
