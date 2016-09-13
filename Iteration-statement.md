## คำสั่งควบคุมการวนรอบ (Iteration statement)
### คำสั่ง While

* Flowchart

<img src="https://github.com/Desktop-Programming-Lab-2559/BASIC-CSharp/blob/master/imgs/p7.png">

* รูปแบบของคำสั่ง while

``` cs
    while (condition)
    {
        statements;
    }

```

### คำสั่ง do…while

* Flowchart

<img src="https://github.com/Desktop-Programming-Lab-2559/BASIC-CSharp/blob/master/imgs/p8.png">

* รูปแบบของคำสั่ง do…while

``` cs
    do
    {
        statements;
    }
    while (condition)
```

### คำสั่ง for

* Flowchart

<img src="https://github.com/Desktop-Programming-Lab-2559/BASIC-CSharp/blob/master/imgs/p9.png">

* รูปแบบของคำสั่ง for

``` cs
    for (initialization; conditional check ; update)
    {
        statements;
    }

```


### คำสั่ง break

* Flowchart

<img src="https://github.com/Desktop-Programming-Lab-2559/BASIC-CSharp/blob/master/imgs/p10.png">

### คำสั่ง continue

* Flowchart

<img src="https://github.com/Desktop-Programming-Lab-2559/BASIC-CSharp/blob/master/imgs/p11.png">


### คำสั่ง foreach…in

 คำสั่ง foreach…in ใช้สำหรับการวนลูปเพื่อดึงค่าสมาชิกในอาเรย์ออกมาใช้ครั้งละ 1 ตัว โดยชนิดข้อมูลที่ดึงออกมาจะต้งเป็นชนิดเดียวกับสมาชิกในอาเรย์

``` cs
    foreach (var_type var in var_array )
    {
        statements;
    }

```
* ตัวอย่างการใช้งานคำสั่ง foreach…in

``` cs
    class Program
    {
        static void Main(string[] args)
        {
            int[] collection = { 1, 2, 3, 4, 5 };
            foreach (var item in collection)
            {
                Console.WriteLine(item);
            }
        }
    }
```



