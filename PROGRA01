       IDENTIFICATION DIVISION.
       PROGRAM-ID. PROGRA01.

       ENVIRONMENT DIVISION.
       CONFIGURATION SECTION.
       INPUT-OUTPUT SECTION.
       FILE-CONTROL.
           SELECT ENTRADA1 ASSIGN TO ENTRADA1
           ORGANIZATION IS SEQUENTIAL
           ACCESS MODE IS SEQUENTIAL
           FILE STATUS IS ENTRADA1-ST.

           SELECT ENTRADA2 ASSIGN TO ENTRADA2
           ORGANIZATION IS SEQUENTIAL
           ACCESS MODE IS SEQUENTIAL
           FILE STATUS IS ENTRADA2-ST.

           SELECT SALIDA ASSIGN TO SALIDA
           ORGANIZATION IS INDEXED
           ACCESS MODE IS RANDOM
           RECORD KEY IS SALIDA-ID
           FILE STATUS IS SALIDA-ST.

       DATA DIVISION.
       FILE SECTION.
       FD ENTRADA1 BLOCK CONTAINS 0 RECORDS
                   RECORDING MODE IS F
                   DATA RECORD IS ENTRADA1-REG.
       01 ENTRADA1-REG.
          05 ENTRADA1-ID PIC 9(2).
          05 ENTRADA1-DESC PIC X(35).
          05 FILLER PIC X(43).

       FD ENTRADA2 BLOCK CONTAINS 0 RECORDS
                   RECORDING MODE IS F
                   DATA RECORD IS ENTRADA2-REG.
       01 ENTRADA2-REG.
           05 ENTRADA2-ID PIC 9(2).
           05 ENTRADA2-DESC PIC X(35).
           05 FILLER PIC X(43).

       FD SALIDA DATA RECORD IS SALIDA-REG.
       01 SALIDA-REG.
          05 SALIDA-ID PIC X(2).
          05 SALIDA-DESC1 PIC X(35).
          05 SALIDA-DESC2 PIC X(35).
          05 FILLER PIC X(8).

       WORKING-STORAGE SECTION.
       01 WS-ENTRADA1.
          05 ENTRADA1-ST PIC 9(2).
          05 FIN-ENTRADA1 PIC 9(2) VALUE 10.
       01 WS-ENTRADA2.
          05 ENTRADA2-ST PIC 9(2).
          05 FIN-ENTRADA2 PIC 9(2) VALUE 10.
       01 WS-SALIDA.
          05 SALIDA-ST PIC 9(2).

       PROCEDURE DIVISION.

           OPEN INPUT ENTRADA1.
           OPEN INPUT ENTRADA2.
           OPEN OUTPUT SALIDA.

           PERFORM LEER-ENTRADA1.
           PERFORM LEER-ENTRADA2.

           PERFORM UNTIL ENTRADA1-ST = FIN-ENTRADA1
                      OR ENTRADA2-ST = FIN-ENTRADA2

               EVALUATE TRUE
                 WHEN ENTRADA1-ID = ENTRADA2-ID

                      MOVE ENTRADA1-ID TO SALIDA-ID
                      MOVE ENTRADA1-DESC TO SALIDA-DESC1
                      MOVE ENTRADA2-DESC TO SALIDA-DESC2
                      WRITE SALIDA-REG
                      DISPLAY "CODIGO OPERACION: " SALIDA-ST

                      PERFORM LEER-ENTRADA1
                      PERFORM LEER-ENTRADA2
                 WHEN ENTRADA1-ID < ENTRADA2-ID
                      PERFORM LEER-ENTRADA1
                 WHEN ENTRADA1-ID > ENTRADA2-ID
                      PERFORM LEER-ENTRADA2
               END-EVALUATE

           END-PERFORM.

           CLOSE ENTRADA1.
           CLOSE ENTRADA2.
           CLOSE SALIDA.

           STOP RUN.

      *-----------------------------------------------------
      * LEER-ENTRADA1 CARGA ENTRADA1-REG
      *----------------------------------------------------
       LEER-ENTRADA1.
           READ ENTRADA1 NEXT RECORD
             AT END
                CONTINUE
             NOT AT END
                CONTINUE
           END-READ.

      *-----------------------------------------------------
      * LEER-ENTRADA2 CARGA ENTRADA2-REG
      *----------------------------------------------------
       LEER-ENTRADA2.
           READ ENTRADA2 NEXT RECORD
             AT END
                 CONTINUE
             NOT AT END
                CONTINUE
           END-READ.

       END PROGRAM PROGRA01.
