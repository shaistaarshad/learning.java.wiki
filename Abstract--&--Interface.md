What is an interface

Interface looks like class but it is not a class. An interface can have methods and variables just like the class but the methods declared in interface are by default abstract (only method signature, no body). Also, the variables declared in an interface are public, static & final by default. We will discuss these points in detail later in this post.

Declaration
Interfaces are declared by specifying a keyword “interface”. E.g.:

interface My Interface
{
   /* All the methods are public abstract by default
    * Note down that these methods are not having body
    */
   public void method 1();
   public void method 2();
}


Interface Implementation

interface My Interface
{
   public void method 1();
   public void method 2();
}
class XYZ implements My Interface
{
  public void method 1()
  {
      System.out.println("implementation of method 1");
  }
  public void method 2()
  {
      System.out.println("implementation of method 2");
  }
  public static void main(String arg[])
  {
      My Interface obj = new XYZ();
      obj. method 1();
  }
}
Output:

implementation of method 1

Abstract class
If a class contain any abstract method then the class is declared as abstract class. An abstract class is never instantiated. It is used to provide abstraction. Although it does not provide 100% abstraction because it can also have concrete method.

Syntax :

abstract class class_name { }

Abstract method
Syntax :

abstract return_type function_name ();    // No definition

Example of Abstract class


                    abstract class A
{
 abstract void call me(); 
}
class B extends A
{
 void call me()
 {
  System.out.println("this is call me."); 
 }
 public static void main(String[] args)
 {
  B b=new B();
  becalm();
 }
}
output: this is call me.