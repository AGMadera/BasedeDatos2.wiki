Llenar el campo nombre con 5 caracteres aleatorios.
<pre>
<code>
DECLARE

MI_SUELDO FLOAT;

BEGIN

MI_SUELDO:=100;

  FOR I IN 2001..2003 LOOP
  
  INSERT INTO DANCE VALUES (I, DBMS_RANDOM.STRING('A',5), MI_SUELDO);

  MI_SUELDO:=MI_SUELDO+5;

  END LOOP;

END;

/
</pre>
</code>