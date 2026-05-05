# Exercice — Calcul des variables A à G

##  Objectif
Calculer les valeurs des variables A, B, C, D, E, F et G à partir d'expressions mathématiques, puis vérifier les résultats avec Python.

---

##  Calculs à la main

- A = 12  
- B = 3 * A + 8 = 44  
- C = B - 2 * A = 20  
- D = (C + 25) * B = 1980  
- E = (A + B) % 10 = 6  
- F = (C * D) // (B + 6) = 792  
- G = (D + E) // (F - 9) = 2  

---

## Code Python utilisé

```python
A = 12
B = 3 * A + 8
C = B - 2 * A
D = (C + 25) * B
E = (A + B) % 10
F = (C * D) // (B + 6)
G = (D + E) // (F - 9)

print("A =", A)
print("B =", B)
print("C =", C)
print("D =", D)
print("E =", E)
print("F =", F)
print("G =", G)
