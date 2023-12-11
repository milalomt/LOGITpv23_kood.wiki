#print("Tere maaailm!" .center(75,"-"))
#nimi=input("Mis on sinu nimi?").capitalize() #milana->Milana
#print("Tere "+nimi+"!")
#print("Tere",nimi,"!")
#print("Tere {0}!".format(nimi))
#vanus=int(input("Kui vana sa oled?"))  #"21!=21
#print("Tere {0}! Sa oled {1} aastat vana ".format(nimi,vanus))
#print("Muutuja nimi= ",nimi,type(nimi))
#print("Muutuja vanus= ",vanus,type(vanus))



#arv1=float(input("Arv1: "))
#t=input("Tehe: ")
#arv2=float(input("Arv2: "))
#vastus=eval(str(arv1)+t+str(arv2))
#print(str(arv1)+t+str(arv2)+"="+str(vastus))
#print(arv1,t,arv2, "=",vastus,sep="")
#print("{0}{1}{2}={3}".format(arv1,t,arv2,vastus))



#vanus=18
#eesnimi="Jaak"
#pikkus=16.5
#kas_kaib_koolis=True 
#print("Muutuja vanus=",vanus,"on", type(vanus))
#print("Muutuja eesnimi=",eesnimi,"on,", type(eesnimi))
#print("Muutuja pikkus=",pikkus,"on", type(pikkus))
#print("Muutuja kas_kaib_koolis=",kas_kaib_koolis,"on", type(kas_kaib_koolis))



#from random import*
#kokku=randint(1,100)
#print("Laual peal on",kokku,"kommid. Mitu tahad süüa?")
#kommid=int(input())
#kokku-=kommid
#print("Nüüd kokku on",kokku,)




#from math import *
#from random import *
#from xml.etree.ElementTree import PI
#u=float(input("Ümbermõõt:  ")) #L=pi*d
#d=round(u/pi,2)
#print("Läbimõõt =",d)



from math import sqrt
a=float(input("pikkus:  "))
b=float(input("laius:  "))
d=sqrt(a**2+b**2)
print("Diagonaal=" ,d,"m")