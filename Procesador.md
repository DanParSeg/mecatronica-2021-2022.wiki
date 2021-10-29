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

3. zero 0000
> R0=0

4. and 0000
> R0=R1&&R2

5. nand 0000
> R0=!(R1&&R2)

6. left 0 n(3 bits)
> R0=R1<<n
> podria usarlo para cargar literales de 8 bits con addi 

>TODO:pasa algo raro con las instrucciones shift, investiga. 

7. right 0 n(3bits)
> R0=n\>\>R1

8. copy R1 R2
> R2=R1 copia los datos de R1 en R2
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
addi 2
copy R0R1
add 0

R0 ahora vale 5!!!
3+2=5

23 88 22 84 00
