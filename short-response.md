# Short Response: Schema Design and Normalization

Answer each question below. Write in complete sentences (3–5 per answer).

---

## Question 1

The table below stores data for a library's checkout system. Identify every normalization rule it violates and describe how you would fix the schema. You do not need to write SQL — describe the tables you would create and why.

| checkout_id | patron_id | patron_name | patron_email     | book_id | book_title                | author_name       | genres                   |
| ----------- | --------- | ----------- | ---------------- | ------- | ------------------------- | ----------------- | ------------------------ |
| 1           | 10        | Maya Patel  | maya@email.com   | 201     | The Left Hand of Darkness | Ursula K. Le Guin | Science Fiction, Fantasy |
| 2           | 11        | Jordan Kim  | jordan@email.com | 202     | Beloved                   | Toni Morrison     | Fiction, Historical      |
| 3           | 10        | Maya Patel  | maya@email.com   | 202     | Beloved                   | Toni Morrison     | Fiction, Historical      |
| 4           | 12        | Sam Torres  | sam@email.com    | 201     | The Left Hand of Darkness | Ursula K. Le Guin | Science Fiction, Fantasy |

**Your answer:**
The normalization rules this table violates are the rules of **atomic values and primary key dependency**. The `genres` column is not atomic because it contains a **comma-separated list**, and primary key dependency is violated by **repeated patron and book data** across rows that are not dependent on the primary key. I would fix this schema by **creating tables for checkout, patron, genre and book**. The **patron** table would store patron id, name and email values; book id, title, and author would go into the **book** table; the **genre** table would store each genre in an individual row with its respective id; and finally the **checkout** table would act as an **association table** between the patron and book tables. Books and patrons have a **many-to-many relationship**, as one patron can checkout many books and one book can pertain to many patrons as shown in the table.

---

## Question 2

Explain the difference between one-to-many relationships and many-to-many relationships by providing a real world example of each. Then describe how each is represented in a relational database. Use the term "association/bridge" table in your response.

**Your answer:**
The difference between one-to-many relationships and many-to-many relationships is **based on how tables relate to each other**. For example, for a classroom management system, a one-to-many relationship would look like the relationship between **courses and teachers**, while a many-to-many relationship would look like the relationship between **courses and students**. One course can only have one teacher assigned to teach it, but one teacher can have many courses to teach throughout their day. This is what a **one-to-many relationship** looks like, a teacher can be referenced by many courses but each course wouldn't reference more than one teacher. On the other hand, the relationship between courses and students is many-to-many, since one course can have many students enrolled while at the same time one student can be enrolled in many courses. A **many-to-many relationship** means that both students and courses can reference each other multiple times and need to have their values connected through an **association/bridge table**.

---

## Question 3

What is referential integrity? How does PostgreSQL enforce it, and why does this enforcement determine the order in which you must create — and drop — tables?

**Your answer:**
Referential integrity is when a table **cannot reference data that does not exist** in another table. In other words, there must be an order to which tables are created and dropped, since a table cannot **reference a non-existent** table and **cannot be dropped if it is still being referenced**. PostgreSQL enforces this by **rejecting** any inserts into a table that references another table that does not exist and by **preventing deletion** of referenced rows. This is why when creating tables, they must be created from **least-dependent to most-dependent** and when dropping tables the reverse is true.

---

## Question 4

Why does an association table need a `UNIQUE (col1, col2)` constraint on its two foreign key columns? What specific problem does this prevent, and why wouldn't making each column individually `UNIQUE` solve it?

**Your answer:**
An association table needs a `UNIQUE` constraint on the combination of foreign keys to **enforce non-repetitive data**. It is important to use `UNIQUE (col1, col2)` because the constraint is needed on the **combination of foreign keys**, not on each one individually. For example, for a music library database system, if there were 3 data entries for playlists and 3 data entries for songs, placing a `UNIQUE` constraint on each one of these would only have each playlist connect to only 1 song and **not to multiple songs**; likewise each song would **only pertain to 1 playlist**. The appropriate structure should be a **combination of unique data ids**, which would look like `1, 1`, `1, 2`, `2, 1`, `2, 2` and so on.
