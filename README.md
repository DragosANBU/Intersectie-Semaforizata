\# Intersecție semaforizată cu trecere de pietoni



Proiect realizat în cadrul facultății, utilizând placa NUCLEO-F401RE, STM32CubeIDE, limbajul C și FreeRTOS (CMSIS-RTOS V2).



\## Funcționalități



\- Ciclu automat: verde (10s), galben (2s), roșu (6s).

\- Trecere la roșu după o secundă de la detectarea apăsării butonului în timpul culorii verzi.

\- Înregistrarea evenimentelor prin UART.

\- LED Alive cu schimbarea stării la fiecare 500 ms.



\## Task-uri FreeRTOS



\- \*\*Task\_Semafor\*\* – controlează culorile semaforului.

\- \*\*Task\_Buton\_Pietoni\*\* – detectează apăsarea butonului.

\- \*\*Task\_Istoric\*\* – transmite evenimentele către terminal prin UART.

\- \*\*Task\_Status\*\* – semnalizează funcționarea sistemului.



\## Obiecte RTOS utilizate



\- Semafor binar pentru sincronizarea task-urilor.

\- Coadă de mesaje pentru transmiterea evenimentelor.



\## Autori



\- Draga Dragos-Florin

\- Raicu Rares


### Cadru didactic coordonator

\- Bogdanel-Cristian Dragan


Universitatea din Craiova – Facultatea de Automatică, Calculatoare și Electronică, 2026.

