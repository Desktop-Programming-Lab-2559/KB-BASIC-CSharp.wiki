#ตัวดำเนินการ (Operators)
ตัวดำเนินการในภาษา C# ส่วนใหญ่จะเหมือนกับตัวดำเนินการในภาษา C และ C++ แต่จะมีบางตัวที่เพิ่มความรัดกุมในการตรวจสอบขณะใช้งาน เช่น เครื่องหมาย = ซึ่งใช้ในการกำหนดค่าและ == ที่ใช้ในการเปรียบเทียบ

##ตัวดำเนินการกำหนดค่า (Assignment Operators)

ตัวดำเนินการกำหนดค่า มีหน้าที่กำหนด rvalue ให้กับ lvalue


<img src="https://github.com/Desktop-Programming-Lab-2559/BASIC-CSharp/blob/master/imgs/p12.png">

## ตัวดำเนินการทางคณิตศาสตร์ (Methematical Operators)
ภาษา C# มีตัวดำเนินการทางคณิตศาสตร์ทั้งหมด 5 ตัว ประกอบด้วยการกระทำทางคณิตศาสตร์ 4 ตัว ได้แก่การบวก (+) ลบ (-) คูณ (*) หาร (/) และตัวดำเนินการพิเศษที่ใช้หาค่าเศษจากการหารอีก 1 ตัว เรียกว่า modulo ใช้เครื่องหมาย % ในการดำเนินการ
##ตัวดำเนินการเพิ่มค่า/ลดค่า ครั้งละ 1 หน่วย (Incremental/Decremental)
ตัวดำเนินการเพิ่มค่า/ลดค่าในภาษา C# มีลักษณะการใช้งานเช่นเดียวกับภาษา C นั่นคือใช้เครื่องหมาย ++ สำหรับการเพิ่มค่า และเครื่องหมาย -- สำหรับการลดค่าที่เก็บในตัวแปรขึ้นหรือลงครั้งละ 1 หน่วย ตัวอย่างเช่น
``` csharp
    int a = 10;
    a++;
```
หลังจากดำเนินการแล้วจะได้ a = 11
##ตัวดำเนินการเพิ่ม/ลดค่า (Calculate & reassign operator)
ตัวดำเนินการนี้จะต่างจาก Incremental/Decremental เนื่องจากเราสามารถระบุค่าที่ต้องการปรับปรุงลงไปในสมการ และสามารถใช้ตัวดำเนินการทางคณิตศาสตร์และตรรกะได้ด้วย ตัวดำเนินการนี้จะทำการคำนวณแล้วนำค่าที่ได้ใส่กลับลงไปในตัวแปรเดิม ดังตัวอย่าง

``` cs
1. double mySalary = 1000d;
2. mySalary = mySalary * 1.10d;
``` 

เราสามารถเขียนบรรทัดที่ 2 ได้เป็น
``` cs
2. mySalary *= 1.10d;
```

นอกจากนี้เราสามารถใช้ตัวดำเนินการต่างๆ มาประกอบเป็น Calculate & reassign operator ได้ เช่น +=, -=, *=, /=, %= 

## Prefix/Postfix operator


ตัวดำเนินการ Incremental/Decremental สามารถวางไว้ได้ทั้งด้านหน้าและด้านหลังตัวแปร ซึ่งลักษณะการวางทั้งสองตำแหน่งจะให้ผลในการดำเนินการที่แตกต่างกัน ดังตัวอย่าง

**ตัวอย่าง Prefix:**
``` cs
int firstValue = 10;
int secondValue = 20;
firstValue = secondValue++;
Console.WriteLine("{0},{1}", firstValue, secondValue);
```

**ตัวอย่าง Postfix:**
``` cs
int firstValue = 10;
int secondValue = 20;
firstValue = ++secondValue;
Console.WriteLine("{0},{1}", firstValue, secondValue);
```

##ตัวดำเนินการเปรียบเทียบ (Relational Operators)
ตัวดำเนินการเปรียบเทียบ ใช้เปรียบเทียบค่า 2 ค่า อาจจะเป็นตัวแปรหรือค่าคงที่ต่างๆ ก็ได้ แล้วให้ผลการเปรียบเทียบเป็นชนิด boolean (true หรือ false) เท่านั้น ซึ่งผลจากการเปรียบเทียบอาจนำไปใช้กับคำสั่งเปลี่ยนทิศทางการดำเนินงานของโปรแกรม 

**ตัวอย่าง** 
เมื่อกำหนดให้ bigValue = 100 และ smallValue = 50

ชื่อ|	ตัวดำเนินการ|	ตัวอย่าง|	ผลที่ได้
----|:----:|----|:----:
Equals |   ==    |	bigValue == 100 <br> bigValue == 80|	true <br> false
Not equals|  	!=	|bigValue != 100<br> bigValue != 80| 	false<br> true
Greater than|	> 	|bigValue > smallValue | 	true
Greater than or equals|	>=	b|igValue >= smallValue <br> smallValue >= bigValue	|true <br> false
Less than|	<	|bigValue < smallValue	|false
Less than or equals|	<=	|smallValue <= bigValue <br> bigValue <= smallValue	|true <br> false


## Operator Precedence

ประเภท (ตามลำดับความสำคัญ)	| ตัวดำเนินการ |	ลำดับการกระทำ
-------|----------|:-------:
Primary|	x.y    f(x)    a[x]    x++    x--    new    typeof    default    checked    unchecked    delegate|	left
Unary|	+    -    !    ~    ++x    --x    (T)x|	right
Multiplicative|	*    /    %	|left
Additive|	+    -	|left
Shift|	<<    >>	|left
Relational|	<    >    <=    >=    is    as	|left
Equality|	==    !=	|right
Logical AND|	&	|left
Logical XOR|	^	|left
Logical OR|	\|	|left
Conditional AND|	&&	|left
Conditional OR|	\|\|	|left
Null Coalescing|	??	|left
Ternary|	?:	|right
Assignment|	=    *=    /=    %=    +=    -=    <<=    >>=    &=    ^=    \|=    =>	|right

## The ternary operator

ตัวดำเนินการพิเศษตัวหนึ่งในภาษา C# เรียกว่า ternary operator ประกอบด้วยเครื่องหมาย 2 ตัว คือ ? และ : โดยมีรูปแบบการใช้งานคือ 
``` cs
cond-expr  ? expr1  : expr2
```  
การทำงานของตัวดำเนินการนี้จะเริ่มจากการพิจารณา cond-expr หน้าเครื่องหมาย ? ซึ่งต้องให้ผลลัพธ์เป็นชนิด boolean เท่านั้น ถ้าผลลัพธ์เป็น true จะทำงานในคำสั่ง expr1 ถ้าเป็น false จะทำงานในคำสั่ง expr2
