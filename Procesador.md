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
4 bits de instrucción 4 bits parámetros      
     
* 0 add 0000
> R0=R1+R2
* 1 sub 0000
> R0=R1-R2
* 2 addi xxxx
> R0=R0+literal 4 bits
* 3 zero 00Rn
> Rn=0
* 4 and 0000
> R0=R1&&R2
* 5 nand 0000
> R0=!(R1&&R2)
* 6 left 0000
> R0=R0<<
* 7 right 0000
> R0=n\>\>R0
* 8 copy Ra Rb
> Rb=Ra copia los datos de Ra a Rb
* 9 io 000a(1 bit)
> if a==0 copia RPin a R0
> if a==1 copia R0 a WPin 
* a cmp
> actualiza las flags con el resultado de la comparacion
* b jump flag(4 bit)
> salta a la direccion R1 si la flag correspondiente esta a 1.
* c ld 0000
> guarda en R0 el valor de la direccion de memoria R1
* d st 0000
> guarda en la direccion de memoria R1 el valor R2
* e frst
> reset de las flags
* f (vacío)

## Señal de control
* tiene 8 bits, controla la escritura de los registros y la memoria de datos
* sale de la ALU, junto con el resultado de la operación
* está diseñada para escribir en un registro direccionable y un registro especial
> pero todas las instrucciones actuales solo escriben en un registro o memoria a la vez, nunca en varios

### flags
* 01 dirección del registro direccionable (R0R1R2R3)
* 23 dirección del registro especial (Flags,PC,RPin,WPin)
* 4 enable de los registros direccionables
* 5 enable de los registros especiales
* 6 cs (chip select) de la memoria de datos. 1 para activarla, 0 para desactivarla
* 7 wr (write read) de la memoria de datos. 1 para escritura, 0 para lectura


## Ensamblador
traduce de ensamblador a código máquina para que programar sea más cómodo.
Por ejemplo:
```
#7+2
zero r0
addi 7
copy r0r1 
zero r0
addi 2
copy r0r2
add
```
da como salida:  
text: 30 27 81 30 22 82 00 


### Sintaxis especial
* "\#" al principio de una línea es un comentario
* "define :nombre valor" para definir una constante
> los nombres de constantes deben empezar por ":"
* "data arg0 arg1 arg2..." para escribir en la memoria de datos
* ":tag" para definir una etiqueta
> el postprocesador sustituirá todas las etiquetas por el numero de instrucción siguiente (en hexadecimal)
* ignora líneas vacías, espacios y tabuladores al principio y final de cada linea
