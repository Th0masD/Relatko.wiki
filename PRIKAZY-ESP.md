AT+CIFSR#013#010
AT+CWLAP#013#010
AT+CWJAP="UM1","meranieUM07"#013#010



Postup:
AT+CWMODE=1#013#010
AT+CWJAP="UM1","meranieUM07"#013#010
AT+CIPMUX=1#013#010
AT+CIPSERVER=1,80#013#010



/////////////////////////////////////////////////////////////////
Poslanie dát do prehliadača (pre Putty treba zvoliť Telnet po príkaze AT+CIPCLOSE=0 sa okno putty zatvori)
AT+CWMODE=1#013#010
AT+CWJAP="UM1","meranieUM07"#013#010
AT+CIPMUX=1#013#010
AT+CIPSERVER=1,80#013#010

//otvoriť komunikáciu z prehliadača na IP adresu
AT+CIPSEND=0,12#013#010
Hello world!
AT+CIPCLOSE=0#013#010
//text sa vypíše v okne prehliadača


//////////////////////////////////////////////////////////////
posielanie do modulu
AT+CIPSERVER=0#013#010
AT+RST#013#010
//Putty treba zvoliť Telnet s IP a portom
//komunikácia mlže začať




AT+SYSGPIODIR=5,1#013#010
AT+SYSGPIOWRITE=5,0#013#010


https://alselectro.wordpress.com/2015/05/13/wifi-module-esp8266-2-tcp-client-server-mode/


