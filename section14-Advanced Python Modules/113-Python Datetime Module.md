# 113-Python Datetime Module

## **1. Importing `datetime` Module**

```python
import datetime
from datetime import datetime, date, time, timedelta
```

---

## **2. Time Object**

* Represents **hours, minutes, seconds, microseconds**.
* Does **not include date**.

```python
t = datetime.time(14, 30, 45)  # 2:30:45 PM
print(t)           # 14:30:45
print(t.hour)      # 14
print(t.minute)    # 30
print(t.second)    # 45
```

---

## **3. Date Object**

* Represents **year, month, day**.
* Useful for **current date and manipulation**.

```python
d = datetime.date(2025, 9, 14)
print(d)          # 2025-09-14
print(d.year)     # 2025
print(d.month)    # 9
print(d.day)      # 14

# Current date
today = datetime.date.today()
print(today)      # 2025-09-14
print(today.ctime())  # Sun Sep 14 00:00:00 2025
```

---

## **4. Datetime Object**

* Combines **date and time** in a single object.

```python
now = datetime.now()  # Current date and time
print(now)            # 2025-09-14 19:30:00.123456
print(now.year)       # 2025
print(now.month)      # 9
print(now.day)        # 14
print(now.hour)       # 19
print(now.minute)     # 30
print(now.second)     # 0
print(now.microsecond)# 123456

# Replace parts of datetime
new_dt = now.replace(year=2047)
print(new_dt)         # 2047-09-14 19:30:00.123456
```

---

## **5. `timedelta` Object**

* Represents **difference between two datetime objects**.
* Can also be used for **date/time arithmetic**.

```python
delta = timedelta(days=5, hours=3, minutes=30)
print(delta)  # 5 days, 3:30:00

# Adding timedelta to datetime
future = now + delta
print(future)  # 2025-09-19 23:00:00.123456

# Subtracting datetime objects
dt1 = datetime(2025, 9, 14)
dt2 = datetime(2025, 9, 10)
diff = dt1 - dt2
print(diff)    # 4 days, 0:00:00
print(diff.days) # 4
```

---

## **6. Common Operations**

1. **Current date and time**

```python
now = datetime.now()
today_date = date.today()
```

2. **Convert datetime to string**

```python
dt_str = now.strftime("%Y-%m-%d %H:%M:%S")
print(dt_str)  # '2025-09-14 19:30:00'
```

3. **Convert string to datetime**

```python
dt_obj = datetime.strptime("2025-12-25 14:30", "%Y-%m-%d %H:%M")
print(dt_obj)  # 2025-12-25 14:30:00
```

4. **Date difference**

```python
diff = datetime(2025,12,25) - datetime.today()
print(diff.days)  # Days until 25th Dec 2025
```

---

## **7. Summary Table**

| Object      | Represents                        | Example                     |
| ----------- | --------------------------------- | --------------------------- |
| `time`      | Hour, minute, second, microsecond | time(14,30,45)              |
| `date`      | Year, month, day                  | date(2025,9,14)             |
| `datetime`  | Date + Time                       | datetime(2025,9,14,19,30,0) |
| `timedelta` | Difference or duration            | timedelta(days=5, hours=3)  |

**Key Methods:**

* `datetime.now()`, `date.today()`, `replace()`, `strftime()`, `strptime()`
* Arithmetic: `datetime1 - datetime2`, `datetime + timedelta`

---