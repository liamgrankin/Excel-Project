# Excel-Project
## Cleaning up the data
The first thing we can do is remove duplicates:

<img width="440" height="278" alt="image" src="https://github.com/user-attachments/assets/ae81c306-1cf0-49b4-8007-66bc3c7be6dd" />

<img width="706" height="117" alt="image" src="https://github.com/user-attachments/assets/f08d1e06-c754-4c05-a4e8-04dea35f3558" />

We can then help clarify some of the data using the "Find and Replace" function to replace "M" with "Married", "S" with single in the Marital Status column

<img width="464" height="253" alt="image" src="https://github.com/user-attachments/assets/ec2a4c74-c524-4f5d-8ab2-8f60ea6ebc3d" />

I also cleaned up the <code>Income</code> column to have different format

In the age column, we can see that there are values for a variety of ages, which may make it difficult when creating graphical representaiton. To simplify, I can translate the 
ages into brackets, making it easier to populate later.

<img width="401" height="394" alt="image" src="https://github.com/user-attachments/assets/7794e3af-04c6-4f0b-9f33-9970776987ff" />

Using the following function we can create a separate column dividing the values into brackets:
````
=IF(L2>=55, "Older Adult",IF(L2>=31,"Middle Age",IF(L2<31,"Adolescent","Invalid")))
````
<img width="151" height="283" alt="image" src="https://github.com/user-attachments/assets/6f0e4544-b73c-47af-a1a3-5f8618bbd33e" />

#### Creating Pivot Tables

To relay the information for our dashboard, I created a pivot table.
For the first table, I wanted to look at the average income for people who either did or did not purchase a bike. I then divided the values into gender to further explore the data:

<img width="415" height="104" alt="image" src="https://github.com/user-attachments/assets/1f44b31b-ab27-4ab1-b9f9-3f7a1475354e" />

One of the biggest determining factors for whether a person bought a bike would likely be their commuting distance. To explore this I created another pivot table that examined the relationship between commuting distance and whether they purchased a bicycle.

This is the resulting table:

<img width="385" height="160" alt="image" src="https://github.com/user-attachments/assets/157a7f72-5621-4fd7-bea1-b33b05850b12" />

When shown as a line graph, we can clearly see a strong relationship between the values:

<img width="491" height="303" alt="image" src="https://github.com/user-attachments/assets/0a48d9ca-ae54-4323-8537-bfe5be5d81b0" />

In the final pivot table I examined the relationship between <code>Age Group</code> and whether they purchased a bike:

<img width="386" height="203" alt="image" src="https://github.com/user-attachments/assets/35016d6e-99c9-49d5-ad16-bd3b1f7ac895" />
<img width="752" height="452" alt="image" src="https://github.com/user-attachments/assets/5727ac5f-5569-453a-b714-f81b5a872fcc" />

#### Completed Dashboard
Here is the completed dashboard with the ability to filter by Gender, Region, and Education Level

<img width="880" height="638" alt="image" src="https://github.com/user-attachments/assets/62b229da-b2b0-4c2a-ac9f-e4519f218f00" />
