1. 3 is printed. i < 3 is false, so the loop exits. However, i keeps the value 3. Since var is function scoped, it can be accessed outside of the for loop and in line 12. However, i should return 2 not 3, since it should index through 0, 1, 2 since there are 3 elements in the array.
2. 150 is printed. After the loop ends, discounted price holds the last value, 300 * 0.5 = 150. Since var is function scoped, discounted price keeps its value and can be accessed outside the loop.
3. 150 is printed. After the loop ends, final price takes discounted price's value, 150. Since final price uses var, it can be accessed outside the for loop.
4. [50,100,150] is returned. After each iteration of the loop, the final prices are pushed to the array. 50, 100, and 150 will be pushed. 
5. There will be an error because let i is block scoped, and cannot be accessed outside the for loop
6. There will be an error because let discountPrice is block scoped, and cannot be accessed outside the for loop
7. 150 will be printed. Since let finalPrice is declared outside the for loop, there will not be an error.
8. [50,100,150] will be returned. After each iteration, the final price is appended to the discounted array. Let affect much because nothing is declared inside the for loop, then accessed outside of it. 
9. There will be an error because let i is in the for loop, and cannot be accessed outside the loop.
10. 3 will be printed. This is because the length of the input array is 3.
11. [50,100,150] will be returned. This is because the discounted prices are added to the array after each iteration of the loop. 
12. A. student['name'] B. student['Grad Year'] C. student['greeting']() D. student['Favorite Teacher'].name E. student['courseLoad][0]
13. 
    * A. '3'+2 = 32. String concatination. 
    * B. '3'-2 = 1. Subtraction. 
    * C. 3+null = 0. Null is zero. 
    * D. '3'+null = '3null'. String concatination
    * E. true+3 = 4. True is 1. 
    * F. false+null = 0. False and null are 0. 
    * G. '3'+undefined = '3undefined'. String concatination. 
    * H. '3' - undefined = NaN. 3-NaN = NaN.
14. 
    * A. '2'>1. True. 2>1. 
    * B. '2'<'12'. False. Lexographically, '2' is greater than '1'
    * C. 2 == '2'. True. '==' turns '2' into 2. 2==2 is true
    * D. 2 === '2'. False. '===' Checks type and value. 2 and '2' are not the same type
    * E. true == 2. False. true = 1. 1==2 is false.
    * F. true == Boolean(2). True. Boolean(2) = true. true==true.
15. '==' only compares the value. Two variables can have different variable types and still be valid. '===' compares the value and the variable type. If two variables do not have the same type, it will not be valid. 
16. for(let prop in statistics){
        if(prop.startsWith('r')||statistics[prop]%2!==0){
            console.log(statistics[prop]);
        }
    }
17. [2,4,6]. The modify array takes doSomething as its function, which is multiplying by 2. That means all the elements in the array are multiplied by 2.
18. function printTime() {
    let d = new Date();
    let time = d.toLocaleTimeString();
    console.log(time);
    }

    printTime();

    setInterval(printTime, 1000);
19. 1, 4, 3, 2