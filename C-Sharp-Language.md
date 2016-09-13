# ส่วนประกอบของภาษา

## Identifiers
Identifiers เป็นอักขระตัวเดียวหรือหลายตัว (strings) ที่ใช้แทนชื่อของตัวแปร เมธอด พารามิเตอร์ หรืออื่นๆ ที่สามารถเก็บค่าและ/หรือเรียกใช้ค่าจากมันในภายหลังได้ โดยทั่วไปในการสร้าง identifier เรามักจะตั้งชื่อให้มีความหมายในตัว (self-documenting identifiers) โดยการนำคำต่างๆ มาสร้างเป็นชื่อของ identifier ที่มีความหมายเป็นเอกลักษณ์ เช่น FirstName, LastName เป็นต้น โดยการตั้งชื่อต้องเป็นไปตามกฏการตั้งชื่อในภาษา C# โดย identifier ประกอบด้วยอักษรต่างๆ ดังนี้
* ตัวอักษรในภาษาอังกฤษ (a ถึง z และ A ถึง Z) รวมทั้งเครื่องหมาย underscore (_) โดยสามารถอยู่ในตำแหน่งใดๆ ก็ได้
* ตัวเลข 0-9 แต่ห้ามใช้เป็นตัวอักษรขึ้นต้น 
* เครื่องหมาย @ สามารถใช้เป็นตัวอักษรตัวแรก แต่ห้ามใช้ในตำแหน่งอื่นๆ


Identifier จะมีลักษณะที่เรียกว่า case sensitive ดังนั้นต้องระวังในการใช้ตัวอักษรพิมพ์เล็กและพิมพ์ใหญ่ เช่น myVar และ MyVar จะเป็น identifier คนละตัวกัน

## คำสงวน (Keywords)

คำสงวน ไม่สามารถนำมาใช้เป็นชื่อตัวแปรหรือ identifier ใดๆ ได้ ยกเว้นว่าจะใส่เครื่องหมาย @ ไว้ข้างหน้า โดยคำสงวนทุกคำในภาษา C# จะเป็นตัวพิมพ์เล็กทั้งคำ ยกเว้นชนิดข้อมูลใน .NET จะใช้หลักการตั้งชื่อแบบ Pascal casing ตารางด้านล่างนี้คือคำสงวนในภาษา C#

abstract | const |extern | int	out	short	typeof
as	continue	false	interface	override	sizeof	uint
base	decimal	finally	internal	params	stackalloc	ulong
bool	default	fixed	is	private	static	unchecked
break	delegate	float	lock	protected	string	unsafe
byte	do	for	long	public	struct	ushort
case	double	foreach	namespace	readonly	switch	using
catch	else	goto	new	ref	this	virtual
char	enum	if	null	return	throw	void
checked	event	implicit	object	sbyte	true	volatile
class	explicit	in	operator	sealed	try	while


