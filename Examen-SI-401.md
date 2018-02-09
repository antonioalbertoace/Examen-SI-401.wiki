Examen-SI-401

Tema 1. Recursividad Fibonacci

La recursividad, es un concepto bastante importante y bien básico de la programación. Sin embargo es bastante difícil de asimilar al principio. Se supone que es algo que se va entendiendo con práctica y tiempo.

Ejemplo en java:

package calculofactorial;
public class CalculoFactorial{
public long factorial( long numero ){
if ( numero <= 1 )
return 1;
else
 return numero * factorial( numero - 1 );
  } 
  public void mostrarFactoriales(){
   for ( int contador = 0; contador <= 16; contador++ )
 System.out.printf( "%d! = %d\n", contador, factorial( contador ) );
 }
}
 
//Estecodigo es para correr el programa
 package calculofactorial;
public class PruebaFactorial{
public static void main( String args[] ){
 CalculoFactorial calculoFactorial = new CalculoFactorial();
  calculoFactorial.mostrarFactoriales();
 }
 } 


Tema 2. Fibonacci-Python
La función factorial es una fórmula matemática representada por el signo de exclamación “!”. En la fórmula Factorial se deben multiplicar todos los números enteros y positivos que hay entre el número que aparece en la fórmula y el número 1.


   Recursividad-Factorial
def factorial(x,n):
	"""
	Función recursiva que calcula el factorial
	Tiene que recibir:
		x=>El ultimo valor calculado
		n=>El numero a multiplicar
	"""
	if(n>0):
		# Se va llamando a ella misma mientras el valor sea superior a 0
		x=factorial(x,n-1)
		x=x*n
	else:
		x=1
	return x
 
try:
	numero = int(raw_input("inserta un numero "))
 
	# Ejecutamos la función recusiva para el calculo
	calculo=factorial(1,numero)
	print "El factorial de %s es %s" % (numero,calculo)
except:
	print "\nTiene que ser un valor numerico"