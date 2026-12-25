# MALEADS 🇲🇦
> **M**aroc **A**nnuaire **L**ocal d'**E**ntreprises **A**uthentifiées par les **D**onnées (JAL · BO) — **S**tructurées (SEO)

**Le 1er accélérateur de visibilité digitale au Maroc.**
Nous identifions automatiquement les entreprises nouvellement créées ou en mutation via les données
officielles (JAL / Bulletin Officiel) qui n'ont encore aucune présence web, puis nous leur livrons une
vitrine digitale clé en main : fiche optimisée, référencement local et conseils SEO — pour qu'elles
existent, soient trouvées et conquièrent leurs premiers clients dès le lancement.

[![Status](https://img.shields.io/badge/status-active-brightgreen)](#)
[![License](https://img.shields.io/badge/license-MIT-blue)](#)
[![Data source](https://img.shields.io/badge/data-JAL%20·%20BO-orange)](#)
[![SEO](https://img.shields.io/badge/structured%20data-JSON--LD-green)](#)
[![Casablanca](https://img.shields.io/badge/📍-Casablanca%2C%20Morocco-red)](#)

---

## 🔍 Ce que fait MALEADS
1. **Détection** — ingestion des annonces légales (JAL) & du Bulletin Officiel (BO) pour repérer les entités fraîchement immatriculées ou en mutation.
2. **Authentification** — chaque fiche est vérifiée à la source (RC, adresse, activité). Zéro doublon, zéro entreprise fantôme.
3. **Vitrine digitale** — génération de fiches optimisées + données structurées (schema.org / JSON-LD) pour Google & Maps.
4. **SEO local** — référencement pensé pour Casablanca et les villes du Maroc.

## 🗂️ Architecture des dépôts
| Dépôt | Rôle |
|---|---|
| [`jal-bo-ingest`](#) | Pipeline d'ingestion & parsing des données JAL / BO |
| [`entity-resolution`](#) | Déduplication & rapprochement des entités (RC / ICE) |
| [`showcase-generator`](#) | Génération des vitrines digitales clé en main |
| [`seo-structured-data`](#) | Markup schema.org / JSON-LD des fiches |
| [`annuaire-api`](#) | API & annuaire public MALEADS |
| [`handbook`](#) | Documentation produit, méthode & SEO |
| [`.github`](#) | Fichiers de communauté (issue/PR templates, CODE_OF_CONDUCT) |

## 🧰 Stack technique *(à adapter à votre réalité)*
`Python` · `Node.js` · `PostgreSQL` · `Elasticsearch` · `schema.org / JSON-LD` · `CI/CD GitHub Actions`

## 📬 Contact
📍 Bd 11 Janvier, 2 Rue Essanaoubar, Casablanca, Maroc
📞 / WhatsApp Business : **+212 722 14 78 32**
✉️ **agence.maleads@gmail.com**
🌐 **maleads.ma**

## 🌐 Suivez-nous
[TikTok](https://www.tiktok.com/@MALEADS) · [Instagram](https://www.instagram.com/ma_leads) · [YouTube](https://www.youtube.com/@MALEADS) · [LinkedIn](https://www.linkedin.com/company/agence-maleads)

---
<sub>⚠️ Remplacez les liens `(#)` par vos vrais dépôts une fois créés. Ajustez la stack aux technologies réellement utilisées.</sub>
