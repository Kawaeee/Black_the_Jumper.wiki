# Java Questions

Q1. Why is Java called the “Platform Independent Programming Language”?  

    Ans. - After java executed, it can run on any platform without executed again.  
Q2. What is the difference between JDK and JRE?  

    Ans. - JDK or Java Development Kit use for developing java program.  
           JRE or  Java Runtime Environment can only run java program, can't develop java program.  

Q3. What are the primitive data types supported by Java? What is “Autoboxing and Unboxing”?  

    Ans. - byte,short,int,long,float,double,boolean,char
          Autoboxing is conversion of primitive data types into an object.
          Unboxing is conversion of an object into primitive data types.
          Example : 
                  Integer i = 10;
                  int x = i; // unboxing 

                  int i = 10;
                  Integer x = i;// autoboxing
                
                  
Q4. What does the “static” keyword as seen in “public static void main(String[] args)” mean?  
  
    Ans. - It can call directly without instantiate.
Q5. Why can’t you access “non-static variables” in the “static” context?  
  
    Ans. - It can't access because non-static variables can use only on their class,other class can't use them.Static variable can use on any class,other class can use them by declare class before using variable like this World.level -> it means variable level that in the World class. 
         
Q6. What is a constructor? What does a “default constructor” look like?  
  
    Ans. - Constructor is execution when create a new object.
         - default constructor is a constructor that we don't require specific parameter of constructor.
.
    Example :   public class Player{
                  String name,id;                   
                   public Player(){ // default constructor without any parameters
                      name = "";
                       id  = "59130500xxx";
                       }
                   public Player(String name,String id){ //constructor that require two String
                      this.name = name;
                      this.id = id;
                       }
                  }

Q7. What is the difference between String s1 = new String(“CSC105”); and String s2 = “CSC105”;?   
 
    Ans. - s1 ->  create an address that stores "CSC105" and point to it.
           s2 ->  point to address that store "CSC105",it doesn't create an new address.
Q8. What is the difference between the “==” operator and the “equals” method?  
    
    Ans. - "==" operator use to check that two references are same to each other.
           equals() use to check Objects that have a same value.
Q9. What is the difference between the “String”, “StringBuilder”, and “StringBuffer” classes?
    
    Ans. - String -> immutable -> it can't change value that it store in String object.
           StringBuilder -> mutable,faster than StringBuffer because it isn't a thread safe. 
           StringBuffer -> mutable -> it can change value that it store in String object. 
Q10. What is the difference between the “final” keyword and the “finally” keyword?    

    Ans. - final -> if it in front of the variable type it means it can't change the value.
         - finally -> same as final but use in try-catch.
Q11. What are Java’s “enum” classes?    
  
    Ans. - enum class is a class that contains set of constants.
           Example : public enum Day {
                  SUNDAY, MONDAY, TUESDAY, WEDNESDAY,
                  THURSDAY, FRIDAY, SATURDAY 
                       }
Q12. What are the basic “Interfaces” of the Java Collections Framework (JCF)?   
     
    Ans. - Basic “Interfaces” of the Java Collections Framework are Set, List, Queue,and Map.