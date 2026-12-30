# Operating Systems Lab – Experiment 1.2

## Miscellaneous Linux Commands, File Redirection and Pipes

### Student Details
- **Name:** Mohammed Sohail Ahmed
- **Roll Number:** 25MVCSER0410
- **Year & Semester:** II-II
- **Section:** CSE-B
- **Subject:** Operating Systems

---

## Aim
To use miscellaneous Linux commands such as `date`, `cal`, `who`, `whoami`, `echo`, `clear`, `history`, `wc`, `sort`, `grep`, and `find`, and redirect their output to files using `>`, `>>`, and pipes.

## Commands Performed

| Command | Description |
|---|---|
| `date` | Displays the current date and time. |
| `cal` | Displays the calendar. |
| `who` | Displays logged-in users. |
| `whoami` | Displays the current username. |
| `echo` | Displays text on the terminal. |
| `clear` | Clears the terminal screen. |
| `history` | Displays previously executed commands. |
| `wc` | Counts lines, words, and characters. |
| `sort` | Sorts file contents alphabetically. |
| `grep` | Searches for specific text patterns. |
| `find` | Searches for files and directories. |

## File Redirection

- `>` – Redirects output to a file (overwrites existing content).
- `>>` – Appends output to an existing file.
- `|` – Sends the output of one command as input to another command.

## Sample Files Created

1. `file1.txt` – Contains Linux welcome messages.
2. `fruits.txt` – Contains a list of fruit names.
3. `students.txt` – Contains student names and departments.
4. `output.txt` – Stores redirected command outputs.
5. `cse_students.txt` – Stores filtered student records.

## Important Commands Executed

```bash
wc file1.txt
wc -l file1.txt
wc -w file1.txt
wc -c file1.txt

sort fruits.txt
sort -r fruits.txt
sort -u fruits.txt

grep "CSE" students.txt
grep -n "CSE" students.txt
grep -c "CSE" students.txt
grep -v "CSE" students.txt

find . -name "*.txt"
find . -type f
find . -type d

date > output.txt
whoami >> output.txt
pwd >> output.txt

cat fruits.txt | sort
cat students.txt | grep "CSE"
grep "CSE" students.txt | wc -l

cat fruits.txt | sort -u | head -n 3
cat students.txt | grep "CSE" > cse_students.txt
cat students.txt | grep "AIML" >> cse_students.txt
```

## Output
All the Linux commands were executed successfully. The output screenshots demonstrate word counting, sorting, searching, finding files, output redirection, and piping operations.

## Result
Successfully executed and understood miscellaneous Linux commands, file redirection operators (`>`, `>>`), and pipes (`|`) in the Linux operating system.

---

**Repository:** operating-system-lab_1-2-

**Student Name:** Mohammed Sohail Ahmed

**Roll Number:** 25MVCSER0410
