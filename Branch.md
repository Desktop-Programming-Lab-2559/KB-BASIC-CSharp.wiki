#การเปลี่ยนทิศทางการทำงานของโปรแกรม
##การเปลี่ยนทิศทางแบบไม่มีเงื่อนไข
การเปลี่ยนทิศทางการทำงานของโปรแกรมแบบไม่มีเงื่อนไข ทำได้โดยการเรียกใช้เมธอด หรือด้วยการใช้คำสั่ง goto, break, continue, return และ throw
##การเปลี่ยนทิศทางแบบมีเงื่อนไข (Conditional Branching) 
การเปลี่ยนทิศทางแบบมีเงื่อนไขใน C# มีลักษณะคล้ายกับในภาษา C, C++ ประกอบด้วยคำสั่ง if, else และ switch ทั้งนี้ เงื่อนไขที่นำมาตัดสินใจจะต้องมีชนิดเป็น boolean เท่านั้น คำสั่งการเปลี่ยนทิศทางของโปรแกรม จะมีทางเข้าและทางออกเพียงทางเดียว ยกเว้นเสียแต่มีการนำคำสั่งเปลี่ยนทิศทางแบบไม่มีเงื่อนไข เช่น goto และ throw มาไว้ภายใน
###คำสั่ง if
คำสั่ง if เป็นคำสั่งที่นำเงื่อนไขมาใช้ในการตัดสินใจเพื่อเปลี่ยนทิศทางการทำงานของโปรแกรม โดยมีรูปแบบดังต่อไปนี้

* Flowchart

<img src="https://github.com/Desktop-Programming-Lab-2559/BASIC-CSharp/blob/master/imgs/p2.png">

* รูปแบบของคำสั่ง if

``` cs
if(condition)
{
    statements;
}
```
###คำสั่ง if…else

* Flowchart ของ if…else

<img src="https://github.com/Desktop-Programming-Lab-2559/BASIC-CSharp/blob/master/imgs/p3.png">

* รูปแบบคำสั่ง

``` cs
if(condition)
{
    statements;
}
else
{
    statements;
}
```

### คำสั่ง if ซ้อนกัน (nested if)

* Flowchart ของ nested if

<img src="https://github.com/Desktop-Programming-Lab-2559/BASIC-CSharp/blob/master/imgs/p4.png">

* รูปแบบคำสั่ง
``` cs
    if(condition)
    {
        statements;
        if(condition)
        {
            statements;
        }
    }
```

### คำสั่ง if…else…if

* Flowchart ของ if…else…if

<img src="https://github.com/Desktop-Programming-Lab-2559/BASIC-CSharp/blob/master/imgs/p5.png">

* รูปแบบคำสั่ง
``` cs
    if (condition)
    {
        statements;
    }
    else if (condition)
    {
        statements;
    }
    ...

    else 
    {
        statements;
    }

```
### คำสั่ง Switch
* Flowchart ของ if…else…if

<img src="https://github.com/Desktop-Programming-Lab-2559/BASIC-CSharp/blob/master/imgs/p6.png">

* รูปแบบคำสั่ง
``` cs
    switch (variable)
    {
        case constant_1:
            statements;
            break;
        case constant_2:
            statements;
            break;
        ...
        case constant_n:
            break;
        default:
            statements;
            break;
    }

```

ในภาษา C# เราสามารถใช้ค่าคงที่ที่เป็น string ก็ได้ เช่น

``` cs
    switch (day)
    {
        case "Sunday":
            statements;
            break;
        ...
        default:
            statements;
            break;
    }
``` 


