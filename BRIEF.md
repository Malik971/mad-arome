# BRIEF — Mada Arôme

> Document de cadrage du site Shopify B2B premium Mada Arôme.
> Statut : validé le 2026-05-27. Source de vérité pour toute l'exécution.

---

## 0. Charte d'exécution (non négociable)

À relire avant chaque session de code. Si une décision visuelle ou rédactionnelle n'est pas couverte ici, demander, ne pas improviser.

### Esthétique : ce qui est interdit

- Tirets cadratins (—) en décoration systématique dans les titres et listes
- Animations flottantes ou décoratives (bulles, particules, lignes animées, halo)
- Dégradés violet/bleu typiques des maquettes IA
- Glassmorphism, effets de verre dépoli, backdrop-blur
- Coins ultra arrondis partout. Plafond `border-radius` 2 à 4px sur la plupart des surfaces ; pills uniquement quand nécessaire (swatches de variante)
- Ombres lourdes ou glow lumineux
- Sections surchargées (pas plus de 3 blocs de contenu par fold sans respiration)
- Icônes génériques futuristes type Lucide ou Heroicons par défaut. Préférer des icônes au trait, dessinées sur mesure
- Spacing exagéré façon landing SaaS (200px+ entre sections)
- Carrousels en autoplay
- Micro-animations sur chaque élément (fade-in au scroll, hover scale partout)
- Fonds « cinematic AI » : halos radiaux, lens flare, lumière ambiante, textures cosmiques génératives

### Esthétique : ce qui est attendu

- Surfaces plates, coins droits ou à peine adoucis (0 à 2px)
- Motion uniquement fonctionnelle (ouverture menu, slide du tiroir panier)
- Spacing retenu : sections 60 à 100px desktop, 40 à 60px mobile
- Hiérarchie typographique nette, grands espaces blancs, peu de graisses excessives
- Icônes au trait sur mesure, à la taille du contexte
- Filets fins or affiné `#B8924A` pour les séparateurs, jamais d'ombre

### Copywriting : vocabulaire à utiliser

Maison, sélection, parcelle, terroir, fermentation, affinage, profil aromatique, lot, traçabilité, Bourbon, caviar, gousse charnue, taux de vanilline.

### Copywriting : vocabulaire banni

- Mots marketing FR : délicieux, magique, incroyable, top, le meilleur, authentique, passion
- « Premium » : autorisé une seule fois dans la baseline de marque
- Jargon startup EN : disruptive, growth, scale, unlock, empower, seamless, next-gen
- Ton lifestyle Instagram

### Règles de rédaction

- Français formel, vouvoiement
- Sentence case sur titres, boutons, labels
- Concret et sensoriel plutôt qu'émotionnel : « notes boisées de cacao et pruneau » plutôt que « saveur incomparable »
- Précision technique dès que possible : taux de vanilline en %, parcelle, date de récolte, conditionnement en grammes
- Pas d'emojis

---

## 1. Résumé de la structure actuelle (Dawn)

Le thème est Dawn 15.x officiel Shopify (sans personnalisation). Inventaire :

- **`layout/`** : 2 fichiers, `theme.liquid` (layout principal) et `password.liquid`.
- **`sections/`** : 51 sections Dawn standard (header, footer, image-banner, featured-collection, collage, slideshow, multicolumn, multirow, contact-form, newsletter, rich-text, video, etc.) plus sections `main-*` pour chaque template (product, collection, cart, blog, customers/*).
- **`snippets/`** : 36 snippets (card-product, card-collection, price, buy-buttons, header-mega-menu, cart-drawer, facets, pagination, swatch, social-icons, meta-tags, etc.).
- **`blocks/`** : dossier vide (aucun block custom).
- **`templates/`** : JSON pour chaque page (index, product, collection, cart, blog, article, page, page.contact, search, list-collections, password, 404) plus customers/* (account, login, register, addresses, order, activate, reset).
- **`config/`** : `settings_schema.json` (config par défaut Dawn) et `settings_data.json` (5 color schemes noirs/blancs et bleu, fonts Assistant, page 1200px, boutons carrés sans radius).
- **`assets/`** : CSS découpée par composant (base.css, component-*.css), JS modulaires (cart.js, facets.js, global.js, animations.js), environ 80 SVG d'icônes génériques.
- **`locales/`** : 50 langues, dont `fr.json` et `fr.schema.json` complets.

Homepage actuelle (`templates/index.json`) : image_banner, rich_text, featured_collection, collage, video, multicolumn. Contenu 100% placeholder Dawn.

**Conventions du CLAUDE.md à respecter** :
- Générer snippets, blocks, sections. Laisser le marchand composer les templates dans le theme editor.
- CSS via `{% stylesheet %}`, JS via `{% javascript %}` à l'intérieur du fichier (pas dans `assets/`).
- Variables CSS pour 1 propriété, classes pour plusieurs.
- LiquidDoc obligatoire en tête de snippets et blocks statiques.
- Tout texte user-facing passe par `{{ 'key' | t }}` et ajout dans `locales/en.default.json`.
- Sentence case partout.

---

## 2. Identité Mada Arôme

### Positionnement

Maison française de vanille de Madagascar haut de gamme, dédiée aux professionnels exigeants. Importateur direct, sélection sur critères organoleptiques, traçabilité parcelle. On ne vend pas un ingrédient, on fournit la matière première d'un dessert signature.

### Cible (B2B uniquement)

| Persona | Besoins | Ce qu'ils achètent |
|---|---|---|
| Chef pâtissier / chocolatier (palaces, étoilés, MOF) | Qualité constante, profil aromatique précis, lot reproductible | Gousses Bourbon Premium, extraits purs |
| Restaurateur gastronomique | Différenciation menu, storytelling produit | Gousses caviar, poudres, sucres vanillés |
| Artisan boulanger / glacier | Rapport qualité/prix sur volume, livraison régulière | Gousses standard, poudre, brisures |
| Industrie cosmétique / parfumerie | Origine certifiée, fiches techniques | Extraits, oléorésines |

### Ton de marque

- Sobre, précis, sensoriel : on parle profils aromatiques (boisé, cacao, pruneau, cuir), pas marketing.
- Pédagogue : on explique terroir, fermentation, courbe de séchage. Le client apprend en lisant.
- Discret : pas d'emojis, pas de superlatifs. La preuve passe par les détails (lot, parcelle, taux de vanilline).
- Français soigné : sentence case, vouvoiement, terminologie pro maîtrisée.

---

## 3. Palette couleurs

Inspirée de la gousse de vanille fermentée (brun profond, caviar noir, intérieur ivoire) et du terroir malgache (terre rouge latéritique discrète).

| Rôle | Nom | Hex | Justification |
|---|---|---|---|
| Primaire, fond clair | Ivoire vanille | `#F5EFE6` | Fond principal. Évoque le crémeux, le grain du sucre vanillé. Plus chaud qu'un blanc, moins jaune qu'un crème. Doux pour l'œil sur de longues fiches techniques. |
| Primaire, texte et dark | Brun gousse | `#2B1810` | Texte principal et headings. Brun très foncé, presque noir, qui rappelle la gousse fermentée. Plus chaleureux qu'un noir pur, signe l'univers gourmand sans tomber dans le marron rustique. |
| Accent, luxe | Or affiné | `#B8924A` | Filets, soulignés, séparateurs, prix, badges « lot limité ». Or mat (pas brillant), évoque le laiton de la maison de négoce, le doré du sucre caramélisé. À utiliser avec parcimonie (5 % de la surface max). |
| Accent, terroir | Rouge latérite | `#8B3A2E` | CTA secondaires, états actifs, indicateurs de stock. Référence à la terre rouge de Sambava. Profond, mat, jamais criard. |
| Neutre support | Sable | `#E8DFD0` | Fonds de cartes secondaires, séparation de sections, hover discret. Variation plus saturée de l'ivoire. |

**Mapping aux 5 color schemes Dawn** :

- `scheme-1` (principal clair) : fond `#F5EFE6` / texte `#2B1810` / bouton `#2B1810` / label `#F5EFE6`
- `scheme-2` (secondaire clair) : fond `#E8DFD0` / texte `#2B1810` (cards, sections alternées)
- `scheme-3` (sombre, hero, footer) : fond `#2B1810` / texte `#F5EFE6` / bouton `#B8924A` / label `#2B1810`
- `scheme-4` (accent or) : fond `#B8924A` / texte `#2B1810` (rares CTA d'exception, badges)
- `scheme-5` (accent latérite) : fond `#8B3A2E` / texte `#F5EFE6` (alertes, lot limité, exclusivité)

---

## 4. Typographie

Deux familles disponibles dans la bibliothèque Shopify (font_picker compatible).

### Cormorant Garamond pour les titres

Serif élégant, contemporain, racines garaldes. Très utilisé par les maisons de luxe culinaire (Hédiard, Fauchon, certaines pâtisseries de palace) et par la presse gastronomique haut de gamme. Grasses disponibles : 300, 400, 500, 600, 700. On utilisera 400 italic pour les sous-titres décoratifs et 500 / 600 pour les H1 à H3. Forte personnalité dans les grands corps, lisibilité maintenue jusqu'à 24px.

### Inter pour le body

Sans-serif neutre, optimisé écran, dessinée pour les interfaces. Lisibilité irréprochable sur fiches techniques denses (poids, taux de vanilline, conditionnement). Grasses : 300, 400, 500, 600, 700. Usage : 400 pour body, 500 pour labels et metadata, 600 pour boutons. Contraste fort avec le Cormorant, la hiérarchie est immédiatement lisible.

### Échelle typographique

| Élément | Famille | Poids | Taille desktop | Taille mobile |
|---|---|---|---|---|
| Display (hero) | Cormorant | 500 | 72px | 44px |
| H1 | Cormorant | 500 | 56px | 36px |
| H2 | Cormorant | 500 | 40px | 28px |
| H3 | Cormorant | 500 | 28px | 22px |
| Eyebrow (sur-titre) | Inter | 500 | 12px, tracking 0.15em, upcase | 12px |
| Body | Inter | 400 | 16px | 16px |
| Small / metadata | Inter | 400 | 14px | 14px |
| Bouton | Inter | 600 | 14px, tracking 0.05em | 14px |

Fallback si Cormorant indisponible : Playfair Display (plus contrasté, plus éditorial).

---

## 5. Sections homepage par ordre de priorité

Séquence pensée pour un visiteur chef ou acheteur pro qui découvre la maison en 30 secondes.

1. **Hero immersif** (image-banner ou video). Gousses macro fond sombre, baseline « La vanille de Madagascar, sélectionnée pour votre table ». CTA primaire « Demander un échantillon », secondaire « Découvrir nos lots ».
2. **Bandeau de réassurance** (multicolumn 4 colonnes, fond ivoire). « Importation directe », « Traçabilité parcelle », « Échantillons sous 48h », « Tarification dégressive ». Icônes au trait, filet fin or.
3. **Featured collection : gousses du moment** (featured-collection, 3 ou 4 produits). Sélection des lots disponibles avec eyebrow « Lot 2026-A », nom commercial, taux de vanilline visible.
4. **Storytelling origine** (image-with-text, image plein cadre à gauche). Courte histoire de la sourcing à Sambava, lien vers `/pages/notre-maison`.
5. **Pour qui : 3 univers** (collage ou multicolumn 3 colonnes). Pâtisserie, Restauration, Chocolaterie et glace. Chaque carte mène à une collection filtrée.
6. **Le savoir-faire** (multirow, 3 étapes). Récolte verte, Fermentation, Affinage. Pédagogique, photos ou pictos. Lien vers `/pages/savoir-faire`.
7. **Témoignages chefs** (section custom à créer, type liste statique, pas de carousel autoplay). Citations courtes, nom, maison, ville. Texte plus signature manuscrite scannée si possible.
8. **Ils nous font confiance** (multicolumn logos en niveaux de gris). Palaces, maisons étoilées, écoles (Ferrandi, Lenôtre). Crédibilité immédiate.
9. **CTA contact pro** (rich-text plus bouton, fond sombre `scheme-3`). « Ouvrir un compte professionnel », « Demander un devis volume ».
10. **Journal : derniers articles** (featured-blog, 3 articles). Recettes signature, fiches d'accord vanille/produit, actualités du terroir.

> Notes : on s'appuie au maximum sur les sections Dawn existantes (image-banner, multicolumn, multirow, collage, featured-collection, featured-blog, rich-text). Les témoignages chefs demandent une nouvelle section custom (`testimonials.liquid`). C'est le seul ajout structurel nécessaire à ce stade.

---

## 6. Pages à créer (en plus des templates par défaut)

| Page | Handle | Contenu | Priorité |
|---|---|---|---|
| Notre maison | `/pages/notre-maison` | Histoire de la marque, fondateurs Montpellier, partenariat producteurs Sambava. Storytelling long. | P0 |
| Savoir-faire | `/pages/savoir-faire` | Process détaillé : récolte verte, échaudage, étuvage, séchage, affinage. Pédagogique, schémas. | P0 |
| Échantillons | `/pages/echantillons` | Formulaire dédié « commander un kit d'échantillons » (3 gousses différentes, gratuit pour pro vérifié). | P0 |
| Compte professionnel | `/pages/compte-pro` | Conditions d'ouverture, justificatifs (Kbis, n° TVA), bénéfices (tarifs dégressifs, échantillons, ligne directe). | P0 |
| Lots et traçabilité | `/pages/tracabilite` | Carte des parcelles, fiche par lot (parcelle, date récolte, taux vanilline, certifs). Page vitrine plus lien vers métaobjets « lot ». | P1 |
| Tarifs volume / devis | `/pages/devis` | Grille indicative plus formulaire de devis personnalisé (volume annuel, fréquence). | P1 |
| Recettes (blog) | `/blogs/recettes` | Articles signés par des chefs partenaires : crème pâtissière vanille Sambava, glace pure origine, etc. | P1 |
| Journal (blog) | `/blogs/journal` | Actualités terroir, voyages d'achat, événements salons (Sirha, etc.). | P2 |
| Contact pro | `/pages/contact` (template existant) | À enrichir : formulaire segmenté pro vs particulier (redirection ou refus si non-pro). | P0 |
| CGV B2B | `/pages/cgv-b2b` | Conditions de vente professionnelles spécifiques (paiement 30 jours, minimum commande, etc.). | P0 |
| Mentions légales | `/pages/mentions-legales` | Standard légal France. | P0 |

---

## Statut de validation

| Point | Statut | Date |
|---|---|---|
| Identité et ton (négociant-importateur direct) | Validé | 2026-05-27 |
| Palette (ivoire / brun gousse / or affiné / latérite / sable) | Validé | 2026-05-27 |
| Typo (Cormorant Garamond + Inter) | Validé | 2026-05-27 |
| Sections homepage (ordre 1 à 10) | Validé | 2026-05-27 |
| Pages P0 (Notre maison, Savoir-faire, Échantillons, Compte pro, Contact pro, CGV B2B, Mentions légales) | Validé | 2026-05-27 |
| Charte d'exécution (anti-patterns IA + copywriting) | Validé | 2026-05-27 |

---

## Prochaines étapes (à exécuter une fois ce BRIEF relu)

1. Mettre à jour `config/settings_data.json` avec la palette (5 schemes), les fonts (Cormorant + Inter), `buttons_radius: 2`, `card_corner_radius: 0`, `card_shadow_opacity: 0`.
2. Créer le block `testimonial` (`blocks/testimonial.liquid`) et la section `testimonials.liquid` (liste statique, sans autoplay).
3. Créer un snippet `icon-line.liquid` pour les icônes au trait du bandeau de réassurance (custom SVG, pas Lucide/Heroicons).
4. Recomposer `templates/index.json` avec les 10 sections dans l'ordre validé.
5. Mettre à jour `locales/fr.json` et `locales/en.default.json` avec les clés de copy Mada Arôme.
