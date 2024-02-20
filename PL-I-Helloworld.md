 HELLOW: PROC OPTIONS(MAIN);
       CALL PRINTLN();

 PRINTLN: PROCEDURE();
       PUT SKIP LIST('Hello world');
 END PRINTL; /* Causes "IBM1316I E: END label is not a label on any open group." */
 END;