Welcome to the C-Basics wiki!
1. Class - Components of a class - * Namespace - represents common set of categories ( classes, structure , interface etc.,) 
                                   * Fields  - are those which are not exposed to the outside world and does not have  getter and setter . e.g., private int -a . This variable cab be set using the properties or using constructor. 

Visual code interface commands:
1. open powershell
Navigate to the folder we need
create the empty solution
create the project file for the solution
create the console application  
                                     
delegates and collection ,
thread 
refelection ,
generics
linq




18/12/2018

1.Static Constructor 


24/12/2018

try on two data types while inherting 

class caluclator<t> : Icalucaltore<T> where T:int - this works 

class caluclator<t> : Icalucaltore<T> where T:int , double - try this

26/12/2018:
Array and ArrayList
Why array only with value type.
Differnce between dictorya and key value pair.
how is arraylist stored in memeory 
lifo and fifo types in c#
Repository generic pattern
Delegates
reflection


domian driven design by eric evans

28/12/2018
func<T1,T2> T1 = is input , T2 is output . Func can take 0-16 parameters . Func has always have return values.
 
Action<T1> just has input , never has return value. 

Delegate ()

Predicate  always return true or false as it predicts if we can do or not.

keywords : voilatile , internal , extern , yield , readonly , const , sealed .

02/01/2019

Refelection:

We have employee class and it has 5 properties and its exposed using service , but 5 properties are not known to the outside work. Using reflection we can retrieve the properties by using obj.propertyinfo so this is how we use reflection one of the example. 

objects fully qualified names and getting the assembly names and other details are retrieved using the reflection. its one kind of example . We have to do a work on this by creating the class and make its object and try to see what are the information you can retrieve using reflection 

