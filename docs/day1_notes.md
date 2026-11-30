# Day 1 - SystemVerilog basics & environment check

## 1. Simulateur et Seed
- Simulateur EDA Playground : Siemens QuestaSim (fonctionne parfaitement)
- La couverture dépend de la graine. Sans seed fixe, le simulateur utilise une graine par défaut.

## 2. Tableau de couverture (sans contrainte c_ro)
| N | Couverture | Explication |
|---|---|---|
| 10 | 76.67 % | Il manque des cases (adresses ou croisements non tirés) |
| 20 | 100.00 % | Chance : la case rare a été tirée (probabilité de la rater : ~29%) |
| 50 | 100.00 % | Idem |
| 200 | 100.00 % | Idem |

## 3. Contrainte STATUS (Lecture seule) - Exercice 3
En ajoutant `constraint c_ro { (addr == 8'h08) -> (write == 0); }`, la couverture chute car la combinaison STATUS + Write devient impossible.
Correction avec `ignore_bins` dans le cross : la couverture remonte à **100.00 %**.
C'est normal : STATUS est en R/O (REQ-003), on exclut logiquement ce bin inatteignable.

## 4. Test VHDL/SV mixte (Partie C)
- Résultat : L'option "Mixed Language" n'est pas disponible directement dans le menu d'EDA Playground.
- Décision : Le DUT sera en **SystemVerilog** pour la simulation UVM (le fichier VHDL reste dans rtl/ pour le portfolio).

## 5. Ce que j'ai appris
1. La couverture sert à savoir quand arrêter, pas à prouver que le DUT est correct.
2. Les cas rares dictent le nombre de tests (d'où l'utilité de `dist`).
3. Un bin impossible (ex: écriture sur un registre Read-Only) doit être exclu avec `ignore_bins` en justifiant.
