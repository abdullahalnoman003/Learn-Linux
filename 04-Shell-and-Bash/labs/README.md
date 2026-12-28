# 🏗️ Module 04 Labs — Bash Scripting

Welcome to the official lab set that started this repository! Every lab below has:

- **Problem** — what to build
- **Example** — what it should look like when running
- **Hints** — a gentle nudge if you're stuck
- **Solution** — collapsible so you can try first!

> 💡 **How to practice:** create `~/linux-practice/lab04/`, save each script there (e.g. `lab-01.sh`),
> make it executable with `chmod +x lab-01.sh`, and run it with `./lab-01.sh`.
>
> 🛟 **New to scripting?** Read [Module 04 — Shell & Bash Scripting](../README.md) first.

## 📋 Lab list

| Lab | Problem | Difficulty | Solution file |
|-----|---------|:----------:|---------------|
| [01](lab-01-sum.md) | Sum of numbers from 1 to N | ⭐ | [lab-01-sum.sh](answers/lab-01-sum.sh) |
| [02](lab-02-average.md) | Average of N integers | ⭐ | [lab-02-average.sh](answers/lab-02-average.sh) |
| [03](lab-03-leap-year.md) | Check if year(s) are leap years | ⭐⭐ | [lab-03-leap-year.sh](answers/lab-03-leap-year.sh) |
| [04](lab-04-name-id.md) | Read and print a name & ID | ⭐ | [lab-04-name-id.sh](answers/lab-04-name-id.sh) |
| [05](lab-05-float-average.md) | Average of floating-point numbers | ⭐⭐ | [lab-05-float-average.sh](answers/lab-05-float-average.sh) |
| [06](lab-06-array-index.md) | Access specific array indexes | ⭐ | [lab-06-array-index.sh](answers/lab-06-array-index.sh) |
| [07](lab-07-grades.md) | Grading based on percentage | ⭐⭐ | [lab-07-grades.sh](answers/lab-07-grades.sh) |
| [08](lab-08-odd-numbers.md) | Print odd numbers, skipping 13 | ⭐⭐ | [lab-08-odd-numbers.sh](answers/lab-08-odd-numbers.sh) |
| [09](lab-09-triangle.md) | Triangle validity check | ⭐⭐ | [lab-09-triangle.sh](answers/lab-09-triangle.sh) |
| [10](lab-10-largest.md) | Largest of three numbers | ⭐⭐ | [lab-10-largest.sh](answers/lab-10-largest.sh) |

---

## ⭐ Bonus mini-labs (extra practice)

### Bonus A — Greeting robot (⭐)

Write a script `greet.sh` that asks for a name and prints `Hello, <name>! Welcome to Linux.`

<details><summary>Show solution</summary>

```bash
#!/bin/bash
read -p "What is your name? " name
echo "Hello, $name! Welcome to Linux."
```

Run it: `chmod +x greet.sh && ./greet.sh`

</details>

---

### Bonus B — Countdown timer (⭐⭐)

Write a script `countdown.sh` that reads a number `n` and prints `n n-1 ... 1 Blast off!` using a
`while` loop.

<details><summary>Show solution</summary>

```bash
#!/bin/bash
read -p "Start from: " n
while [ "$n" -gt 0 ]; do
    echo "$n"
    n=$((n - 1))
done
echo "Blast off!"
```

</details>

---

### Bonus C — Safe file checker (⭐⭐)

Write a script `check.sh` that takes a filename as `$1` and prints whether it exists, is a file, or
is a directory. If no argument is given, print a usage message and exit with code `1`.

<details><summary>Show solution</summary>

```bash
#!/bin/bash
if [ -z "$1" ]; then
    echo "Usage: $0 <filename>" >&2
    exit 1
fi

if [ -d "$1" ]; then
    echo "$1 is a directory"
elif [ -f "$1" ]; then
    echo "$1 is a file"
else
    echo "$1 does not exist"
fi
```

Test it: `./check.sh /etc`, `./check.sh /etc/hosts`, `./check.sh nope`.

</details>

---

🎉 **Done with these?** Continue with [Module 05 — Processes & Systemd](../../05-Processes-Systemd/README.md).
