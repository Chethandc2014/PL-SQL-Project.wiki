Set Serveroutput On Size '1000000';
DECLARE
   l_SM_CD_DEF   SM_CD_DEF%ROWTYPE;
BEGIN
   SELECT *
     INTO l_SM_CD_DEF
     FROM SM_CD_DEF
    WHERE SM_CD_DEF_ID = 5;

   DBMS_OUTPUT.put_line('my Output:'||l_SM_CD_DEF.SM_STATUS_CD_DEF);
END; 

select * from SM_CD_DEF