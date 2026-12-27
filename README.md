# biometric-auth-lab2face-2421304
```
# Lab 2 - Face System
Name: Aumamh alisary
Student ID: 2421304

## Quiz answers
Q1: B  Q2: C  Q3: D  Q4: B
Q5: A  Q6: D  Q7: B  Q8: C
Q9: D  Q10: C  Q11: B  Q12: D
Q13: C  Q14: C  Q15: B  Q16: D

## My results
Genuine average score: 0.77
Impostor average score: -0.03
EER: 4.7% at threshold 0.48
Rank-1 accuracy: 90.0%
My threshold for a phone: 0.40 (FMR 8.41% FNMR 2.0%)
My threshold for a bank vault: 0.70 (FMR 0.28% FNMR 24.0%)

## Reflection 
1. What was the most difficult step and how did you solve it? Setting up OpenCV and scikit-learn without package errors was the hardest part. I fixed it by installing the exact versions in the biometrics environment and running all cells from the top. 
2. Why is identification (1:N) harder than verification (1:1)? Verification compares a face against only one template, while identification checks all 30 templates in the database. This gives strangers many chances to get a lucky high score and be wrongly accepted. 
3.Where could a face system like this be used, and what could go wrong (privacy, bias, wrong matches)? It can be used for unlocking phones or controlling building entry. However, it can suffer from wrong matches under different lighting, demographic bias, and privacy risks if face data is misused.
