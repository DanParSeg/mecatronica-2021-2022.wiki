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
> R0=R1+literal 4 bits
>todo addi deberia ser de r0

3. zero 0000
> R0=0
>todo zero deberia tener como parametro el registro para evitar un copy despues

4. and 0000
> R0=R1&&R2

5. nand 0000
> R0=!(R1&&R2)

6. left 0 n(3 bits)
> R0=R1<<n
> podria usarlo para cargar literales de 8 bits con addi 
> todo deberia ser de r0

>TODO:pasa algo raro con las instrucciones shift, investiga. 

7. right 0 n(3bits)
> R0=n\>\>R1
> todo deberia ser de r0

8. copy Ra Rb
> Rb=Ra copia los datos de Ra a Rb
9. io 000param(1 bit)
> if param==0 copia entradas a resultado
> if param==1 copia resultado a salidas
10. cmp
> actualiza las flags con el resultado de la comparacion
11. jump flag(3 bit)
> salta a la direccion R1 si la flag correspondiente esta a 1.

12. ld 0000
> guarda en R0 el valor de la direccion de memoria R1
13. st 0000
> guarda en la direccion de memoria R1 el valor R2
14. frst
> reset de las flags
15. 

# Primer programa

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

