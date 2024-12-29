# tp7-9

## Test coverage

J'ai utilisé le test coverage de pycharm pro et passe avec 100%

https://github.com/user-attachments/assets/8cd66b74-2f32-437c-ad58-3411a04b2df4

Analyse de la couverture
Instructions :

Chaque méthode de la classe Fraction est appelée au moins une fois.
La couverture des instructions devrait être très élevée (proche de 100 %).
Branches :

Les tests incluent à la fois des cas positifs (résultat attendu correct) et des cas négatifs (exceptions levées).
Par exemple :
test_addition vérifie un cas réussi d'addition.
test_addition_error vérifie le cas où une exception doit être levée.
La couverture des branches est aussi élevée, car des tests couvrent des blocs conditionnels tels que if et else.
Fonctions/méthodes :

Toutes les méthodes publiques de la classe Fraction sont couvertes par les tests.
Chemins :

Bien que la plupart des chemins soient couverts (grâce aux cas de test normaux et d'erreur), des chemins plus complexes peuvent exister si les blocs conditionnels ont des interactions.

## Tableau récapitulatif des tests


| **Description**                              | **Initial Situation**                   | **Expected Result**                                                  |
|---------------------------------------------|-----------------------------------------|----------------------------------------------------------------------|
| Test initialization of a fraction           | `Fraction(3, 4)`                        | Numerator = 3, Denominator = 4                                       |
| Test initialization error                   | `Fraction(3, 0)`                        | Exception raised: Denominator cannot be zero                         |
| Test setter for numerator and denominator   | `f.numerator = 5`, `f.denominator = 6`  | Numerator = 5, Denominator = 6                                       |
| Test string representation                  | `str(Fraction(2, 4))`                   | `"1/2"`                                                              |
| Test conversion to mixed number             | `Fraction(5, 2).as_mixed_number()`      | `"2 + 1/2"`                                                          |
| Test addition of fractions                  | `Fraction(1, 2) + Fraction(1, 3)`       | Numerator = 5, Denominator = 6                                       |
| Test addition with integer                  | `Fraction(1, 2) + 2`                    | Numerator = 5, Denominator = 2                                       |
| Test addition error                         | `Fraction(1, 2) + "1"`                  | Exception raised: TypeError                                          |
| Test subtraction of fractions               | `Fraction(2, 3) - Fraction(1, 3)`       | Numerator = 1, Denominator = 3                                       |
| Test subtraction with integer               | `Fraction(2, 3) - 2`                    | Numerator = -4, Denominator = 3                                      |
| Test subtraction error                      | `Fraction(2, 3) - "2"`                  | Exception raised: TypeError                                          |
| Test multiplication of fractions            | `Fraction(3, 4) * Fraction(2, 5)`       | Numerator = 6, Denominator = 20                                      |
| Test multiplication with integer            | `Fraction(3, 4) * 2`                    | Numerator = 3, Denominator = 2                                       |
| Test multiplication error                   | `Fraction(3, 4) * "2"`                  | Exception raised: TypeError                                          |
| Test division of fractions                  | `Fraction(3, 4) / Fraction(2, 5)`       | Numerator = 15, Denominator = 8                                      |
| Test division error                         | `Fraction(3, 4) / Fraction(0, 1)`       | Exception raised: ZeroDivisionError                                  |
| Test exponentiation of fractions            | `Fraction(2, 3) ** 2`                   | Numerator = 4, Denominator = 9                                       |
| Test exponentiation error                   | `Fraction(2, 3) ** Fraction(1, 2)`      | Exception raised: TypeError                                          |
| Test equality of fractions                  | `Fraction(2, 3) == Fraction(4, 6)`      | True                                                                 |
| Test equality error                         | `Fraction(2, 3) == 1`                   | Exception raised: AttributeError                                     |
| Test inequality of fractions                | `Fraction(2, 3) != Fraction(3, 4)`      | True                                                                 |
| Test less-than comparison                   | `Fraction(1, 3) < Fraction(1, 2)`       | True                                                                 |
| Test less-than-or-equal comparison          | `Fraction(1, 2) <= Fraction(2, 4)`      | True                                                                 |
| Test greater-than comparison                | `Fraction(2, 3) > Fraction(1, 3)`       | True                                                                 |
| Test greater-than-or-equal comparison       | `Fraction(3, 4) >= Fraction(6, 8)`      | True                                                                 |
| Test float conversion                       | `float(Fraction(3, 4))`                 | 0.75                                                                |
| Test int conversion                         | `int(Fraction(9, 4))`                   | 2                                                                   |
| Test rounding                               | `round(Fraction(3, 7), 2)`              | 0.43                                                                |
| Test zero-check                             | `Fraction(0, 5).is_zero()`              | True                                                                |
| Test integer-check                          | `Fraction(4, 2).is_integer()`           | True                                                                |
| Test proper fraction check                  | `Fraction(1, 2).is_proper()`            | True                                                                |
| Test unit fraction check                    | `Fraction(1, 3).is_unit()`              | True                                                                |
| Test adjacent fractions                     | `Fraction(1, 3).is_adjacent_to(Fraction(1, 4))` | True                                                     |
| Test non-adjacent fractions                 | `Fraction(2, 3).is_adjacent_to(Fraction(1, 4))` | False                                                    |
| Test simplification of fractions            | `Fraction(4, 8).simplify()`             | Numerator = 1, Denominator = 2                                       |
| Test simplification error                   | `Fraction(0, 0).simplify()`             | Exception raised: ValueError                                         |
| Test simplification with negatives          | `Fraction(3, -5).simplify()`            | Numerator = -3, Denominator = 5                                      |
