# Chapter 2: Introduction to the Relational Model - Sections 2.1-2.5

## 2.1 Structure of Relational Databases

### Basic Concepts
- **Relational database**: Collection of tables with unique names
- **Table**: Column headers (attributes) + rows (records)
- Each row = one entity's information

### Terminology
- **Relation** = table
- **Tuple** = row
- **Attribute** = column
- **Relation instance** = set of rows at given time

### Key Properties
- **Order irrelevant**: Relations are sets
- **Domain**: Permitted values for each attribute
- **Atomic domains**: Elements must be indivisible
- **Null values**: Indicates "unknown" or "does not exist"

---

## 2.2 Database Schema

### Core Concepts
- **Schema**: Logical design (structure)
- **Instance**: Data snapshot at point in time

### Programming Analogy
- Relation ↔ variable
- Schema ↔ type definition
- Instance ↔ value

### Example
```
department (dept_name, building, budget)
```

### University Database Relations
```
section (course_id, sec_id, semester, year, building, room_number, time_slot_id)
teaches (ID, course_id, sec_id, semester, year)
student (ID, name, dept_name, tot_cred)
advisor (s_id, i_id)
takes (ID, course_id, sec_id, semester, year, grade)
classroom (building, room_number, capacity)
time_slot (time_slot_id, day, start_time, end_time)
```

---

## 2.3 Keys

### Superkey
- Set of attributes that uniquely identifies tuples
- Example: ID is superkey for instructor

### Candidate Key
- Minimal superkey
- No proper subset is a superkey
- Example: {ID} or {name, dept_name}

### Primary Key
- Chosen candidate key for identification
- Listed first in schema
- **Underlined** in notation
- Should be stable (rarely changes)

### Composite Keys
```
classroom (building, room_number, capacity)
time_slot (time_slot_id, day, start_time, end_time)
```

---

## 2.4 Foreign Keys

### Foreign-Key Constraint
- Attribute(s) A in r₁ references primary key B in r₂
- Value of A must exist as B in r₂
- r₁ = referencing relation
- r₂ = referenced relation

### Example
- `dept_name` in instructor → `dept_name` in department

### Referential Integrity
- More general than foreign key
- Referenced attribute need not be primary key
- Example: `time_slot_id` in section → `time_slot` relation

### Complete Schema
```
classroom(building, room_number, capacity)
department(dept_name, building, budget)
course(course_id, title, dept_name, credits)
instructor(ID, name, dept_name, salary)
section(course_id, sec_id, semester, year, building, room_number, time_slot_id)
teaches(ID, course_id, sec_id, semester, year)
student(ID, name, dept_name, tot_cred)
takes(ID, course_id, sec_id, semester, year, grade)
advisor(s_ID, i_ID)
time_slot(time_slot_id, day, start_time, end_time)
prereq(course_id, prereq_id)
```

---

## 2.5 Schema Diagrams

### Components
- **Box** = relation (name + attributes)
- **Underline** = primary key
- **Single arrow** = foreign key
- **Double arrow** = referential integrity (not foreign key)

---

# Relational Algebra

## Query Language Types

| Type | Description | Example |
|------|-------------|---------|
| **Imperative** | Step-by-step instructions, uses state | - |
| **Functional** | Function evaluation, side-effect free | Relational Algebra |
| **Declarative** | Describe desired result, not steps | Tuple/Domain Calculus |

---

## Six Basic Operators

| Operator | Symbol | Type | Purpose |
|----------|--------|------|---------|
| Select | σ | Unary | Filter rows |
| Project | Π | Unary | Select columns |
| Union | ∪ | Binary | Combine relations |
| Difference | − | Binary | Remove tuples |
| Cartesian Product | × | Binary | All combinations |
| Rename | ρ | Unary | Name results |

**Additional**: Join (⋈), Assignment (←), Intersection (∩)

---

## 1. Select (σ)

**Notation**: σₚ(r)

**Example**:
```
σ_dept_name = "Physics" (instructor)
σ_dept_name = "Physics" ∧ salary > 90000 (instructor)
```

**Comparisons**: =, ≠, >, ≥, <, ≤
**Connectives**: ∧ (AND), ∨ (OR), ¬ (NOT)

---

## 2. Project (Π)

**Notation**: Π_A₁,A₂,...,Aₖ(r)

**Example**:
```
Π_ID, name, salary (instructor)
```

**Result**: Specified columns only, duplicates removed

---

## 3. Composition

Operations can be combined:
```
Π_name (σ_dept_name = "Physics" (instructor))
```

---

## 4. Cartesian Product (×)

**Notation**: r₁ × r₂

**Result**: All possible tuple pairs
- n₁ tuples in r₁, n₂ in r₂ → n₁ × n₂ result tuples
- Duplicate attributes prefixed with relation name

---

## 5. Join (⋈)

**Definition**: r ⋈_θ s = σ_θ(r × s)

**Example**:
```
σ_instructor.ID = teaches.ID (instructor × teaches)
≡ instructor ⋈_instructor.ID = teaches.ID teaches
```

Filters Cartesian product to meaningful combinations

---

## 6. Set Operations

### Requirements
- Same arity
- Compatible attribute types

### Union (∪)
```
Π_course_id (σ_semester="Fall" ∧ year=2017 (section)) ∪
Π_course_id (σ_semester="Spring" ∧ year=2018 (section))
```
Result: Courses in Fall 2017 OR Spring 2018

### Intersection (∩)
```
... ∩ ...
```
Result: Courses in BOTH semesters

### Difference (−)
```
... − ...
```
Result: Courses in Fall 2017 but NOT Spring 2018

---

## 7. Assignment (←)

Assign parts to temporary variables:
```
Physics ← σ_dept_name = "Physics" (instructor)
Music ← σ_dept_name = "Music" (instructor)
Physics ∪ Music
```

---

## 8. Rename (ρ)

**Basic**: ρ_x(E)
**Extended**: ρ_x(A₁,A₂,...,Aₙ)(E)

Assigns names to results and attributes

---

## Equivalent Queries

Multiple ways to write same query:

**Query 1**:
```
σ_dept_name = "Physics" (instructor ⋈_instructor.ID = teaches.ID teaches)
```

**Query 2**:
```
(σ_dept_name = "Physics" (instructor)) ⋈_instructor.ID = teaches.ID teaches
```

Both equivalent, Query 2 more efficient (filters first)

---

## Quick Reference

| Operation | Example | Result |
|-----------|---------|--------|
| Select | σ_salary>90000(instructor) | Instructors earning >90K |
| Project | Π_name(instructor) | Just names |
| Union | r ∪ s | Tuples in r OR s |
| Difference | r − s | Tuples in r NOT in s |
| Product | r × s | All combinations |
| Join | r ⋈_θ s | Filtered product |
| Assignment | temp ← expression | Store intermediate result |

**Key Points**:
- Relations are sets (no duplicates, no order)
- Operations compose naturally
- Multiple equivalent expressions exist
- Foundation of SQL
