# Dataset PHP - Nutrition & Energie (rolling 5 jours)

Ce depot contient un fichier CSV d'exemple pour des exercices PHP (lecture CSV, filtrage, aggregation simple, calculs).

- Fichier: nutrition_energy_rolling_5days.csv
- Periode: 2026-01-08 -> 2026-02-06 (fenetres glissantes de 5 jours)
- Lignes: 27 lignes de donnees + 1 en-tete
- Granularite: chaque ligne est une moyenne/total cumule sur 5 jours consecutifs

## Description rapide

Le dataset rassemble des apports nutritionnels (macros et micronutriments) et des indicateurs d'activite physique. Les valeurs sont calculees sur des fenetres glissantes de 5 jours (rolling 5 days), ce qui rend les series plus stables.

## Colonnes et unites

- date: plage de dates (ex: 2026-01-08 -> 2026-01-12)
- calories_consommees (kcal)
- proteines (g)
- glucides (g)
- lipides (g)
- sucres (g)
- fibres (g)
- sodium (mg)
- calcium (mg)
- fer (mg)
- magnesium (mg)
- potassium (mg)
- vitamine_c (mg)
- vitamine_d: unite internationale (UI) ou 0 si non mesure
- cholesterol (mg)
- lipides_satures (g)
- eau: litres ou 0 si non mesure
- cafeine: mg ou 0 si non mesure
- calories_actives (kcal)
- calories_repos (kcal)
- pas (count)
- distance_km (km)
- temps_exercice_min (min)
- etages_montes (count)
- calories_totales_brulees (kcal)
- balance_calorique (kcal) = calories_consommees - calories_totales_brulees
- poids_kg (kg)
- variation_poids (kg)

## Exemples d'usage (PHP)

1) Lecture et affichage des 5 premieres lignes

```php
<?php
$path = __DIR__ . '/nutrition_energy_rolling_5days.csv';
$handle = fopen($path, 'r');

$header = fgetcsv($handle);
$rows = 0;
while (($row = fgetcsv($handle)) !== false && $rows < 5) {
	$data = array_combine($header, $row);
	echo $data['date'] . ' | ' . $data['calories_consommees (kcal)'] . PHP_EOL;
	$rows++;
}
fclose($handle);
```

2) Calcul de la moyenne des calories consommees

```php
<?php
$path = __DIR__ . '/nutrition_energy_rolling_5days.csv';
$handle = fopen($path, 'r');

$header = fgetcsv($handle);
$sum = 0.0;
$count = 0;
while (($row = fgetcsv($handle)) !== false) {
	$data = array_combine($header, $row);
	$sum += (float) $data['calories_consommees (kcal)'];
	$count++;
}
fclose($handle);

$avg = $count > 0 ? $sum / $count : 0.0;
echo 'Moyenne calories consommees: ' . round($avg, 2) . ' kcal' . PHP_EOL;
```