# PedaFlotta — Niveau 0 : hypothèses du modèle

Ce simulateur pédagogique représente les contributions à la flottabilité sur une balance de Roberval. Il ne constitue pas un calcul de lestage à utiliser en plongée réelle.

## Conventions

- Les contributions sont exprimées en kg équivalents : positive vers la surface, négative vers le fond. Le bilan B est la somme algébrique des contributions.
- Le corps sans poumons est supposé avoir un volume de 72 L et un poids apparent de 2 kg en eau douce. Le corps et les poumons sont présents dès le départ.
- Les poumons sont initialement bloqués à 3 L ; leur contribution en eau douce vaut donc +3 kg. Le bilan initial vaut +1 kg.
- Masse volumique de l'eau ρ : 1,000 kg/L en eau douce, 1,025 kg/L en eau de mer et 1,040 kg/L pour la mer Rouge (valeur pédagogique).

## Contributions

| Élément | Hypothèse |
| --- | --- |
| Corps | −2 + (ρ − 1) × 72 kg équivalents |
| Poumons | ρ × volume pulmonaire ; cycle de 6 s, ±0,5 L autour de 1,5, 3 ou 4,5 L |
| Combinaison | ρ × volume de flottabilité nette équivalent à la profondeur considérée |
| Bloc vide | Poids apparent réglable de −1 à +4 kg (valeur initiale +3 kg), corrigé de la poussée en eau salée sur un volume extérieur estimé à 17 L |
| Air du bloc | −15 × pression de gonflage × 0,0012 kg, avec un bloc de 15 L et de l'air à 1,2 g/L au bar de référence |
| Accessoires | −1 à −2 kg équivalents apparents |
| Lest | 0 à −15 kg équivalents apparents |
| Gilet | ρ × volume d'air à la profondeur considérée, capacité géométrique de 20 L |
| Sustentation | +3 kg équivalents de poussée de palmage, et non de flottabilité hydrostatique |

## Pression et volumes

La profondeur d'essai D est comprise entre 0 et 30 m. Le modèle utilise P = 1 + D/10, en bar absolus.

### Combinaison

Les quatre volumes de flottabilité nette à la surface V₀ sont :

| Épaisseur | V₀ |
| --- | ---: |
| Shorty | 1 L |
| 3 mm | 3 L |
| 5 mm | 6 L |
| 7 mm | 9 L |

À la profondeur D, V = V₀ × (1/3 + 2/(3P)). Le volume est ainsi réduit de moitié à 30 m. La case de la balance affiche V/V₀ en litres.

### Gilet

À quantité d'air constante, P × V = constante. Le volume à la profondeur considérée est limité à 20 L. Au-delà, l'excès d'air est considéré comme purgé à la remontée. La case affiche le volume courant / le volume équivalent en surface (P × V).

### Bloc de 15 L

Le volume intérieur est constant. La pression de gonflage p varie entre 50 et 200 bar. La masse d'air vaut 0,9 à 3,6 kg dans le modèle de gaz parfait simplifié. Le volume d'air équivalent au bar de référence (1 bar) vaut 15 × p litres ; la capacité maximale nominale à ce même bar de référence vaut 15 × 200 = 3 000 L. La case « Air bloc » affiche ces deux valeurs, séparées par un slash. Le bloc étant rigide et fermé, ni sa quantité de gaz, ni sa masse d'air, ni son volume équivalent à 1 bar ne dépendent de la pression absolue du milieu. À 150 bar, la case affiche donc 2 250/3 000 L et la masse vaut 2,7 kg, quelle que soit la profondeur. Le bloc vide est une contribution distincte.

## Immersion et déplacement

Quand B est positif, le volume émergé à l'équilibre vaut B/ρ. La silhouette est découpée en zones de volume conventionnel ; la tête a un volume de 3 L réparti uniformément sur sa hauteur. Avec +1 kg en eau douce, un tiers de la tête émerge.

Le modèle dynamique utilise une position verticale orientée vers le bas et une masse inertielle constante de 75 kg. En notant v la vitesse et Vₑ le volume émergé :

    a = −g (B − ρ Vₑ) / 75 − γ v

avec g = 9,81 m/s² et un amortissement simplifié γ = 0,75 s⁻¹ en immersion, ou 2,8 s⁻¹ quand le corps émerge. Le mouvement est intégré par Euler semi-implicite, en sous-pas d'au plus 12 ms. Le fond et la limite supérieure de dessin contraignent la position. La profondeur d'essai demeure indépendante de la position de la silhouette : ce n'est pas une simulation de trajectoire réelle en profondeur.

## Références pédagogiques

- « L’art du lestage », Jacques Honvault (03/12/2026), plages pédagogiques.
- [FFESSM — lois physiques](https://peche.ffessm.fr/uploads/media/default/0001/10/583fedf314cf1dedc741b898fa0e807459cba979.pdf#page=9)
- [FFESSM — bilan de forces](https://codep01.ffessm.fr/IMG/pdf/flottabilite_pgp_2017.pdf#page=13)
