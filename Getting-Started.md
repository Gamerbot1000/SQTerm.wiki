## 1. Startup Screen

Upon launching SQTerm, you'll be greeted with a startup screen that resembles the following screenshot:

<img src="https://github.com/user-attachments/assets/54f58e07-7563-4c06-9f28-36fa131437aa" alt="SQTerm Startup Screen" width="800">

This screen displays the contents of your `databases` folder and allows you to select or create a `.db` file.

If this is your first time running SQTerm, the list will likely be empty—unless you've manually added files to the `databases` folder in advance. To create a new database, simply enter the desired file name (make sure not to include the `.db` extension when typing the name) at `Enter .db file name:`, and press Enter. SQTerm will automatically generate a new `.db` file with that name. If there is an existing file in the list (either added manually or maybe included by default) you can select it by typing its name (again, excluding the `.db` extension) when prompted. This works the same way as creating a new file, but instead opens the selected database.

---

## 2. Main Interface and Basic Usage

After selecting or creating a database, SQTerm enters its main interface. From here, you can begin interacting with your database.

<img src="https://github.com/user-attachments/assets/20750882-513a-438c-ae7a-7b7ad596dd05" alt="SQTerm Main Interface" width="800">

You can:
- Enter built-in commands (like `VISUALEDIT`, `EXPORTCSV`, or `DBSTATS`)
- Or write standard SQL queries directly (like `SELECT * FROM table_name;`)

Firstly, it is recommended to get familiar with the built-in commands as they vastly improve the experience of editing your database. You can view all built-in commands by typing the `HELP` command.


<img src="https://github.com/user-attachments/assets/83d90136-1d1d-4277-8367-1b2a60a926f3" alt="SQTerm HELP Command Output (1.2.2)" width="800">

In the screenshot above you can see the output of the `HELP` command and the available commands (as of the 1.2.2 version)

To create a new table you can use a command like this one:

`CREATE TABLE table_name(column_name1 DATA_TYPE, column_name2 DATA_TYPE);`

After you have created a new table you can input data into it by typing SQL commands or alternatively, you can use the `VISUALEDIT` command to edit your table in a Text User Interface (TUI).