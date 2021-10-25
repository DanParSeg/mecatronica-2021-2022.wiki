# Requerimientos

## 16 registros: 4 bits por cada uno
0. resultado (add sub && !&&)
1.
2.
3.
4.
5.
6.
7.
8.
9.
10. 8 entradas 1 bit
11. 8 salidas 1 bit
12. instruccion actual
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
4 bits de instruccion 12 bits parametros      
     
0. add R1 R2 xx
> R1+R2
> actualiza el flag de overflow


1. sub R1 R2 xx
> R1-R2

2. addi R1 xxxx xxxx
> R1=literal

3. 

4. and R1 R2 xx
> R1&&R2

5. nand R1 R2 xx
> !(R1&&R2)
6. << R1 00
> R1<<
7. \>\> R1 00
>\>\>R1

8. copy R1 R2 xx
> copia los datos de un registro a otro
9. 
10. cmp R1 R2 xx
> actualiza las flags con el resultado de la comparacion
11. jump R1 R2 flag
> salta a la direccion R1R2 si la flag esta a 1.

12. ld R1 R2 xx
13. st R1 R2 R3
14. 
15. 

