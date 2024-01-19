## Sveikieji skaičiai – Integer (int):
    
```css
a = 5
print(a)

# 5


a = int(5)
print(a)

# 5


a = 7
print(a)

# 7


a = 10
print(a)

# 10


a = a - 4
print(a)

# 6
```
## Skaičiai su kableliu – float:
```css
a = 8.56
b = 5
c = a + b
print(c)

# 13.56
```
```css
a = float(5)
print(a)

# 5.00
```
## Veiksmai su kintamaisiais:
```css
a = 5 + 2
print(a)
 
# 7

b = 5 - 2
print(b)
 
# 3

c = 5 * 2
print(c)
 
# 10

b = 5 / 2
print(b)
 
# 2.5
```
## Kintamųjų pavadinimų sudarymo taisyklės
Kintamųjų pavadinimai turi prasidėti raide arba pabraukimu, pvz:

* _vardas
* vardas

Likusioji kintamojo dalis gali būti sudaryta iš raidžių, skaičių ir pabraukimų:

* pirmas1
* antras_skaicius
* _e5786

Pavadinimuose svarbios didžiosios ir mažosios raidės:

* Vardas ir vardas būtų skirtingi kintamieji.

Kintamaisiais negali būti python raktiniai žodžiai:

'False', 'None', 'True', 'and', 'as', 'assert', 'async', 'await', 'break', 'class', 'continue', 'def', 'del', 'elif', 'else', 'except', 'finally', 'for', 'from', 'global', 'if', 'import', 'in', 'is', 'lambda', 'nonlocal', 'not', 'or', 'pass', 'raise', 'return', 'try', 'while', 'with', 'yield'

Python kalboje sudurtinius kintamųjų pavadinimus priimta sudarinėti taip:

* first_block, vandens_temperatura
## Paprastesnis veiksmų atlikimas:
```css
a = 5
a += 2
print(a)

# 7

b = 12
b /= 3
print(b)

# 4.0
```
## Kėlimas laipsniu:
```css
a = 2**2
print(a)

# 4

b = 5**3
print(b)

# 125
```
## Sveikojo skaičiaus ir liekanos paieška (div/mod):
```css
a = 32 / 6
print(a)

# 5.333333333333333

b = 32 // 6
print(b)

# 5

c = 32 % 6
print(c)

# 2
```
## Simbolių eilutės (String) tipas:
```css
zodis1 = "Labas "
print(zodis1)

# Labas

zodis2 = str("vakaras")
print(zodis2)

# vakaras

print(zodis1 + zodis2)

# Labas vakaras
```
## Nauja eilutė:
```css
print("Labas \nvakaras")

# Labas
# vakaras
```
## Veiksmai su simbolių eilėmis (String):
NUOTRAUKA ---------------------------------------------------------------------------------------------
```css
zodis = "Code Academy"

print(zodis[5])

# A

print(zodis[-2])

# m

print(zodis[5:12])

# Academy

print(zodis[5:])

# Academy

print(zodis[:4])

# Code

print(zodis[5:12:1])

# Academy

print(zodis[5::2])

# Aaey

print(zodis[::-1])

# ymedacA edoC

print(zodis.split())

# ['Code', 'Academy']

print(zodis.upper())

# CODE ACADEMY

print(zodis.replace('c', 'k'))

# Code Akademy

print(zodis.replace('Code', 'Music'))

# Music Academy
```
