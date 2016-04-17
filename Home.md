
#  NAME ASMA SOHAIL
#  ROLL NO 06 
#  MCS 2ND SMESTR
         
                      _**# STAK CODE IN JAVA**_





/*
 * To change this license header, choose License Headers in Project Properties.
 * To change this template file, choose Tools | Templates
 * and open the template in the editor.
 */
package stak.java;

/**
 *
 * @author Malik
 */
public class StakJava {
      public int[] stk=new int[10];
      public int top;

public StakJava(){
    this.top=-1;
}

public boolean isFull(){
    if(this.top==10-1) {
        return true;
    }
    else {
        return false;
    }
}
public boolean isEmpty(){
    if(this.top==-1) 
    {
        return true;
    }
    else 
    {
        return false;
    }
}
public void push(int num)
{
    if(isFull()==true) 
    {
        System.out.println("stack is full");
    }
    else
    {
        this.top=this.top+1;
        stk[this.top]=num;
    }
}
public void display(){
    if(isEmpty()==true)
    {
        System.out.println("stack is empty");
    }
    else
    {
        System.out.println("\ndisplay the stack elements:");
        for(int c=this.top;c>=0;c--) {
            System.out.print(stk[c] + " ");

        }
        System.out.println();
    }
}
public int pop(){
    int num = 0;
    if(isEmpty()==true)
    {
        System.out.print("stack is empty, not possible to pop any element");
    }
    else
    {
        System.out.print("pop element=");
        num=this.stk[this.top];
        this.top=this.top-1;
        System.out.print(num + " ");

    }
    return num;
}
public static void main(String[] args)
{
    StakJava stkObj=new StakJava();
    stkObj.push(45);
    stkObj.push(24);
    stkObj.push(34);
    stkObj.display();
    stkObj.pop();
    stkObj.display();
}
}

    