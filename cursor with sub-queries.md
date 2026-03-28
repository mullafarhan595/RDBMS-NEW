**declare**

&#x20;**cursor c1 is select ename,salary from emp where salary =(select**

**max(salary) from emp where salary <(select max(salary) from emp));**

&#x20;**a emp.ename%type;**

&#x20;**b emp.salary%type;**

&#x20;**begin**

&#x20;**open c1;**

&#x20;**fetch c1 into a,b;**

&#x20;**dbms\_output.put\_line(a ||' ' ||b);**

&#x20;**close c1;**

&#x20;**end;**

