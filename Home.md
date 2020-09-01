Welcome to the Mina.CA wiki!
* https://jamielinux.com/docs/openssl-certificate-authority/create-the-intermediate-pair.html
* https://knowledge.digicert.com/solution/SO11972.html
* https://support.citrix.com/article/CTX135602
* https://gist.github.com/jchandra74/36d5f8d0e11960dd8f80260801109ab0
* https://www.youtube.com/watch?v=qoS4bLmstlk
* https://medium.com/@groksrc/create-an-openssl-self-signed-san-cert-in-a-single-command-627fd771f25
* https://daemon-notes.com/articles/other/certificates
* https://www.lesstif.com/syshttps://serverfault.com/questions/845766/generating-a-self-signed-cert-with-openssl-that-works-in-chrome-58
tem-admin/openssl-root-ca-ssl-6979614.html
* https://fabianlee.org/2018/02/17/ubuntu-creating-a-self-signed-san-certificate-using-openssl/

```
How to decode a Certificate Signing Request (CSR) file using OpenSSL
Solution
A Certificate Signing Request (CSR) is a block of encoded text that contains information about the company that an SSL certificate will be issued to and the SSL public key. Once a CSR is created, it is difficult to verify what information is contained because it is encoded. Since certificate authorities use the information in CSR to create the certificate, you need to decode CSR to make sure the information is accurate. To check CSR and view the information, perform the following step.

openssl req -in csr.txt -noout -text

On this example, here is the Certificate Signing Request (CSR) file output.




Note: To perform this task, OpenSSL program should already been installed on computer. To obtain a copy of OpenSSL program, visit OpenSSL Project.
```