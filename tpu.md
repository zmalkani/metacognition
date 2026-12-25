dec 3 11:36am -- -- -- -- -- -- -- -- -- -- -- -- -- --
Learning about perceptrons. Binary perceptron classifies data into two types based on known learnings. e.g.
--------------------|-------------------
----------------*---|----------x-----x--
------------------*-|---------------x---
--------------------*---------------x---
--------------------|-*-----------------
----------------z---|---*---------------
__________________________*_____________
--------------------|-------*-----------
--------------yy-y--|---------*---------
--------------y--y--|-----------*-------
--------------------|-------------*-----
--------------------|-------------------
--------------------|-------------------
--------------------|-------------------
therefore when inputting point z, the perceptron returns a y as that is what it is known to be.

- Advanced perceptrons like XOR, classify datasets that are harder to decipher, and are more randomly mixed.

Polar coordinates:
- Radial cartesian is used
- instead of y=mx+b its y=mr+b
- radial cartesian allows to create elliptical classification rather than just linear
- Not needed for fulxor's build

Basic model: Add binary inputs, subtract by bias
-> this model tells us if 3 or more inputs are on at a given time as deter
   mined by formula: 
	y = x1 + x2 + x3 + x4  - 3 
	
	3 = bias constant
	 
	therefore equation returns true if 3 inputs are 1, never else

-------------------------------------------------------
New problem: 3 input perceptron theoretical situation
-------------------------------------------------------
3 inputs: x1 x2 x3
3 coresponding weights: w1 w2 w3
bias = b
output, activation: a

w1 = 4
w2 = 2
w3 = 2

a is high only if x1 is "good" and if one factor is in favor b= -5 

following this perceptron model:
-------------------------------------------------------
x1 [] ->*w1
x2 [] ->*w2        -> [b condition = -5] - > a
x3 [] ->*w3
-------------------------------------------------------
example:
x1 [1] ->*w1->4
x2 [1] ->*w2->2        -> 6 + [b condition = -5] - > a=1
x3 [0] ->*w3->0
-------------------------------------------------------
Following single *NAND* perceptron model:
-------------------------------------------------------
x1 -> w1 = -2

	       	->	b=3	-> a =  -2x1 -2x2 + 3 

x2 -> w2 = -2
--------------------------------------------------------
this model visualized via graph:
			    x2
                            |
                 *          |
                    *       |
                       *    |
                          * |
                            |1*                     z<0      
                            |    *		    a = 0
                            |       *
          z>0               |          *
          a = 1             |             *
____________________________|________________*__________x1
					1       *
						   *

Given this NAND is universal logic gate, XOR could be built with JUST 
NAND gates?

How is this different from regular NAND gate? -> This can be adjusted thru w values and number of layers?


\
 -> Circling back to tinyTPU 2-2-1 MLP, it holds values:
wA = 11
wA = 12

				wB = 11
				wB = 12

wA = 21
wA = 22

first look at a matrix:

[0 0]	[0]
|0 1| ->|1|
|1 0| 	|1|
[1 1]	[0]


end @ 1:39pm


dec 3 2:40pm -- -- -- -- -- -- -- -- -- -- -- -- -- --
- a single linear line = 1 neuron needed to solve
- XOR requires an elliptical shape, so a MLP (multi layer perceptron) is required
- XOR problem attributes:
	- 4 possible combination inputs of 0 or 1 on each bit
	- 8 total inputs 
	- that gives us a [4x2] matrix
	- 4 = number of rows, or batch size
	- 2 = number of columns or feature size
so: matrix notation is (rows x columns), (x * y), (batch * feature)

      (matrix)       (vector)
	[0 0]         	[0]
x = |0 1| eR(4x2),y=|1| eR(4x1)
	|1 0| 	 		|1|
	[1 1]   		[0]

next: systolic arrays, allow multiplication in these matrices


dec 4 12:26am -- -- -- -- -- -- -- -- -- -- -- -- -- --
Making the connection between the perceptron concept and how it would actually 
implemented.

During supervised learning (training by giving inputs and correct outputs) the model adjusts its weights and biases to match the inputs:

1. supervisor gives model parameters and expected outputs

2. model runs those parameters, and checks difference between expected and actual output

3. Buzzword: *Backpropagation* 
	I'm not gonna focus on this until i understand inference better, as did tinyTPU

-- -- -- -- -- -- -- -- -- -- -- -- -- --
I am feeling quite stumped right now, and like theres a large gap in tinytpu.com between where im at right now and where the next step is. Going to 
try reading some of Understanding Deep Learning rn

chat reccomends chapters 3.1, 3.3 and 3.4

*dec 6 7:34 PM* -- -- -- -- -- -- -- -- -- -- -- -- -- --
Making some good progress the last few days.

I think a good logical step would be to make a binary multiplication circuit on FPGA, or on breadboard, although I am unsure how the scale of that 
would be.

*Current recent discoveries/big thoughts:*
- concept of a perceptron carrying out linear algebra makes a lot of sense now.
- concept of scaling a MLP from a simple 2-2-1 to massive network like big LLMs have is making more sense too
- understanding what a TPU ACTUALLY is a little better:
	- a chip that solely does matrix multiplication, from what i currently know there is leaniancy in that definition.
- still do not understand systolic arrays. will consult UDL for that soon
- FPGA is making more sense too, new way of describing it is that it is coding breadboard logic gates
	- this also creates many new opportunities for prototyping on the way to solving XOR, in that 

fpga resources by alchitry:
 - intro to fpga: https://www.youtube.com/watch?v=-qpfv8KLXOk
 - first fpga project: https://www.youtube.com/watch?v=qs5OUNB868Q
 - IO https://www.youtube.com/watch?v=dnk6_uN5UyE

*dec 22 1:03pm*
been a minute, learning a bit about fpga matrix multiplication. basically looks smthn like this in 
python:

for i in range(n):
	for j in range(n):
		for k in range(n):
			C[i][j] += A[i][k] * B[k][j]
 
