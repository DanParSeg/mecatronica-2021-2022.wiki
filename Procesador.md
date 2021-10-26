# Requerimientos

## 16 registros: 4 bits por cada uno
0. resultado (add sub && !&&)
1. parametro1
2. parametro2
3. parametro3
4.
5.
6.
7.
8.
9.
10. 8 entradas 1 bit
11. 8 salidas 1 bit
12. 
13. instruccion actual
14. PC
15. flags

##flags
0. menor que
1. mayor que
2. igual que
3. overflow
4.
5.
6.
7.




## Instrucciones
4 bits de instruccion 4 bits parametros      
     
0. add 0000
> R0=R1+R2
> actualiza el flag de overflow

1. sub 0000
> R0=R1-R2

2. addi xxxx
> R0=literal 4 bits

3. zero 0000
R0=0

4. and 0000
> R0=R1&&R2

5. nand 0000
> R0=!(R1&&R2)

6. left 0 n(3 bits)
> R0=R1<<n
> podria usarlo para cargar literales de 8 bits con addi 

7. right 0 n(3bits)
> R0=n\>\>R1

8. copy R1 R2
> copia los datos de un registro a otro
9. 
10. cmp
> actualiza las flags con el resultado de la comparacion
11. jump flag
> salta a la direccion R1 si la flag correspondiente esta a 1.

12. ld R1 R2 xx
13. st R1 R2 R3
14. 
15. 

