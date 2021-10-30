# Requerimientos

## 8 registros

* R0 guarda resultado de operaciones (add sub && !&&)
* R1
* R2
* R3

* flags 
* PC
* RPin 8 entradas 1 bit
* WPin 8 salidas 1 bit


## flags      
0. menor 
1. menor igual 
2. igual 
3. mayor igual 
4. mayor 
5.
6.
7. overflow




## Instrucciones
4 bits de instruccion 4 bits parametros      
     
0. add 0000
> R0=R1+R2
> actualiza el flag de overflow

1. sub 0000
> R0=R1-R2

2. addi xxxx
> R0=R0+literal 4 bits

3. zero 00Rn
> Rn=0

4. and 0000
> R0=R1&&R2

5. nand 0000
> R0=!(R1&&R2)

6. left 0 n(3 bits)
> R0=R0<<n
> podria usarlo para cargar literales de 8 bits con addi 

7. right 0 n(3bits)
> R0=n\>\>R0

8. copy Ra Rb
> Rb=Ra copia los datos de Ra a Rb
9. io 000param(1 bit)
> if param==0 copia entradas a resultado
> if param==1 copia resultado a salidas
10. cmp
> actualiza las flags con el resultado de la comparacion
11. jump flag(4 bit)
> salta a la direccion R1 si la flag correspondiente esta a 1.
>todo arreglar indeterminacion

12. ld 0000
> guarda en R0 el valor de la direccion de memoria R1
13. st 0000
> guarda en la direccion de memoria R1 el valor R2
14. frst
> reset de las flags
15. 

# Primeros programas

addi 3
copy R0R2
zero
addi 2
copy R0R1
add 0
zero

R0 ahora vale 5!!!
3+2=5

23 82 30 22 81 00 30

programa para probar addi y zero
hace addi y zero de los numeros del 0 al F
20 30 21 30 22 30 23 30 24 30 25 30
26 30 27 30 28 30 29 30 2a 30 2b 30
2c 30 2d 30 2e 30 2f 30

programa para probar copy
addi 9
copy R0R0
copy R0R1
copy R0R2
copy R0R3
zero 0

copy R1R0
zero
copy R2R0
zero
copy R3R0
zero
29 80 81 82 83 30     84 30 88 30 8c 30

prueba los shift
21 2f 60 60 60 70 70 70 70 70 70 70 70

prueba la resta
30 25 81 30 23 82 10 30 31 32 

prueba and / nand
30 25 81 30 23 82 40 30 31 32
30 25 81 30 23 82 50 30 31 32

prueba jump

zero R0 30
addi F 2F #muestro el valor F en los led
zero R0 30
addi 0 20 #direccion 0
copy 01 81 #ahora en R1 esta la direccion
jump 8 b8 #salta a la direccion R1 independientemente de las flags
30 2F 30 20 81 b8

fibonacci

la instruccion jump es indeterminada, a veces salta sin sumar, otras sumando, otras se queda atascada.

zero R0 30
zero R1 31
zero R2 32
zero R3 33
addi 1 21
copy R0 R3 83

loop:(6)
copy R3 R0 8c
copy R0 R1 81
add 00
copy R1 R2 86
copy R0 R3 83

zero R0 30
addi loop(6) 26
copy R0 R1 81
jump 8 b8

30 31 32 33 21 83 
8c 81 00 86 83
30 26 81 b8



