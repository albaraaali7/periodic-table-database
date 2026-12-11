# Periodic Table Database

freeCodeCamp Relational Databases project.

## Files
- `element.sh` – looks up an element by atomic number, symbol or name and prints its properties
- `periodic_table.sql` – PostgreSQL database dump (tables: `elements`, `properties`, `types`)

## Usage
```bash
psql -U postgres < periodic_table.sql
./element.sh 1
./element.sh H
./element.sh Hydrogen
```

Example output:
```
The element with atomic number 1 is Hydrogen (H). It's a nonmetal, with a mass of 1.008 amu. Hydrogen has a melting point of -259.1 celsius and a boiling point of -252.9 celsius.
```
