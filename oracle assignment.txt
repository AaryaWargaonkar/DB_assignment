
create table employees(
emp_id number primary key,
emp_name varchar2(50),
designation varchar2(50),
salary number check(salary > 0),
hire_date date
);

create table attendance(
att_id number primary key,
emp_id number,
present_days number check(present_days between 0 and 31),
month number check(month between 1 and 12),
year number check(year > 2000),
foreign key(emp_id) references employees(emp_id)
);

create table payroll(
payroll_id number primary key,
emp_id number,
base_salary number,
bonus number,
deductions number,
net_salary number,
pay_month number,
pay_year number,
foreign key(emp_id) references employees(emp_id)
);

create table backup_payroll(
backup_id number primary key,
payroll_id number,
emp_id number,
base_salary number,
bonus number,
deductions number,
net_salary number,
pay_month number,
pay_year number,
operation varchar2(20),
operation_date date
);

insert into employees values(1,'Aarya','manager',60000,to_date('10-01-2024','dd-mm-yyyy'));
insert into employees values(2,'Steve','developer',50000,to_date('15-03-2024','dd-mm-yyyy'));
insert into employees values(3,'Sakshi','tester',45000,to_date('20-06-2024','dd-mm-yyyy'));

insert into attendance values (1, 1, 29, 7, 2025);
insert into attendance values (2, 2, 22, 7, 2025);
insert into attendance values (3, 3, 17, 7, 2025);

create or replace procedure manage_payroll(p_payroll_id number,p_emp_id number,p_month number,p_year number,p_action varchar2)
is
v_salary number;
v_days number;
v_bonus number := 0;
v_deduction number := 0;
v_net_salary number;
begin
if lower(p_action) = 'insert' then select salary into v_salary from employees where emp_id = p_emp_id;
select present_days into v_days from attendance where emp_id = p_emp_id and month = p_month and year = p_year;

if v_days > 25 then
v_bonus := 1000;
end if;

if v_days < 20 then
v_deduction := 500;
end if;

v_net_salary := v_salary + v_bonus - v_deduction;
insert into payroll values(p_payroll_id,p_emp_id,v_salary,v_bonus,v_deduction,v_net_salary,p_month,p_year );
dbms_output.put_line('payroll inserted');

elsif lower(p_action) = 'update' then 
update payroll set bonus = bonus + 500,net_salary = base_salary + (bonus + 500) - deductions where payroll_id = p_payroll_id;
dbms_output.put_line('payroll updated');

elsif lower(p_action) = 'delete' then
delete from payroll where payroll_id = p_payroll_id;
dbms_output.put_line('payroll deleted');

elsif lower(p_action) = 'show' then
select net_salary into v_net_salary from payroll where payroll_id = p_payroll_id;
dbms_output.put_line('net salary = ' || v_net_salary);
end if;
end;

begin 
manage_payroll(1,1,7,2025,'insert'); 
manage_payroll(2,2,7,2025,'insert');
manage_payroll(3,3,7,2025,'insert');
end;
begin 
manage_payroll(1,1,7,2025,'show'); 
end;
begin 
manage_payroll(1,1,7,2025,'update'); 
end;
begin
manage_payroll(3,3,7,2025,'delete'); 
end;
select * from payroll;
begin 
manage_payroll(3,3,7,2025,'insert');
end;


create or replace trigger trg_payroll_insert
after insert on payroll
for each row
begin
insert into backup_payroll values(:new.payroll_id,:new.payroll_id,:new.emp_id,:new.base_salary,:new.bonus,
:new.deductions,:new.net_salary,:new.pay_month,:new.pay_year,'insert',sysdate);
end;

create or replace trigger trg_payroll_update
after update on payroll
for each row
begin
insert into backup_payroll values(:new.payroll_id + 100,:new.payroll_id,:new.emp_id,:new.base_salary,:new.bonus,
:new.deductions,:new.net_salary,:new.pay_month,:new.pay_year,'update',sysdate);
end;

create or replace trigger trg_payroll_delete
after delete on payroll
for each row
begin
insert into backup_payroll values(:old.payroll_id + 200,:old.payroll_id,:old.emp_id,:old.base_salary,:old.bonus,
:old.deductions,:old.net_salary,:old.pay_month,:old.pay_year,'delete',sysdate);
end;

create or replace trigger trg_auto_deduction
before insert on payroll
for each row
declare
v_days number;
begin
select present_days into v_days from attendance where emp_id = :new.emp_id and month = :new.pay_month and year = :new.pay_year;
if v_days < 15 then
:new.deductions := :new.deductions + 1000;
:new.net_salary := :new.net_salary - 1000;
end if;
end;


begin
manage_payroll(4,1,7,2025,'insert');
manage_payroll(5,2,7,2025,'insert');
end;
select * from backup_payroll;
begin
manage_payroll(4,1,7,2025,'update');
end;
begin
manage_payroll(5,2,7,2025,'delete');
end;

insert into employees values(6,'Steve','analyst',40000,to_date('01-01-2024','dd-mm-yyyy'));
insert into attendance values(6,6,12,7,2025);
begin
manage_payroll(6,6,7,2025,'insert');
end;
select * from payroll where payroll_id = 6;


select e.emp_name,e.designation,p.base_salary,p.net_salary from employees e inner join payroll p on e.emp_id=p.emp_id;
select emp_name from employees where emp_id in (select emp_id from attendance where present_days>(select avg(present_days) from attendance));
select e.emp_name,sum(p.deductions) as total_deduction from employees e inner join payroll p on e.emp_id=p.emp_id group by e.emp_name;

