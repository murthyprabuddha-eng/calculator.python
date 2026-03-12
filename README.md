# calculator.python
#calculator 
print("enter any operation addition,substraction,division , multiplication")

operation=input(" ")
if operation=="addition":
    num1=int(input("enter a number: "))
    num2=int(input("enter another number: "))
    result=num1+num2
    print(result)
elif operation=="substraction":
    num1=int(input("enter a number: "))
    num2=int(input("enter another number: "))
    result=num1-num2
    print(result)
elif operation=="division":
    num1=int(input("enter a number: "))
    num2=int(input("enter another number: "))
    result=num1/num2
    print(result)
elif operation=="multiplication":
    num1=int(input("enter a number: "))
    num2=int(input("enter another number: "))
    result=num1*num2
    print(result)
    
else:
    print("input only addition,substractin, division,multiplication")
    
