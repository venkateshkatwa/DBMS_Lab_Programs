
Database Management Systems Lab Record

Venkatesh Katwa
USN 1BM26CS436T

Contents
1. Insurance Database  ·  2
2. Banking Database  ·  9
3. Employee Database  ·  15
4. Supplier Database  ·  22
NoSQL Databases
1. Restaurant Database  ·  27
2. Customer Database  ·  34
3. Student Database  ·  36
4. Employee Database  ·  39
1  Insurance Database
Entity Relationship Diagram
Track drivers, vehicles, ownership, reported accidents, and the damage recorded for each participating driver and car.
 
The ZIP calls the driver table person. The original ER diagram labels the entity PERSON.
Insurance Database
Table Creation
CREATE TABLE person (
    Driver_id varchar(10) PRIMARY KEY,
    name varchar(10),
    address varchar(10)
);
CREATE TABLE car (
    reg_num varchar(10) PRIMARY KEY,
    model varchar(10),
    year int
);
CREATE TABLE owns (
    driver_id VARCHAR(10),
    reg_num VARCHAR(10),
    PRIMARY KEY (driver_id, reg_num),
    FOREIGN KEY (driver_id) REFERENCES person(driver_id),
    FOREIGN KEY (reg_num) REFERENCES car(reg_num)
);
CREATE TABLE accident (
    report_num INT PRIMARY KEY,
    accident_date DATE,
    location VARCHAR(50)
);
CREATE TABLE participated (
    Driver_id VARCHAR(10),
    reg_num VARCHAR(10),
    report_num INT,
    damage_amount DECIMAL(10,2),
    FOREIGN KEY (Driver_id) REFERENCES person(Driver_id),
    FOREIGN KEY (reg_num) REFERENCES car(reg_num)
);
Insurance Database
Sample Data
INSERT INTO person VALUES
    (101, "vikas", "bengalore"),
    (102, "vinay", "mangalore"),
    (103, "Ajay", "bengalore"),
    (104, "nandish", "mumbai"),
    (105, "akshay", "bengalore");
INSERT INTO car VALUES
    (1011, "BMW", 1989),
    (1012, "Maruthi", 2011),
    (1013, "Honda", 2011),
    (1014, "BMW Turbo", 2000),
    (1015, "Toyota", 1970);
INSERT INTO owns VALUES
    (101,1011),
    (102,1012),(103,1013),(104,1014),(105,1015);
INSERT INTO accident VALUES
    (5001, '2026-01-15', 'Bangalore'),
    (5002, '2026-02-20', 'Mangalore'),
    (5003, '2026-03-10', 'Mumbai'),
    (5004, '2026-09-13', 'Bengalore'),
    (5005, '2026-01-20', 'Maharashtra');
INSERT INTO participated VALUES
    (101, 1011, 5001, 25000.00),
    (102, 1012, 5002, 15000.00),
    (103, 1013, 5003, 10000.00),
    (104, 1014, 5004, 30000.00),
    (105, 1015, 5005, 240000.00);
Verify the seed rows
SELECT 'person' AS table_name, COUNT(*) AS rows_loaded FROM person
UNION ALL
SELECT 'car' AS table_name, COUNT(*) AS rows_loaded FROM car
UNION ALL
SELECT 'owns' AS table_name, COUNT(*) AS rows_loaded FROM owns
UNION ALL
SELECT 'accident' AS table_name, COUNT(*) AS rows_loaded FROM accident
UNION ALL
SELECT 'participated' AS table_name, COUNT(*) AS rows_loaded FROM participated;
Output
+--------------+-------------+
| table_name   | rows_loaded |
+--------------+-------------+
| person       |           5 |
| car          |           5 |
| owns         |           5 |
| accident     |           5 |
| participated |           5 |
+--------------+-------------+
5 rows in set
Insurance Database
Questions Queries and Outputs
Query 1
Display accident date and location
SELECT DISTINCT accident_date, location FROM accident;
Output
+---------------+-------------+
| accident_date | location    |
+---------------+-------------+
| 2026-01-15    | Bangalore   |
| 2026-02-20    | Mangalore   |
| 2026-03-10    | Mumbai      |
| 2026-09-13    | Bengalore   |
| 2026-01-20    | Maharashtra |
+---------------+-------------+
5 rows in set
Query 2
Display accident date and location
The lab transcript repeats this query after adding accident 5006.
INSERT INTO accident VALUES (5006, '2026-11-04', 'Mumbai');
SELECT DISTINCT accident_date, location FROM accident;
Output
+---------------+-------------+
| accident_date | location    |
+---------------+-------------+
| 2026-01-15    | Bangalore   |
| 2026-02-20    | Mangalore   |
| 2026-03-10    | Mumbai      |
| 2026-09-13    | Bengalore   |
| 2026-01-20    | Maharashtra |
| 2026-11-04    | Mumbai      |
+---------------+-------------+
6 rows in set
Insurance Database
Questions Queries and Outputs
Query 3
Display driver IDs for accidents with damage amount greater than or equal to Rs. 25000
The lab transcript also corrects the damage for report 5003.
UPDATE participated SET damage_amount = 25000
WHERE reg_num = '1013' AND report_num = 5003;
SELECT DISTINCT Driver_id FROM participated
WHERE damage_amount >= 25000 ORDER BY Driver_id;
Output
+-----------+
| Driver_id |
+-----------+
| 101       |
| 103       |
| 104       |
| 105       |
+-----------+
4 rows in set
Query 4
Display the CAR relation in ascending order of manufacturing year
SELECT * FROM car ORDER BY year, reg_num;
Output
+---------+-----------+------+
| reg_num | model     | year |
+---------+-----------+------+
| 1015    | Toyota    | 1970 |
| 1011    | BMW       | 1989 |
| 1014    | BMW Turbo | 2000 |
| 1012    | Maruthi   | 2011 |
| 1013    | Honda     | 2011 |
+---------+-----------+------+
5 rows in set
Query 5
Find the number of accidents involving cars of a specified model, for example Lancer
Toyota is the model used in the ZIP transcript. Substituting Lancer returns 0 on these rows.
SELECT COUNT(DISTINCT p.report_num) AS num_accidents
FROM participated AS p
JOIN car AS c ON c.reg_num = p.reg_num
WHERE c.model = 'Toyota';
Output
+---------------+
| num_accidents |
+---------------+
|             1 |
+---------------+
1 row in set
Insurance Database
Questions Queries and Outputs
Query 6
Find the total number of people who owned cars involved in accidents in 2008
SELECT COUNT(DISTINCT o.driver_id) AS total_owners
FROM owns AS o
JOIN participated AS p ON p.reg_num = o.reg_num
JOIN accident AS a ON a.report_num = p.report_num
WHERE a.accident_date >= '2008-01-01'
  AND a.accident_date < '2009-01-01';
Output
+--------------+
| total_owners |
+--------------+
|            0 |
+--------------+
1 row in set
The supplied accident dates are all in 2026.
Query 7
List the PARTICIPATED relation in descending order of damage amount
SELECT * FROM participated ORDER BY damage_amount DESC, Driver_id;
Output
+-----------+---------+------------+---------------+
| Driver_id | reg_num | report_num | damage_amount |
+-----------+---------+------------+---------------+
| 105       | 1015    | 5005       |     240000.00 |
| 104       | 1014    | 5004       |      30000.00 |
| 101       | 1011    | 5001       |      25000.00 |
| 103       | 1013    | 5003       |      25000.00 |
| 102       | 1012    | 5002       |      15000.00 |
+-----------+---------+------------+---------------+
5 rows in set
Insurance Database
Questions Queries and Outputs
Query 8
Find the average damage amount
SELECT CAST(AVG(damage_amount) AS DECIMAL(14,6)) AS avg_damage
FROM participated;
Output
+--------------+
| avg_damage   |
+--------------+
| 67000.000000 |
+--------------+
1 row in set
Query 9
Find the maximum damage amount
SELECT MAX(damage_amount) AS max_damage FROM participated;
Output
+------------+
| max_damage |
+------------+
|  240000.00 |
+------------+
1 row in set
2  Banking Database
Entity Relationship Diagram
Track branches, customers, accounts, depositors, and branch loans. Customer-level loan queries require a link between a customer and a loan.
 
The setup uses bank_database.txt, including its initial balance of 8000.00 for account 1004.
Banking Database
Table Creation
CREATE TABLE branch (
    branch_name VARCHAR(50),
    branch_city VARCHAR(50),
    assets DECIMAL(10, 2),
    PRIMARY KEY (branch_name)
);
CREATE TABLE customer (
    Customer_name VARCHAR(50),
    Street VARCHAR(100),
    C_City VARCHAR(50),
    PRIMARY KEY (Customer_name)
);
CREATE TABLE account (
    Account_No INT,
    branch_name VARCHAR(50),
    balance DECIMAL(15, 2),
    PRIMARY KEY (Account_No),
    FOREIGN KEY (branch_name) REFERENCES branch(branch_name)
);
CREATE TABLE depositor (
    Customer_name VARCHAR(50),
    Account_No INT,
    PRIMARY KEY (Customer_name, Account_No),
    FOREIGN KEY (Customer_name) REFERENCES customer(Customer_name),
    FOREIGN KEY (Account_No) REFERENCES account(Account_No)
);
CREATE TABLE loan (
    Loan_No INT,
    branch_name VARCHAR(50),
    amount DECIMAL(15, 2),
    PRIMARY KEY (Loan_No),
    FOREIGN KEY (branch_name) REFERENCES branch(branch_name)
);
Banking Database
Sample Data
INSERT INTO branch VALUES
    ('Main branch', 'bengalore', 500000.00),
    ('MG Road Branch', 'Mysore', 450000.00),
    ('Central Branch', 'Belgavi', 750000.00),
    ('Colony Branch', 'Haveri', 600000.00),
    ('Market Branch', 'mangaluru', 700000.00);
INSERT INTO customer VALUES
    ('Raju', 'GKW layout', 'Bangalore'),
    ('Vikas', '3rd main road', 'mangalore'),
    ('Vinay', 'College Road', 'Vijayapure'),
    ('Ajay', 'Ganesh Road', 'Bangalore'),
    ('Akshay', '2nd main road', 'Belgavi');
INSERT INTO account VALUES
    (1001, 'Main branch', 25000.00),
    (1002, 'MG Road Branch', 50000.00),
    (1003, 'Central Branch', 70000.00),
    (1004, 'Colony Branch', 8000.00),
    (1005, 'Market Branch', 20000.00);
INSERT INTO depositor VALUES
    ('Raju', 1001),
    ('Vikas', 1002),
    ('Vinay', 1003),
    ('Ajay', 1004),
    ('Akshay', 1005);
INSERT INTO loan VALUES
    (501, 'Main branch', 100000.00),
    (502, 'MG Road Branch', 250000.00),
    (503, 'Central Branch', 150000.00),
    (504, 'Colony Branch', 280000.00),
    (505, 'Market Branch', 350000.00);
Verify the seed rows
SELECT 'branch' AS table_name, COUNT(*) AS rows_loaded FROM branch
UNION ALL
SELECT 'customer' AS table_name, COUNT(*) AS rows_loaded FROM customer
UNION ALL
SELECT 'account' AS table_name, COUNT(*) AS rows_loaded FROM account
UNION ALL
SELECT 'depositor' AS table_name, COUNT(*) AS rows_loaded FROM depositor
UNION ALL
SELECT 'loan' AS table_name, COUNT(*) AS rows_loaded FROM loan;
Output
+------------+-------------+
| table_name | rows_loaded |
+------------+-------------+
| branch     |           5 |
| customer   |           5 |
| account    |           5 |
| depositor  |           5 |
| loan       |           5 |
+------------+-------------+
5 rows in set
Banking Database
Questions Queries and Outputs
Query 1
Find customers who have an account at every branch located in Delhi.
SELECT d.Customer_name
FROM depositor AS d
JOIN account AS a ON a.Account_No = d.Account_No
JOIN branch AS b ON b.branch_name = a.branch_name
WHERE LOWER(b.branch_city) = 'delhi'
GROUP BY d.Customer_name
HAVING COUNT(DISTINCT a.branch_name) = (
    SELECT COUNT(*) FROM branch WHERE LOWER(branch_city) = 'delhi'
);
Output
Empty set (0 rows)
The ZIP contains no Delhi branches.
ZIP example using the city bengalore
SELECT d.Customer_name
FROM depositor AS d
JOIN account AS a ON a.Account_No = d.Account_No
JOIN branch AS b ON b.branch_name = a.branch_name
WHERE LOWER(b.branch_city) = 'bengalore'
GROUP BY d.Customer_name
HAVING COUNT(DISTINCT a.branch_name) = (
    SELECT COUNT(*) FROM branch WHERE LOWER(branch_city) = 'bengalore'
);
Output
+---------------+
| Customer_name |
+---------------+
| Raju          |
+---------------+
1 row in set
Query 2
Find customers who have a loan at the bank but do not have an account.
SELECT DISTINCT r.customer_name
FROM borrower AS r
WHERE NOT EXISTS (
    SELECT 1 FROM depositor AS d
    WHERE d.Customer_name = r.customer_name
)
ORDER BY r.customer_name;
Output
ERROR 1146 (42S02): Table 'lab436t_2.borrower'
doesn't exist
The ZIP has no Borrower relation or customer-to-loan assignments.
Banking Database
Questions Queries and Outputs
Query 3
Find customers who have both an account and a loan at the Bangalore branch.
SELECT DISTINCT d.Customer_name
FROM depositor AS d
JOIN account AS a ON a.Account_No = d.Account_No
JOIN branch AS b ON b.branch_name = a.branch_name
JOIN borrower AS r ON r.customer_name = d.Customer_name
JOIN loan AS l ON l.Loan_No = r.loan_no
              AND l.branch_name = b.branch_name
WHERE LOWER(b.branch_city) IN ('bangalore', 'bengalore', 'bengaluru');
Output
ERROR 1146 (42S02): Table 'lab436t_2.borrower'
doesn't exist
The ZIP has branch-level loan data only. Customer matches require Borrower rows.
Query 4
Find branches whose assets are greater than the assets of every branch located in Bangalore.
The city is recorded as bengalore in the ZIP.
SELECT b.branch_name
FROM branch AS b
WHERE NOT EXISTS (
    SELECT 1 FROM branch AS city_branch
    WHERE LOWER(city_branch.branch_city)
          IN ('bangalore', 'bengalore', 'bengaluru')
      AND city_branch.assets >= b.assets
)
ORDER BY b.branch_name;
Output
+----------------+
| branch_name    |
+----------------+
| Central Branch |
| Colony Branch  |
| Market Branch  |
+----------------+
3 rows in set
Banking Database
Questions Queries and Outputs
Query 5
Delete all accounts at branches in Belgavi.
DELETE FROM depositor
WHERE Account_No IN (
    SELECT a.Account_No FROM account AS a
    JOIN branch AS b ON b.branch_name = a.branch_name
    WHERE LOWER(b.branch_city) = 'belgavi'
);
DELETE FROM account WHERE branch_name IN (
    SELECT branch_name FROM branch WHERE LOWER(branch_city) = 'belgavi'
);
SELECT * FROM account ORDER BY Account_No;
Output
+------------+----------------+----------+
| Account_No | branch_name    | balance  |
+------------+----------------+----------+
|       1001 | Main branch    | 25000.00 |
|       1002 | MG Road Branch | 50000.00 |
|       1004 | Colony Branch  |  8000.00 |
|       1005 | Market Branch  | 20000.00 |
+------------+----------------+----------+
4 rows in set
Query 6
Increase the balance of all remaining accounts by 5%.
This follows the Belgavi account deletion in the ZIP demonstration.
UPDATE account SET balance = balance * 1.05;
SELECT * FROM account ORDER BY Account_No;
Output
+------------+----------------+----------+
| Account_No | branch_name    | balance  |
+------------+----------------+----------+
|       1001 | Main branch    | 26250.00 |
|       1002 | MG Road Branch | 52500.00 |
|       1004 | Colony Branch  |  8400.00 |
|       1005 | Market Branch  | 21000.00 |
+------------+----------------+----------+
4 rows in set
3  Employee Database
Entity Relationship Diagram
Track employees, departments, reporting lines, projects, assignments, and incentives. Employee.manager_id links back to Employee.emp_no.
 
In the seed data, manager_id is NULL for all five employees. All five incentive records are dated in 2025.
Diagram drawn from the employee tables in the SQL lab setup.
Employee Database
Table Creation
CREATE TABLE department (
    dept_no INT PRIMARY KEY,
    dept_name VARCHAR(50),
    location VARCHAR(50)
);
CREATE TABLE employee (
    emp_no INT PRIMARY KEY,
    name VARCHAR(50),
    hire_date DATE,
    Salary DECIMAL(10, 2),
    dept_no INT,
    manager_id INT,
    FOREIGN KEY (dept_no) REFERENCES department(dept_no),
    FOREIGN KEY (manager_id) REFERENCES employee(emp_no)
);
CREATE TABLE project (
    proj_no INT PRIMARY KEY,
    proj_name VARCHAR(50),
    proj_location VARCHAR(50)
);
CREATE TABLE assigned_to (
    emp_no INT,
    proj_no INT,
    role VARCHAR(50),
    PRIMARY KEY (emp_no, proj_no),
    FOREIGN KEY (emp_no) REFERENCES employee(emp_no),
    FOREIGN KEY (proj_no) REFERENCES project(proj_no)
);
CREATE TABLE incentive (
    incentive_id INT PRIMARY KEY,
    emp_no INT,
    incentive_date DATE,
    amount DECIMAL(10, 2),
    FOREIGN KEY (emp_no) REFERENCES employee(emp_no)
);
Employee Database
Sample Data
INSERT INTO department VALUES
    (10, 'IT', 'Bengaluru'),
    (20, 'HR', 'Hyderabad'),
    (30, 'Finance', 'Mysuru'),
    (40, 'Marketing', 'Chennai'),
    (50, 'Sales', 'Bengaluru');
INSERT INTO employee VALUES
    (101, 'Rahul', '2022-01-10', 75000.00, 10, NULL),
    (102, 'Priya', '2022-03-15', 70000.00, 20, NULL),
    (103, 'Arjun', '2023-02-12', 65000.00, 30, NULL),
    (104, 'Sneha', '2023-06-05', 60000.00, 40, NULL),
    (105, 'Kiran', '2024-01-12', 55000.00, 50, NULL);
INSERT INTO project VALUES
    (201, 'Web Dev', 'Bengaluru'),
    (202, 'Payroll', 'Hyderabad'),
    (203, 'Banking App', 'Mysuru'),
    (204, 'Sales Portal', 'Chennai'),
    (205, 'Mobile App', 'Bengaluru');
INSERT INTO assigned_to VALUES
    (101, 201, 'Developer'),
    (102, 202, 'HR Analyst'),
    (103, 203, 'Developer'),
    (104, 204, 'Designer'),
    (105, 205, 'Tester');
INSERT INTO incentive VALUES
    (301, 101, '2025-01-15', 5000.00),
    (302, 102, '2025-02-10', 4000.00),
    (303, 103, '2025-03-05', 3000.00),
    (304, 104, '2025-04-12', 2500.00),
    (305, 105, '2025-05-20', 3500.00);
Verify the seed rows
SELECT 'department' AS table_name, COUNT(*) AS rows_loaded FROM department
UNION ALL
SELECT 'employee' AS table_name, COUNT(*) AS rows_loaded FROM employee
UNION ALL
SELECT 'project' AS table_name, COUNT(*) AS rows_loaded FROM project
UNION ALL
SELECT 'assigned_to' AS table_name, COUNT(*) AS rows_loaded FROM assigned_to
UNION ALL
SELECT 'incentive' AS table_name, COUNT(*) AS rows_loaded FROM incentive;
Output
+-------------+-------------+
| table_name  | rows_loaded |
+-------------+-------------+
| department  |           5 |
| employee    |           5 |
| project     |           5 |
| assigned_to |           5 |
| incentive   |           5 |
+-------------+-------------+
5 rows in set
Employee Database
Questions Queries and Outputs
Query 1
List the names of managers with the maximum number of employees.
WITH manager_counts AS (
    SELECT manager_id, COUNT(*) AS report_count
    FROM employee WHERE manager_id IS NOT NULL
    GROUP BY manager_id
)

SELECT m.name FROM employee AS m
JOIN manager_counts AS c ON c.manager_id = m.emp_no
WHERE c.report_count = (SELECT MAX(report_count) FROM manager_counts);
Output
Empty set (0 rows)
Query 2
Display managers whose salary is more than the average salary of their employees.
SELECT m.emp_no, m.name, m.Salary

FROM employee AS m
JOIN employee AS e ON e.manager_id = m.emp_no
GROUP BY m.emp_no, m.name, m.Salary
HAVING m.Salary > AVG(e.Salary)
ORDER BY m.emp_no;
Output
Empty set (0 rows)
Query 3
Find the name of the second top-level manager of each department.
A second-level manager reports to the department’s top manager and has at least one direct report.
SELECT d.dept_name, e.name AS manager_name
FROM employee AS e
JOIN department AS d ON d.dept_no = e.dept_no
JOIN employee AS top_mgr ON e.manager_id = top_mgr.emp_no
                        AND top_mgr.dept_no = e.dept_no
WHERE top_mgr.manager_id IS NULL
  AND EXISTS (SELECT 1 FROM employee AS r WHERE r.manager_id = e.emp_no);
Output
Empty set (0 rows)
Employee Database
Questions Queries and Outputs
Query 4
Find the employee details for the employee who received the second-highest incentive in January 2019.
WITH january_incentives AS (
    SELECT emp_no, amount, DENSE_RANK() OVER (ORDER BY amount DESC) AS rnk
    FROM incentive
    WHERE incentive_date >= '2019-01-01' AND incentive_date < '2019-02-01'
)
SELECT DISTINCT e.*, j.amount AS incentive_amount
FROM january_incentives AS j JOIN employee AS e ON e.emp_no = j.emp_no
WHERE j.rnk = 2;
Output
Empty set (0 rows)
The supplied incentive rows are dated in 2025.
Query 5
Display employees who work in the same department as their manager.
SELECT e.* FROM employee AS e
JOIN employee AS m ON m.emp_no = e.manager_id AND m.dept_no = e.dept_no
ORDER BY e.emp_no;
Output
Empty set (0 rows)
Query 6
Display employees whose manager has the maximum number of employees.
WITH manager_counts AS (
    SELECT manager_id, COUNT(*) AS report_count
    FROM employee WHERE manager_id IS NOT NULL
    GROUP BY manager_id
)

SELECT e.* FROM employee AS e
JOIN manager_counts AS c ON c.manager_id = e.manager_id
WHERE c.report_count = (SELECT MAX(report_count) FROM manager_counts);
Output
Empty set (0 rows)
Employee Database
Questions Queries and Outputs
Query 7
Display the names of managers whose salary is greater than the average salary of their employees.
SELECT m.name

FROM employee AS m
JOIN employee AS e ON e.manager_id = m.emp_no
GROUP BY m.emp_no, m.name, m.Salary
HAVING m.Salary > AVG(e.Salary)
ORDER BY m.emp_no;
Output
Empty set (0 rows)
Employee Database
Questions Queries and Outputs
Query 8
Display employees whose incentive amount is greater than or equal to at least one other employee salary, as expressed by the supplied query.
SELECT DISTINCT e.name, e.emp_no
FROM employee AS e JOIN incentive AS i ON i.emp_no = e.emp_no
WHERE EXISTS (
    SELECT 1 FROM employee AS other
    WHERE other.emp_no <> e.emp_no AND i.amount >= other.Salary
)
ORDER BY e.emp_no;
Output
Empty set (0 rows)
Salary plus incentive variant from the reference query
SELECT DISTINCT e.name, e.emp_no
FROM employee AS e JOIN incentive AS i ON i.emp_no = e.emp_no
WHERE EXISTS (
    SELECT 1 FROM employee AS other
    WHERE other.emp_no <> e.emp_no AND e.Salary + i.amount >= other.Salary
)
ORDER BY e.emp_no;
Output
+-------+--------+
| name  | emp_no |
+-------+--------+
| Rahul |    101 |
| Priya |    102 |
| Arjun |    103 |
| Sneha |    104 |
+-------+--------+
4 rows in set
The ZIP variant also allows self-comparison, which adds Kiran to the result.
Query 9
Display the details of the employee who received the maximum incentive in January 2019.
WITH january_incentives AS (
    SELECT emp_no, amount, DENSE_RANK() OVER (ORDER BY amount DESC) AS rnk
    FROM incentive
    WHERE incentive_date >= '2019-01-01' AND incentive_date < '2019-02-01'
)
SELECT DISTINCT e.*, j.amount AS incentive_amount
FROM january_incentives AS j JOIN employee AS e ON e.emp_no = j.emp_no
WHERE j.rnk = 1;
Output
Empty set (0 rows)
The supplied incentive rows are dated in 2025.
4  Supplier Database
Entity Relationship Diagram
Track the parts offered by each supplier and the catalog price for each supplier and part pair.
 
Supplier Database
Table Creation and Sample Data
CREATE TABLE supplier (
    supplier_id INT PRIMARY KEY,
    supplier_name VARCHAR(50),
    City Varchar(50)
);
CREATE TABLE part (
    part_id INT Primary KEY,
    part_name varchar(50),
    color varchar(30)
);
CREATE TABLE catalog (
    supplier_id INT,
    Part_id INT,
    Cost decimal(10,2) check (cost>=0),
    PRIMARY KEY (Supplier_id,part_id),
    FOREIGN KEY (supplier_id) REFERENCES supplier(supplier_id),
    Foreign KEY (part_id) REFERENCES part(part_id)
);
INSERT INTO supplier VALUES
    (1,"ABC Supplier","Bengalore"),
    (2,"xyz Supplier","Mysore"),
    (3,"pqr Supplier","bengalore"),
    (4,"bcd Supplier","mangalore"),
    (5,"EFG Supplier","Bengalore");
INSERT INTO part VALUES
    (101,"bolt","red"),
    (102,"nut","blue"),
    (103,"screw","black"),
    (104,"washer","black"),
    (105,"washer","silver");
INSERT INTO catalog VALUES
    (1,101,50),
    (1,102,30),
    (2,101,40),
    (2,103,60),
    (3,102,25),
    (4,105,50),
    (5,104,30);
Table row counts
+------------+-------------+
| table_name | rows_loaded |
+------------+-------------+
| supplier   |           5 |
| part       |           5 |
| catalog    |           7 |
+------------+-------------+
3 rows in set
Supplier Database
Questions Queries and Outputs
Query 1
Find the part names for which at least one supplier exists.
SELECT DISTINCT p.part_name
FROM part AS p JOIN catalog AS c ON c.Part_id = p.part_id
ORDER BY p.part_name;
Output
+-----------+
| part_name |
+-----------+
| bolt      |
| nut       |
| screw     |
| washer    |
+-----------+
4 rows in set
Query 2
Find the names of suppliers who supply every part.
SELECT s.supplier_name FROM supplier AS s
WHERE NOT EXISTS (
    SELECT 1 FROM part AS p WHERE NOT EXISTS (
        SELECT 1 FROM catalog AS c
        WHERE c.Part_id = p.part_id AND c.supplier_id = s.supplier_id
    )
)
ORDER BY s.supplier_id;
Output
Empty set (0 rows)
Supplier Database
Questions Queries and Outputs
Query 3
Find the names of suppliers who supply every red part.
SELECT s.supplier_name FROM supplier AS s
WHERE NOT EXISTS (
    SELECT 1 FROM part AS p WHERE LOWER(p.color) = 'red' AND NOT EXISTS (
        SELECT 1 FROM catalog AS c
        WHERE c.Part_id = p.part_id AND c.supplier_id = s.supplier_id
    )
)
ORDER BY s.supplier_id;
Output
+---------------+
| supplier_name |
+---------------+
| ABC Supplier  |
| xyz Supplier  |
+---------------+
2 rows in set
Query 4
Find the names of parts supplied by Acme Widget Suppliers and by no other supplier.
SELECT DISTINCT p.part_name
FROM part AS p JOIN catalog AS c ON c.Part_id = p.part_id
JOIN supplier AS s ON s.supplier_id = c.supplier_id
WHERE s.supplier_name = 'Acme Widget Suppliers'
  AND NOT EXISTS (
      SELECT 1 FROM catalog AS other
      WHERE other.Part_id = p.part_id
        AND other.supplier_id <> c.supplier_id
  )
ORDER BY p.part_name;
Output
Empty set (0 rows)
Acme Widget Suppliers is absent from the ZIP data.
Supplier Database
Questions Queries and Outputs
Query 5
Find supplier IDs for suppliers who charge more for some part than the average cost of that part across suppliers.
SELECT DISTINCT c.supplier_id
FROM catalog AS c
WHERE c.Cost > (
    SELECT AVG(other.Cost) FROM catalog AS other
    WHERE other.Part_id = c.Part_id
)
ORDER BY c.supplier_id;
Output
+-------------+
| supplier_id |
+-------------+
| 1           |
+-------------+
1 row in set
Query 6
For each part, find the name of the supplier who charges the most for that part.
SELECT p.part_id, p.part_name, s.supplier_name, c.Cost
FROM part AS p JOIN catalog AS c ON c.Part_id = p.part_id
JOIN supplier AS s ON s.supplier_id = c.supplier_id
WHERE c.Cost = (
    SELECT MAX(other.Cost) FROM catalog AS other
    WHERE other.Part_id = p.part_id
)
ORDER BY p.part_id, s.supplier_id;
Output
+---------+-----------+---------------+-------+
| part_id | part_name | supplier_name | Cost  |
+---------+-----------+---------------+-------+
| 101     | bolt      | ABC Supplier  | 50.00 |
| 102     | nut       | ABC Supplier  | 30.00 |
| 103     | screw     | xyz Supplier  | 60.00 |
| 104     | washer    | EFG Supplier  | 30.00 |
| 105     | washer    | bcd Supplier  | 50.00 |
+---------+-----------+---------------+-------+
5 rows in set
NoSQL  Restaurant Database
MongoDB Reference Runs  1 of 7
 
 
NoSQL  Restaurant Database
MongoDB Reference Runs  2 of 7
 
 
NoSQL  Restaurant Database
MongoDB Reference Runs  3 of 7
 
 
NoSQL  Restaurant Database
MongoDB Reference Runs  4 of 7
 
 
NoSQL  Restaurant Database
MongoDB Reference Runs  5 of 7
 
 
NoSQL  Restaurant Database
MongoDB Reference Runs  6 of 7
 
 
NoSQL  Restaurant Database
MongoDB Reference Runs  7 of 7
 
 
NoSQL  Customer Database
MongoDB Reference Runs  1 of 2
 
 
NoSQL  Customer Database
MongoDB Reference Runs  2 of 2
 
NoSQL  Student Database
MongoDB Reference Runs  1 of 3
 
 
NoSQL  Student Database
MongoDB Reference Runs  2 of 3
 
 
NoSQL  Student Database
MongoDB Reference Runs  3 of 3
 
NoSQL  Employee Database
MongoDB Reference Runs  1 of 3
 
 
NoSQL  Employee Database
MongoDB Reference Runs  2 of 3
 
 
NoSQL  Employee Database
MongoDB Reference Runs  3 of 3
 
