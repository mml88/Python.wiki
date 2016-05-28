#-*- coding: utf-8 -*-

altura = input("Qual a sua altura? ")
sexo = raw_input("Qual o seu sexo? (M/F) ")
    
if sexo == "F":
    pesoideal = (altura*62.1) - 44.7

else:
    pesoideal = (altura*72.7) - 58

print "Seu peso ideal é: " +str(pesoideal) + " kg"
