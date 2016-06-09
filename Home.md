# Welcome to the random-number-generator wiki!

## What is this project about?
This is a C program that generates random numbers by using 2 different algorithm based on user’s choice, and draws histogram of samples. User enters ‘1’ or ‘2’ to select which algorithm will be used to generate random numbers, seed for using as first number to generate random numbers and number of samples. The program draws histogram of sample space showing number of occurrences in ranges. 

The program asks user to select between MID-PRNG and LSD-PRNG algorithm to be used for generating random numbers. Then, user enters seed as 5 digit number and number of samples. MID-PRNG gets square of seed and takes middle 5 digits of the new number. For example, user enters 39526 as seed, then square of the seed is 1562304676. The program uses middle 5 digits for generating 5 digit random number, in this example the random number generated from 15**62304**676 is 62304. The other algorithm LSD-PRNG multiplies the seed by prime number 73, then gets least significant 5 digits of it which are last 5 digits. For example, user enters 39526 as seed, then product of the seed by 73 is 2885398. In this case random number generated from 28**85398** is 85398. It maps samples by getting modulus of the sample with 500, and maps into 5 ranges starting from 1 to 500 (1..100-101..200 and goes on). The program generates random numbers as many as ‘number of samples’ entered by user and maps them into ranges. Moreover, it counts how many samples are in the ranges. Finally, it show histogram of samples as drawing by using * and printing percentage next to it. 

The program handles all cases such as while using MID-PRNG algorithm, it gets square of the seed, and seed’s number of digits can be even or odd. For that both cases, program gets middle 5 digits of the squared number with the syntax given below:

		If number of digits is even:    (x)(5-digit seed)(x+1)    ( for 42345379, seed is 23453)

		If number of digits is odd:     (x)(5-digit seed)(x)      ( for 7219452, seed is 21945)

Another case that program must handle is while using LSD-PRNG algorithm seed cannot be even number or ends in a 5. If the seed is a even or ends in a 5, program must give an error about it. 

For both algorithm; if squared number in MID-PRNG or product in LSD-PRNG has less than 5 digit, program gets number as seed without any process. For example, seed is 462, then product of the seed by 73 is 33726 according to LSD-PRNG algorithm. Program does not process product, uses it as seed.


**Ugurcan Polat**


