#Define a class Calculator.
class calculator:
def add(self a, b, c=0):
 return a + b + c

 #create an instance of class calculator.
 calc = calculator()

 #Call add() method using reference variable calc by passing differnt number of
 #Store the result into variable result1 and result2.
 result1 = calc.add(1, 2)    
 result2 = calc.add(1, 2, 3)


 print(result1)
 print(result2)
