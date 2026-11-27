# Guides interactifs PFMP & 2 Fiches d'Activités — Première Bac Pro Métiers de la Sécurité (1re BPMS)

**Lycée François Arago (Villeneuve-Saint-Georges) — Académie de Créteil**  
Portail statique 100 % hors-ligne (HTML / CSS / JavaScript vanilla, zéro dépendance externe) conçu pour guider les élèves de **Première BPMS** en autonomie dans la rédaction de leur **Dossier d'Expériences Professionnelles (bilan des 2 ans de PFMP + 2 Fiches d'Activités)**.

## Contenu du dépôt

```text
.
├── index.html                                           # Portail d'accueil (choix de la dominante + suivi en direct)
├── surete.html                                          # Guide interactif — Dominante « Sûreté & Sécurité Privée » (APS)
├── incendie.html                                        # Guide interactif — Dominante « Sécurité Incendie » (Bases SSIAP 1)
├── trames/
│   ├── Trame_Premiere_PFMP_2_Fiches_Surete.docx         # Trame Word élève — Sûreté (2 fiches APS)
│   ├── Trame_Premiere_PFMP_2_Fiches_Incendie.docx       # Trame Word élève — Sécurité Incendie (2 fiches SSIAP 1)
│   ├── Guide_Premiere_PFMP_2_Fiches_Surete.docx         # Guide méthodologique imprimable — Sûreté
│   └── Guide_Premiere_PFMP_2_Fiches_Incendie.docx       # Guide méthodologique imprimable — Sécurité Incendie
├── .nojekyll                                            # Désactive le traitement Jekyll sur GitHub Pages
└── README.md
```

## Les 2 fiches ciblées par dominante

### Dominante « Sûreté & Sécurité Privée » (Bases Carte Pro APS — Livre VI du CSI)
- **Fiche 01 :** Accueillir, contrôler les accès et filtrer le public *(Passerelle Terminale : `A1.1C2` / `A4.1C1`)*
- **Fiche 02 :** Effectuer une ronde de sûreté et traiter une anomalie *(Passerelle Terminale : `A4.1C1`)*

### Dominante « Sécurité Incendie » (Bases du SSIAP 1)
- **Fiche 01 :** Vérifier et maintenir en état les moyens de secours incendie *(Passerelle Terminale : `A2.3C6`)*
- **Fiche 02 :** Exploiter le SSI : interpréter une alarme, effectuer la levée de doute et alerter *(Passerelle Terminale : `A2.2C1 / C2 / C3`)*

## Fonctionnalités pédagogiques

- **Navigation pas-à-pas en 19 micro-étapes** (5 grandes parties) avec menu latéral repliable adapté à l'écran partagé à côté de Word.
- **Sauvegarde automatique locale (`localStorage`)** via deux clés indépendantes des guides de Terminale :
  - `pfmp_1re_surete_v1` (Sûreté)
  - `pfmp_1re_incendie_v1` (Sécurité Incendie)
- **Planificateur des 2 fiches en temps réel** alimentant automatiquement les cartouches d'en-tête, les amorces de compétences, la trame copiable et la fiche imprimable.
- **Suivi rubrique par rubrique (R1 à R6)** distinct pour F01 et F02 en Partie 3.
- **Boîte à outils rédactionnelle cliquable** (connecteurs chronologiques et verbes métier copiés en un clic).
- **Modèles complets commentés (niveau Première)** et **Grille interactive « Feu Vert » (10 critères)** avec boutons de saut direct « Aller corriger → ».
- **Téléchargement direct des trames et guides Word (`.docx`)** + impression propre (`@media print`).

## Mise en ligne sur GitHub Pages (3 étapes)

1. Créez un nouveau dépôt public sur GitHub (ex. `1bpms-guides-pfmp`).
2. Déposez l'ensemble des fichiers et le dossier `trames/` à la racine de la branche `main`.
3. Dans **Settings → Pages → Build and deployment**, sélectionnez **Deploy from a branch**, choisissez la branche **`main`** et le dossier **`/ (root)`**, puis cliquez sur **Save**.

Le portail sera accessible en quelques secondes à l'adresse `https://<votre-identifiant>.github.io/<nom-du-depot>/`.

---
*Lycée François Arago (Villeneuve-Saint-Georges) — @B.DOL*
