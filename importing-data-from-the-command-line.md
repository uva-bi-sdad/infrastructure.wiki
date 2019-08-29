
# Combining and Importing Data to Database from the Command Line
## Scenario
Directory (/mnt/bigdata/datafiles2010/) with zipped text files (csv but tab delimited), one for each month a the year, each with a header line

## 1. Go to directory
```
cd /mnt/bigdata/datafiles2010/
```
## 2. Unzip all files
```
unzip *.zip
```
## 3. For all but the first file (01/January), remove the header line
```
#untested#
for y in 02 03 04 05 06 07 08 09 10 11; do
  filename="base_name_of_file_"$y".txt"
  sed -i 'id' filename
done
```
## 4. Combine all text files
```
cat *.txt > base_name_of_file_all.txt
```
## 5. Remove non-ASCII characters
```
tr -cd '\1\12\15\40-\176' < base_name_of_file_all.txt > base_name_of_file_all_clean.txt
```
## 6. Copy the base_name_of_file_all_clean.txt file to directory reachable from the database server

## 7. Log in to database server and launch client
```
psql -U username -h localhost -p 5432 -d database_name
```
## 8. Create database table (set all columns to text for easy importing, no keys or indexes)
```
CREATE TABLE the_table_name ( column_1_name text, column_2_name text, ...);
```
### 9. Bulk COPY from all_clean.txt to database table
```
COPY the_table_name '/location/of/base_name_of_file_all_clean.txt' WITH (FORMAT 'cvs', DELIMITER E'\t', QUOTE '\"', ESCAPE '\', NULL '\N', HEADER);
```
