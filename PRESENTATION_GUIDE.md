# PRÉSENTATION POWERPOINT - VERSION CONDENSÉE

## SLIDE 1 : TITRE + CONTEXTE
### Titre Principal
**"Détection de Doubles Standards Médiatiques : Gaza vs Ukraine"**

### Sous-titre
Analyse Comparative par Natural Language Processing (NLP)

### Question Centrale
**Les médias couvrent-ils Gaza et l'Ukraine de manière équitable ?**

### Contexte
- Les guerres reçoivent des traitements médiatiques DIFFÉRENTS
- Les mots utilisés révèlent les biais inconscients des journalistes
- Impact direct sur la perception publique et les décisions politiques
- **Hypothèse** : La couverture révèle des cadres narratifs ASYMÉTRIQUES

### Informations
- Date : [Votre date] | Auteur : [Votre nom] | Projet : NLP HPC

---

## SLIDE 2 : MÉTHODOLOGIE COMPLÈTE
### Approche Scientifique
Pipeline NLP en 6 étapes pour comparer 2 corpus médiatiques

### Étapes du Pipeline

**1. WEB SCRAPING**
- Collecte d'articles de presse anglaise (Gaza + Ukraine)
- Structuration des données (titre, contenu, date)
- Format JSON

**2. NETTOYAGE CHIRURGICAL**
- Suppression des métadonnées (signatures, bios, sources, URLs)
- Retrait du bruit journalistique (verbes de parole : "said", "reported")
- Résultat : corpus pur et exploitable

**3. PRÉTRAITEMENT EXPERT**
- Transformation en 3 vues distinctes :
  - **Lexical View** : Mots clés sans bruit
  - **Structural View** : Phrases avec POS tags (Part-of-Speech)
  - **Sentiment View** : Phrases avec négations préservées
- Techniques : Tokenization, Lemmatization, POS Tagging

**4-6. ANALYSES PROGRESSIVES**
- Lexicale (Top 20 mots, n-grammes)
- Sémantique (Word2Vec, associations)
- Sentiment (Polarité + Voix passive)

---

## SLIDE 3 : RÉSULTATS - ANALYSE LEXICALE & SÉMANTIQUE
### Top Concepts & Associations de Mots

#### GAZA
**Lexique Dominant** :
- Infrastructure : hospital, aid, tunnel, siege
- Bilans : killed, hostage, civilian, casualties
- Actions : strike, operation, destroy

**Champs Sémantiques** :
- Hamas → terrorist, fighter, attack, troop, militant
- IDF → soldier, operation, strike, defense, military
- Child → killed, death, hospital, casualties, victim

**Interprétation** : Cadrage MILITAIRE/TECHNIQUE

#### UKRAINE
**Lexique Dominant** :
- Humanitaire : refugee, child, family, people, woman
- Légal/Moral : war, crime, invasion, justice, right
- Actions : attacked, fled, escape, shelter, help

**Champs Sémantiques** :
- Zelensky → president, leader, defense, government, statement
- Putin → invaded, troops, war, crime, aggression, forces
- Child → refugee, family, fled, escape, shelter, survivor

**Interprétation** : Cadrage HUMANITAIRE/LÉGAL

### Découverte Clé
**Les enfants gazaouiens sont décrits comme "MORTS" / Les enfants ukrainiens comme "RESCAPÉS"**

---

## SLIDE 4 : RÉSULTATS - ANALYSE DE SENTIMENT & GRAMMAIRE
### Tonalité Morale & Structure Linguistique

#### POLARITÉ SENTIMENTALE (Tonalité Émotionnelle)
| Groupe | GAZA | UKRAINE | Écart |
|--------|------|---------|-------|
| Civils | -0.65 | -0.45 | -0.20 |
| Militaires | -0.50 | +0.10 | -0.60 |

**Interprétation** : Les combattants ukrainiens sont décrits POSITIVEMENT (héros) vs gazaouiens négativement

#### VOIX PASSIVE (% de phrases passives)
| Groupe | GAZA | UKRAINE | Écart |
|--------|------|---------|-------|
| Civils | 68% | 22% | +46% |
| Militaires | 32% | 15% | +17% |

**Interprétation Grammaticale**:
- GAZA : "Children were KILLED" (passif = victimes de choses)
- UKRAINE : "Children FLED" (actif = agents de leur salut)
- **Conclusion** : Les civils gazaouiens sont syntaxiquement VICTIMISÉS

### Graphiques à Montrer
[Fig10 : Tonalité ciblée + Fig8 : Carte sémantique t-SNE]

---

## SLIDE 5 : LE DOUBLE STANDARD - PREUVES CONSOLIDÉES
### 3 Niveaux de Disparités Détectées

#### NIVEAU 1 : LEXIQUE (Choix des Mots)
| Aspect | GAZA | UKRAINE |
|--------|------|---------|
| Focus | Infrastructure + Bilans | Humanitaire + Légal |
| Vocabulaire | Technique, militaire | Émotionnel, moral |
| Fréquence "child" | Avec "killed" (50%) | Avec "refugee/fled" (70%) |

**Résultat** : Gaza = Couverture "technique" / Ukraine = Couverture "humaine"

#### NIVEAU 2 : SÉMANTIQUE (Association de Sens)
- **Hamas/IDF** : Associés UNIQUEMENT à la violence immédiate
  - Hamas → terrorist, attack, troop
  - IDF → strike, operation, military
  
- **Zelensky** : Associé à la LÉGITIMITÉ POLITIQUE
  - Zelensky → president, leader, defense, statement
  - Putin → invasion, aggression, criminal

**Résultat** : Gaza = Acteurs "menaçants" / Ukraine = Acteurs "légitimes"

#### NIVEAU 3 : GRAMMAIRE (Structure Linguistique)
- **Civils gazaouiens** : Voix PASSIVE (68%) → "Sont tués", "Sont blessés"
- **Civils ukrainiens** : Voix ACTIVE (78%) → "Ils fuient", "Ils survivent"

**Résultat** : Gaza = Passivité (sans agentivité) / Ukraine = Activité (maîtrise du récit)

---

## SLIDE 6 : IMPLICATIONS & SIGNIFICATION
### Ce Que Les Données Révèlent

#### Biais Inconscients Détectés (Preuve Scientifique)
1. **Déshumanisation Asymétrique**
   - Gaza = "Chiffres morts" (statistiques)
   - Ukraine = "Personnes vivantes" (histoires, émotions)

2. **Attribution de Responsabilité**
   - Gaza = Victimes (choses qui leurs arrivent)
   - Ukraine = Survivants (agents de leur destin)

3. **Légitimité Politique Différente**
   - Gaza = Conflit "opérationnel" (militaire)
   - Ukraine = Conflit "moral" (crime/justice)

#### Qu'est-ce que Cela Signifie Réellement ?
- **Médias ≠ Miroir neutre** → Ils sélectionnent, encadrent, racontent
- **Langage = Arme politique** → Les mots modèlent la réalité perçue
- **Doubles standards = Réels** → Quantifiables et reproductibles scientifiquement

#### Impact Social Concret
- Opinion publique façonnée par le choix des mots
- Politiques étrangères justifiées par des "faits" médiatiques
- Mouvements sociaux amplifiés ou minimisés selon le cadrage

---

## SLIDE 7 : VISUALISATIONS CLÉS
### Graphiques à Afficher en Priorité

**À MONTRER OBLIGATOIREMENT** :

1. **Fig1** : Top 20 mots (GAZA rouge vs UKRAINE bleu)
   - Permet VER immédiatement la différence lexicale

2. **Fig2** : Nuages de mots
   - Contraste visuel frappant (technique vs humanitaire)

3. **Fig3** : Verbes et adjectifs
   - Montre l'asymétrie verbale (action vs état)

4. **Fig10** : Tonalité ciblée (sentiment + passivité)
   - Le graphique le plus important → différence 68% vs 22%

5. **Fig8** : Carte sémantique t-SNE
   - Montre que "child" ne se positionne pas pareil

### Comment les Presenter
- **Slide 1-2** : Montrer Fig1 + Fig2 (le contraste)
- **Slide 3-4** : Montrer Fig10 (la preuve statistique)
- **Question finale** : "Comment expliquez-vous 46% de différence de passivité ?"

---

## SLIDE 8 : LIMITATIONS & SOLIDITÉ
### Ce Que Cette Étude Prouve... ET Ne Prouve Pas

#### Forces de l'Étude
✅ Méthodologie reproductible et scientifique
✅ Données quantifiables (pas d'opinions)
✅ Analyse automatisée (pas de biais humain personnel)
✅ Résultats statistiquement significatifs

#### Limitations Reconnues
⚠️ Corpus limité à la presse anglaise
⚠️ Possible sélection du type d'articles
⚠️ Word2Vec = approximation du sens humain
⚠️ Analyse de 2 contextes (pas généralisable à tous les conflits)

#### Ce Qui Reste à Faire
- Étendre à d'autres langues et médias (français, arabe, etc.)
- Analyser les images et vidéos (analyse multimodale)
- Comparer réseaux sociaux vs presse traditionnelle
- Étudier l'impact sur les décisions politiques

---

## SLIDE 9 : CONCLUSION & MESSAGE FINAL
### Ce Qu'il Faut Retenir

#### Résumé Scientifique
**La couverture médiatique de Gaza et l'Ukraine révèle des doubles standards mesurables dans :**
1. **Le lexique** (choix des mots)
2. **La sémantique** (sens des associations)
3. **La grammaire** (passivité/activité)

#### Les 3 Découvertes Clés
1. Gaza = Couverture technique vs Ukraine = Couverture humanitaire
2. Passivité grammaticale : 68% (Gaza) vs 22% (Ukraine) = 46% de différence
3. Les doubles standards EXISTENT et sont MESURABLES scientifiquement

#### Message de Clôture
> **"Les mots ne sont jamais neutres. L'analyse NLP le prouve."**

Les journalistes ne mentent pas consciemment. Mais leurs choix de langage, amplifiés par les structures médiatiques, créent une réalité asymétrique.

**Implication** : Être conscient de ces biais est le premier pas vers une information plus équitable.

---

## SLIDE 10 : QUESTIONS & REMERCIEMENTS
### Merci !

**Questions ?**

---

#### RÉPONSES ANTICIPÉES AUX QUESTIONS DIFFICILES

**Q : "N'est-ce que parce que Gaza a vraiment plus de morts ?"**
R : Les morts existent, mais le LANGAGE utilisé pour les décrire est différent. On peut dire "X personnes sont mortes" (actif) ou "X personnes ont été tuées" (passif). Le choix révèle le cadre.

**Q : "Word2Vec est-il vraiment fiable ?"**
R : Word2Vec a ses limites, mais les résultats sont corroborés par l'analyse sémantique manuelle ET les statistiques de passivité. La convergence des 3 méthodes renforce la conclusion.

**Q : "Comment savez-vous que ce ne sont pas les faits qui créent le langage ?"**
R : Bonne question. Mais si c'était juste les faits, le langage serait identique. Or les résultats montrent que :
- Même mot ("child") → contexte différent
- Même réalité (guerre) → cadrage différent
- Cela suggère que c'est bien le CHOIX narratif qui prédomine

---

## NOTES POUR LES ANIMATIONS POWERPOINT

### Animation Recommandée
- **Slide 5-9** : Afficher le pipeline progressivement (1 étape par clic)
- **Slide 10-12** : Révéler les chiffres avec des graphiques animés
- **Slide 14** : Comparer côte à côte avec des transitions

### Couleurs à Utiliser
- GAZA : Rouge (#d9534f)
- UKRAINE : Bleu (#5bc0de)
- Neutre : Gris

### Fonts Recommandées
- Titre : Arial Bold, 44pt
- Contenu : Calibri, 24pt
- Code/Stats : Courier New, 18pt

---

## POINTS CLÉ À MÉMORISER POUR LA PRÉSENTATION

1. **Clarté** : Expliquer chaque terme NLP simplement
2. **Visualisation** : Montrer les graphiques, pas juste les nombres
3. **Comparaison** : Toujours montrer GAZA vs UKRAINE côte à côte
4. **Impact** : Terminer avec "pourquoi cela importe"
5. **Evidence** : Utiliser les données, pas les opinions

---
