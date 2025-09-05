# 📖 About the Project

This project is focused on working with a MySQL database of actors and movies.  
Using Python, we connect to the MySQL server, run SQL queries, and retrieve information such as:

- Lists of actors  
- Movies they played in  
- Grouped or filtered results (e.g., most frequent actors in movies)  

The results are then loaded into a Pandas DataFrame for easier analysis and can be visualized using Matplotlib.  
This setup is helpful for learning how to combine SQL + Python to perform data analysis on real-world datasets such as film and actor records.

---

### 📦 Requirements

Install the following packages before running the notebook:

```bash
pip install mysql-connector-python
pip install sqlalchemy
pip install cryptography
pip install pandas
```


### 🚀 Usage
- Import the required libraries:
- Create a connection to MySQL:

```
connection = mysql.connector.connect(
    host="localhost",
    port=3306,
    user="root",
    password="YOUR_PASSWORD",
    database="mysql"
)
```

####  📌 Notes
Update user, password, and database with your own MySQL settings.
This setup is intended for use in Jupyter Notebook for testing and analysis.
