
Exempel lösning 

Exercise 1:
```
item = 400

amount_of_discount = item * 0.25

cost_after_discount = item - amount_of_discount

print("Cost of items:" , item)
print("Amount of discount, 25%: " , amount_of_discount)
print("Cost after discount: " , cost_after_discount)

```


Exercise 2:


```
amount = 1000

choice = int(input("Väj ett av följande val:\n1. Sätta in pengar \n2.Ta ut pengar\n3.Få disponibelt belopp"))

if  choice == 1:
    deposit = int(input("Hur mycket pengar vill du sätta in?"))
    amount= amount + deposit
    print("Nytt saldo ", amount)
if choice ==2:
    withdraw = int(input("Hur mycket pengar vill du ta ut?"))
    if amount - withdraw < 0:
        print("Det finns inte tillräckligt med pengar!")
    else:
        amount = amount - withdraw
        print("Nytt saldo ", amount)

if choice ==3:
    print("Disponibelt belopp: ", amount)

    print("Saldo ", amount)
if choice ==3:
    print("Disponibelt belopp: ", amount)

```

### Exercise 3

```
from random import randint

tal = randint(1, 20)

guess = int(input("Gissa på ett tal mellan 1 och 20"))

while True:
    if guess == tal:
       print("Du gissade rätt tal!")
       break
    if guess < tal:
        print("Du gissade för lågt!")
        guess = int(input("Gissa igen "))
    if guess > tal:
       print("Du gissade för högt!")
       guess = int(input("Gissa igen "))
    
```
