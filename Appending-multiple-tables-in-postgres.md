```
DO
$$
DECLARE
  rec record;
BEGIN
  FOR rec IN
    SELECT table_name
    FROM information_schema.tables
    WHERE table_schema = 'my_cool_schema' AND
          table_name ~ 'CrazyRegex'
    ORDER BY table_name
  LOOP
    EXECUTE format('INSERT INTO my_cool_schema.new_tbl
                   (a, b, c)
                   SELECT "A"::varchar(11),
                          "B"::date,
                          "C"::text
                   FROM my_cool_schema.%I;', rec.table_name);
    END LOOP;
END;
$$ LANGUAGE plpgsql;
```