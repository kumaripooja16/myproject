# myproject
as I'm a beginner so i'm making an  code based number guessing game.


import random as r
def welcome():
    print('='*73)
    print('='*28,'welcome to my game','='*28)
    print('*'*35,'   NUMBER GUESSING GAME!   ', '*'*35)

def main():
    welcome()
    c=0
    num=r.randrange(1,100)
    while (True):
        n=int(input('enter any number from 1-100:'))
        if n<num:
            print('opps! too low')
            c=c+1
        elif n>num:
             print('opps! too high')
             c+=1
        elif n==num :
             print('congrats! you won')
             c+=1
             
             print('you guess the right number in ', c, 'tries')
             break
             

main()
