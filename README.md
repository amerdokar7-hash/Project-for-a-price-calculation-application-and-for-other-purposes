# Project-for-a-price-calculation-application-and-for-other-purposes
Initial draft, subject to modification
.
.
.
.
print("**** Welcome to Ishob calculator ****")
items = []
prices = []
schob = input("Did you by anything? : ").lower()
if schob == "yes":
  print("**** Let's get to counting them .....")
  many = int(input("How many items are there in your backet?: "))
  for i in range(1, many + 1):
    item = input(f"Please Tell me the name of the item number {i}: ")
    items.append(item)
    price = float(input(f"What is the price of {item}:\n$"))
    prices.append(price)
  see = input("Do you want to see your backet? // and your Total price : ").lower()
  if see == "yes":
    print(" //// your backet ////")
    print(f"\n{items}\n")
    print("//// your total price ////")
    print("\n", sum(prices),"\n")
  elif see == "no":
    input("Press 'ENTER' to exit....")
  else:
    print("Invalid input....")
elif schob == "no":
  print("**** Thank you for using Ishob calculator ****")
  print("//// Please come again ////")
  print("//// Press 'ENTER' to exit ////")
  
