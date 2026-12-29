# 🧪 Module 06 Labs — Text Processing

These labs match [Module 06 — Text Processing](../README.md). We'll create tiny sample files and run
`grep`, `sed`, `awk`, and pipelines on them — no system files needed.

```bash
mkdir -p ~/linux-practice/lab06
cd ~/linux-practice/lab06

cat > fruits.txt <<'EOF'
apple 5 red
banana 2 yellow
cherry 9 red
date 4 brown
elderberry 7 purple
EOF

cat > events.log <<'EOF'
2026-01-01 INFO start
2026-01-01 ERROR disk full
2026-01-02 INFO ok
2026-01-03 ERROR timeout
2026-01-04 warning low memory
EOF

cat > visits.log <<'EOF'
10.0.0.1 GET /index.html
10.0.0.2 GET /about
10.0.0.1 GET /index.html
10.0.0.3 GET /contact
10.0.0.1 GET /about
EOF
```

| Lab | What you practice | Difficulty |
|-----|-------------------|:----------:|
| [01 — Grep basics](#lab-01--grep-basics) | `grep` flags | ⭐ |
| [02 — Regex detective](#lab-02--regex-detective) | regex patterns | ⭐⭐ |
| [03 — Sed surgery](#lab-03--sed-surgery) | `sed` replace/delete | ⭐⭐ |
| [04 — Awk columns](#lab-04--awk-columns) | fields & math | ⭐⭐ |
| [05 — Pipeline party](#lab-05--pipeline-party) | `sort`, `uniq`, `cut`, `tr` | ⭐⭐ |

---

## Lab 01 — Grep basics

**Goal:** Answer questions about `fruits.txt` using `grep`.

**Steps:**

1. Find lines containing `red`: `grep red fruits.txt`.
2. Ignore case and search for `RED`: `grep -i red fruits.txt`.
3. Count matching lines: `grep -c red fruits.txt` (answer: 2).
4. Show line numbers: `grep -n banana fruits.txt`.
5. Show lines that do **not** contain `red`: `grep -v red fruits.txt`.

<details><summary>Show solution</summary>

```bash
grep red fruits.txt
grep -i red fruits.txt
grep -c red fruits.txt
grep -n banana fruits.txt
grep -v red fruits.txt
```

</details>

**Check yourself:** `grep -c red fruits.txt` printed `2`. ✅

---

## Lab 02 — Regex detective

**Goal:** Use regular expressions on `events.log`.

**Steps:**

1. Find all `ERROR` lines: `grep ERROR events.log`.
2. Find lines with `ERROR` **or** `warning`: `grep -E 'ERROR|warning' events.log`.
3. Find lines that start with a date `2026`: `grep '^2026' events.log`.
4. Find lines that end with `ok`: `grep 'ok$' events.log`.
5. Find lines containing two digits in a row: `grep -E '[0-9]{2}' events.log | head -3`.

**Hint:** With `-E`, curly braces work without backslashes; `^` = start, `$` = end, `|` = OR.

<details><summary>Show solution</summary>

```bash
grep ERROR events.log
grep -E 'ERROR|warning' events.log
grep '^2026' events.log
grep 'ok$' events.log
grep -E '[0-9]{2}' events.log | head -3
```

</details>

**Check yourself:** Step 2 printed both the ERROR lines and the warning line. ✅

---

## Lab 03 — Sed surgery

**Goal:** Change text on the fly and safely edit a copy.

**Steps:**

1. Replace the first `red` on each line with `RED` (printed only):
   `sed 's/red/RED/' fruits.txt`
2. Replace all occurrences: `sed 's/red/RED/g' fruits.txt` (same for this file, but note the `g`).
3. Print only lines 2–3: `sed -n '2,3p' fruits.txt`.
4. Print the file with the word `yellow` deleted (actually, delete lines containing yellow): `sed '/yellow/d' fruits.txt`.
5. Make a copy and edit it **in place** with a backup:
   `cp fruits.txt fruits2.txt`
   `sed -i.bak 's/date/medjool-date/' fruits2.txt`
   Then check `cat fruits2.txt` and confirm the backup exists: `ls fruits2.txt*`.

**Hint:** Without `-i`, `sed` never changes the file — it only prints the result.

<details><summary>Show solution</summary>

```bash
sed 's/red/RED/' fruits.txt
sed 's/red/RED/g' fruits.txt
sed -n '2,3p' fruits.txt
sed '/yellow/d' fruits.txt
cp fruits.txt fruits2.txt
sed -i.bak 's/date/medjool-date/' fruits2.txt
cat fruits2.txt
ls fruits2.txt*
```

</details>

**Check yourself:** Original `fruits.txt` still says `date`; `fruits2.txt` says `medjool-date`; `.bak` exists. ✅

---

## Lab 04 — Awk columns

**Goal:** Treat `fruits.txt` like a little table: name | number | color.

**Steps:**

1. Print the first column: `awk '{print $1}' fruits.txt`.
2. Print name and color: `awk '{print $1, $3}' fruits.txt`.
3. Print names whose number is greater than 5: `awk '$2 > 5 {print $1}' fruits.txt`.
4. Sum the numbers: `awk '{sum += $2} END {print sum}' fruits.txt` (answer: 27).
5. Print the first field of `/etc/passwd` (colon-separated): `awk -F: '{print $1}' /etc/passwd | head -5`.

**Hint:** `$1` is column 1, `$2` column 2... `NR` is the line number, `NF` the number of columns.

<details><summary>Show solution</summary>

```bash
awk '{print $1}' fruits.txt
awk '{print $1, $3}' fruits.txt
awk '$2 > 5 {print $1}' fruits.txt
awk '{sum += $2} END {print sum}' fruits.txt
awk -F: '{print $1}' /etc/passwd | head -5
```

</details>

**Check yourself:** The sum was `27`, and `$2 > 5` printed `cherry`, `elderberry`. ✅

---

## Lab 05 — Pipeline party

**Goal:** Use small tools connected by `|` to answer questions.

**Steps:**

1. Sort the fruit names alphabetically: `cut -d' ' -f1 fruits.txt | sort`.
2. Count how many times each color appears: `awk '{print $3}' fruits.txt | sort | uniq -c`.
3. Count each visitor IP in `visits.log` and sort most-frequent first:
   `awk '{print $1}' visits.log | sort | uniq -c | sort -rn`
4. Convert fruit names to UPPERCASE: `cut -d' ' -f1 fruits.txt | tr 'a-z' 'A-Z'`.
5. Count lines, words, and characters in `events.log`: `wc events.log`.

**Hint:** `sort` must come before `uniq -c` — `uniq` only counts *neighboring* duplicates.

<details><summary>Show solution</summary>

```bash
cut -d' ' -f1 fruits.txt | sort
awk '{print $3}' fruits.txt | sort | uniq -c
awk '{print $1}' visits.log | sort | uniq -c | sort -rn
cut -d' ' -f1 fruits.txt | tr 'a-z' 'A-Z'
wc events.log
```

**Expected visitor counts:**

```text
3 10.0.0.1
1 10.0.0.2
1 10.0.0.3
```

</details>

**Check yourself:** `10.0.0.1` appeared 3 times and came first. ✅

---

🎉 **Great job!** Continue with [Module 07 — Networking](../../07-Networking/README.md).
