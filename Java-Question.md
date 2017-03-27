# Java Questions

Q1. Why is Java called the “Platform Independent Programming Language”?  

    Ans. - After java executed, it can run on any platform without executed again.  
Q2. What is the difference between JDK and JRE?  

    Ans. - JDK or Java Development Kit -> use for developing java program.  
           JRE or  Java Runtime Environment -> only run java program, can't develop java program.  

Q3. What are the primitive data types supported by Java? What is “Autoboxing and Unboxing”?  

    Ans. - byte,short,int,long,float,double,boolean,char
          Autoboxing ->  conversion of primitive data types into an object.
          Unboxing ->  conversion of an object into primitive data types.
          Example : 
                  Integer i = 10;
                  int x = i; // unboxing 
                  int i = 10;
                  Integer x = i;// autoboxing
                
                  
Q4. What does the “static” keyword as seen in “public static void main(String[] args)” mean?  
  
    Ans. - It can call directly without instantiate.
Q5. Why can’t you access “non-static variables” in the “static” context?  
  
    Ans. -
Q6. What is a constructor? What does a “default constructor” look like?  
  
    Ans. - Constructor is execution when create a new object,default constructor -> constructor that we don't require specific parameter of constructor 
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
 
    Ans. -
Q8. What is the difference between the “==” operator and the “equals” method?  
    
    Ans. -
Q9. What is the difference between the “String”, “StringBuilder”, and “StringBuffer” classes?
    
    Ans. -
Q10. What is the difference between the “final” keyword and the “finally” keyword?    

    Ans. - final -> if it in front of the variable type it means it can't change the value
         - finally -> same as final but use in try-catch
Q11. What are Java’s “enum” classes?    
  
    Ans. - enum 
Q12. What are the basic “Interfaces” of the Java Collections Framework (JCF)?   
     
    Ans. -