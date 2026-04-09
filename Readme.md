# PlatinumRx Data Analyst Assignment

## 📁 Repository Structure

```
PlatinumRx_Assignment/
├── SQL/
│   ├── 01_Hotel_Schema_Setup.sql    # Hotel tables + sample data
│   ├── 02_Hotel_Queries.sql         # Part A – Questions 1-5
│   ├── 03_Clinic_Schema_Setup.sql   # Clinic tables + sample data
│   └── 04_Clinic_Queries.sql        # Part B – Questions 1-5
├── Spreadsheets/
│   └── Ticket_Analysis.xlsx         # 3-sheet workbook (ticket, feedbacks, Q2_Analysis)
├── Python/
│   ├── 01_Time_Converter.py         # Minutes → "X hrs Y minutes"
│   └── 02_Remove_Duplicates.py      # Remove duplicate chars from string
└── README.md
```

---

## Phase 1 – SQL

### Hotel System (Part A)

| Q | Question | Approach |
|---|----------|----------|
| 1 | Last booked room | `MAX(check_in_date)` with JOIN on users & rooms |
| 2 | November 2021 billing detail | JOIN bookings → booking_commercials → items; `quantity × rate` |
| 3 | Bills exceeding ₹1000 | `GROUP BY booking_id` + `HAVING SUM(...) > 1000` |
| 4 | Most / least ordered item per month | CTE + `RANK()` window function partitioned by month |
| 5 | 2nd highest bill | CTE + `DENSE_RANK()` on total bill descending |

**Setup:** Run `01_Hotel_Schema_Setup.sql` first, then `02_Hotel_Queries.sql`.  
**Compatible with:** MySQL 8+ (uses `DATE_FORMAT`, window functions).

### Clinic System (Part B)

| Q | Question | Approach |
|---|----------|----------|
| 1 | Revenue by sales channel | `GROUP BY sales_channel` + `SUM(amount)` |
| 2 | Top doctor by revenue | JOIN clinic_sales → doctors, `GROUP BY doctor_id` |
| 3 | Monthly Profit / Loss | Two CTEs (monthly_revenue, monthly_expenses) joined by month |
| 4 | Repeat patients | `GROUP BY patient_id` + `HAVING COUNT > 1` |
| 5 | Month with highest revenue | `DENSE_RANK()` over `SUM(amount)` per month |

**Setup:** Run `03_Clinic_Schema_Setup.sql` first, then `04_Clinic_Queries.sql`.

---

## Phase 2 – Spreadsheets (`Ticket_Analysis.xlsx`)

### Sheets

**ticket** – Raw ticket data (15 rows): ticket_id, outlet_id, outlet_name, type, cms_id, created_at, closed_at, status.

**feedbacks** – Feedback data (10 rows) with two solved questions:

- **Q1 – `ticket_created_at` (col H):** Uses `VLOOKUP` on `cms_id` to pull `created_at` from the `ticket` sheet.
  ```
  =IFERROR(VLOOKUP(B2, ticket!E:F, 2, FALSE), "")
  ```

- **Q2 – `same_day` (col I):** Compares `INT(feedback_date)` vs `INT(ticket_created_at)` → `"Yes"` / `"No"`.
- **Q2 – `same_hour` (col J):** Extracts the hour portion (HH) from both timestamps and compares → `"Yes"` / `"No"`.

**Q2_Analysis** – Summary table using `COUNTIFS` to count same-day and same-hour closures per outlet.

---

## Phase 3 – Python

### `01_Time_Converter.py`
```
Input : 130
Output: "2 hrs 10 minutes"

Logic:
  hours   = total_minutes // 60   # integer division
  minutes = total_minutes %  60   # modulo (remainder)
```
Handles edge cases: negative input raises `ValueError`; non-integer raises `TypeError`.

### `02_Remove_Duplicates.py`
```
Input : "programming"
Output: "progamin"

Logic:
  result = ""
  for char in input:
      if char not in result:
          result += char
```
Preserves original character order. Handles empty strings and all-duplicate strings.

---

## Assumptions

- SQL scripts target **MySQL 8+**. For PostgreSQL, replace `DATE_FORMAT(date, '%Y-%m')` with `TO_CHAR(date, 'YYYY-MM')`.
- All monetary amounts are in **Indian Rupees (₹)**.
- Sample data is illustrative; queries are generic enough to work on real datasets of the same schema.
- Excel formulas treat timestamp strings (e.g., `"2024-01-15 09:10:00"`) stored as text; `LEFT(...,10)` extracts the date part and `MID(...,12,2)` extracts the hour.