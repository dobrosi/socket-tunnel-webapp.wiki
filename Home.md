1. Be kell SSH-zni a MyGrok szerverre.

ssh -R 2222:localhost:22 user@mygrok.hu -p 1980

2. Onnan vissza SSH-zni az induló gépre. 
(80 port az induló gép szerver portja, ezen figyel a webapp)
(1979 a kipublikált port, amivel kintről elérhetővé válik a webapp)

ssh -L 192.168.1.101:1979:localhost:80 andris@localhost -p 2222

All-in-one.

ssh -R 2222:localhost:22 user@mygrok.hu -p 1980 "ssh -L 192.168.1.101:1979:localhost:80 andris@localhost -p 2222"
