# Ex04 Time Table
# Date:06-12-2026
# AIM
To write a html webpage page to display your slot timetable.

# ALGORITHM
## STEP 1
Create a Django-admin Interface.

## STEP 2
Create a static folder and inert HTML code.

## STEP 3
Create a simple table using `<table>` tag in html.

## STEP 4
Add header row using `<th>` tag.

## STEP 5
Add your timetable using `<td>` tag.

## STEP 6
Execute the program using runserver command.

# PROGRAM
~~~

<!DOCTYPE html>
<html>
<head>
    <title>Slot Time Table</title>
</head>
<style>
body {
    background: #f2f2f2;
    font-family: "Times New Roman";
    margin: 0;
    padding: 12px;
}


.page {
    max-width: 900px;
    margin: auto;
    background: white;
    padding: 20px;
}


h1 {
    text-align: center;
    font-size: 22px;
}


table {
    width: 100%;
    border-collapse: collapse;
    text-align: center;
}


th {
    background: #ffff33;
    border: 2px solid #555;
    padding: 12px;
}


td {
    background: #00e5ee;
    border: 2px solid #2f6f78;
    padding: 12px;
}
</style>
<body>

<!-- Saveetha College Logo -->

<div align="center">
    <img src="./logo.png"
         width="750"
         height="110"
         alt="Saveetha Engineering College Logo">
</div>

    <h1>SLOT TIME TABLE - SUNDAR K</h1>


<div class="page">
<div class="wrap">
<table class="slot">


<tr>
<th>Day/Time</th>
<th>Monday</th>
<th>Tuesday</th>
<th>Wednesday</th>
<th>Thursday</th>
<th>Friday</th>
<th>Saturday</th>
<th>Sunday</th>
</tr>


<tr>
<td class="time">8:00–9:30 AM</td>
<td>FREE SLOT</td>
<td>OS</td>
<td>OS</td>
<td>OS</td>
<td>OS</td>
<td>FWAD</td>
<td class="holiday" rowspan="7"><div>HOLIDAY</div></td>
</tr>


<tr>
<td class="time">9:44–11:14 AM</td>
<td>FWAD</td>
<td>FWAD</td>
<td>CN</td>
<td>CN</td>
<td>CN</td>
<td>MENTOR MEET</td>
</tr>


<tr>
<td class="time">11:14 AM–12:44 PM</td>
<td>MENTOR MEET</td>
<td>-</td>
<td>MENTOR MEET</td>
<td>MENTOR MEET</td>
<td>FWAD</td>
<td>-</td>
</tr>


<tr>
<td class="time">12:44–1:15 PM</td>
<td colspan="6" class="lunch">L U N C H</td>
</tr>


<tr>
<td class="time">1:15–2:44 PM</td>
<td>CN</td>
<td>FWAD</td>
<td>-</td>
<td>FWAD</td>
<td>FWAD</td>
<td>-</td>
</tr>


<tr>
<td class="time">2:44–3:00 PM</td>
<td>FWAD</td>
<td>CN</td>
<td>CN</td>
<td>CN</td>
<td>-</td>
<td>FWAD</td>
</tr>


<tr>
<td class="time">3:00–4:30 PM</td>
<td>-</td>
<td>FWAD</td>
<td>FWAD</td>
<td>-</td>
<td>FWAD</td>
<td>-</td>
</tr>


</table>
</div>
</div>
<h2>SUBJECT DETAILS</h2>


<table>
    <tr>
        <th>S.No.</th>
        <th>Subject Code</th>
        <th>Subject Name</th>
    </tr>


    <tr>
        <td>1</td>
        <td>19CS405</td>
        <td>OPERATING SYSTEM</td>
    </tr>


    <tr>
        <td>2</td>
        <td>19CS406</td>
        <td>COMPUTER NETWORKS</td>
    </tr>


    <tr>
        <td>3</td>
        <td>19AI414</td>
        <td>FUNDAMENTALS OF WEB APPLICATION</td>
    </tr>
</table>


</body>
</html>


~~~
# OUTPUT
![alt text](<Screenshot 2026-12-07 104928.png>)


# RESULT
The program for creating slot timetable using basic HTML tags is executed successfully.
