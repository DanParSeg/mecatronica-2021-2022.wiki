# Requerimientos

## 8 registros

* R0 00
* R1 01
* R2 10
* R3 11
* flags
> guarda resultado de cmp, frst lo pone a 0 y jump lo lee para hacer saltos condicionales
* PC
> contador de programa
* RPin
> 8 entradas 1 bit
* WPin
> 8 salidas 1 bit

### flags      
* 000 menor 
* 001 menor igual 
* 010 igual 
* 011 mayor igual 
* 100 mayor 
* 101 
* 110 
* 111 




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
> todo: bug? la instruccion de salto escribe cosas en R0
12. ld 0000
> guarda en R0 el valor de la direccion de memoria R1
13. st 0000
> guarda en la direccion de memoria R1 el valor R2
14. frst
> reset de las flags
15. 