# Mobius SSL/TLS Enabling (English)

## Introduction </br>

Mobius can provide confidentiality and integrity of the data transmitted using the https and mqtts protocols based on Secure Sockets Layer / Transport Layer Security (SSL/TLS). <br>
Commercial servers are issued certificates through a validated Certificate Authority (CA) to use SSL/TLS, but for personal use, an openSSL is used to create and use certificates to avoid paying the cost of issuing certificates. <br>
This document provides guide to 'how to generate certificate using openSSL and applying to Mobius'. <br>


## openSSL Installation <br>

### Windows <br>


1. Download [opsnSSL for Windows](https://code.google.com/archive/p/openssl-for-windows/downloads) and extract the zip file. <br>
<img src="https://user-images.githubusercontent.com/29790334/42218213-c9eca858-7f02-11e8-82a3-daa5a06c5271.png" width="600"> <br>
2. Open CMD and enter in to the downloaded and extracted directory. <br>
For example, if you download and extract file on C directory, CMD command entering the directory is below. <br>
`cd C:\openssl-0.9.8k_X64` <br>

### Linux(Ubuntu) <br>

1. Open terminal and enter command below. <br>
`sudo apt-get install libssl-dev openssl`

### macOS <br>

1. To download and install openssl using brew can be good method. <br>
About brew installation, please reference [brew official site](https://brew.sh). <br>

2. After install brew, open terminal and enter command below. <br>
`brew install openssl` <br>

## Certificate Creation

### CA key pair and certificate Creation <br>
1. On CMD or terminal, enter command below to create CA key pair. <br>
`openssl genrsa -out ca-key.pem 4096` <br>
<img src="https://user-images.githubusercontent.com/29790334/42223019-b665781e-7f11-11e8-8fa9-da512eb181ab.png" width="500"> <br>

2. Enter command below to create CA certificate. <br>
`openssl req -new -x509 -days 9999 -key ca-key.pem -out ca-crt.pem` <br>
To create CA certificate, some information are required. Input your information. <br>
<img src="https://user-images.githubusercontent.com/29790334/42222466-458d15c6-7f10-11e8-95a5-1f2ad18dae90.png" width="500"> <br>

### Server key pair, csr and certificate Creation <br>
1. To create server key pair, enter command below. <br>
`openssl genrsa -out server-key.pem 4096` <br>
<img src="https://user-images.githubusercontent.com/29790334/42222889-54c5b06a-7f11-11e8-8b34-92670fef6de5.png" width="500"> <br>

2. Enter command below to create csr which will be needed to create server certificate. <br>
`openssl req -new -out server-csr.pem -key server-key.pem` <br>
To create csr file, some information are required. Input your information. <br>
In this section, What you have to note is that you have to enter your server's domain name on Common Name field. <br>
<img src="https://user-images.githubusercontent.com/29790334/42223580-0ed8761c-7f13-11e8-81fc-a2f050017704.png" width="500"> <br>

3. Create server certificate using server-ser.pem and ca-crt.pem. The command is below. <br>
`openssl x509 -req -in server-csr.pem -CA ca-crt.pem -CAkey ca-key.pem -CAcreateserial -out server-crt.pem -days 9999` <br>
<img src="https://user-images.githubusercontent.com/29790334/42225304-315bdb8a-7f17-11e8-94f7-486d4e8fda0e.png" width="500"> <br>

## Mosquitto SSL/TLS Enabling
To enable SSL/TLS on mosquitto, some steps are required. <br>
1. Copy and paste the ca-crt.pem file into the certs directory under /etc/mosquitto directory and the server-key.pem, server-crt.pem files into the ca_certificates directory under /etc/mosquitto directory. <br>
(For Windows OS, mosquitto.conf file exist in C:\Program Files (x86)\mosquitto) <br>
(For macOS and 1.4.14_2 version of mosquitto, mosquitto.conf file exist in /usr/local/Cellar/mosquitto/1.4.14_2/etc/mosquitto) <br>
<img src="https://user-images.githubusercontent.com/29790334/42233189-be87bc40-7f2b-11e8-8c18-760c8b1d72cb.png" width="600"> <br>
2. Edit mosquitto.conf to append SSL/TLS setting scripts. <br>
(cafile, certfile, keyfile should be exact path where each files placed. Below example is for Ubuntu.) <br>
`listener 8883` <br>
`cafile /etc/mosquitto/ca_certificates/ca-crt.pem` <br>
`certfile /etc/mosquitto/certs/server-crt.pem` <br>
`keyfile /etc/mosquitto/certs/server-key.pem` <br>
<img src="https://user-images.githubusercontent.com/29790334/42233440-89df0cfe-7f2c-11e8-931f-7b5b1854fbb3.png" width="600"> <br>
3. Open CMD or terminal and enter into directory where mosquitto.conf placed. <br>
Run mosquitto with command below. <br>
`mosquitto -c mosquitto.conf` <br>
<img src="https://user-images.githubusercontent.com/29790334/42258768-63679868-7f98-11e8-81f9-315a89f24d73.png" width="500"> <br>

## Mobius SSL/TLS Enabling
To enable SSL/TLS on Mobius, some steps are required.
1. Delete server-key.pem, server-crt.pem, ca-crt.pem files which are downloaded with Mobius.
2. Copy and paste server-key.pem, server-crt.pem, ca-crt.pem that you created using openssl to Mobius root directory. <br>
<img src="https://user-images.githubusercontent.com/29790334/42230362-c702fe6e-7f23-11e8-80cb-35890bdbfc1e.png" width="350"> <br>
3. Edit mobius.js 43 line code like below. <br>
<img src="https://user-images.githubusercontent.com/29790334/42263394-dfb77842-7fa8-11e8-8744-0fbc29092a37.png" width="400"> <br>
4. Run Mobius with command below. <br>
`sudo node mobius.js` <br>
<img src="https://user-images.githubusercontent.com/29790334/42258919-1872938e-7f99-11e8-96de-f41175c0bfee.png" width="500"> <br>


## SSL/TLS Test
To test SSL/TLS setting of Mobius, [oneM2M API Testing](https://github.com/IoTKETI/oneM2M-API-Testing) and [Postman](https://www.getpostman.com) can be used. <br>
1. Download and install Postman. 
2. Download and extract oneM2M API Testing.
3. Import oneM2M API Testing to Postman. <br>
<img src="https://user-images.githubusercontent.com/29790334/42264334-4e43135a-7fab-11e8-9ab9-4b1f00b4e802.png" width="600"> <br>
4. Open Mobius_Release2 and click CSEBase RETRIEVE under Collections tab. <br>
Edit destination URI like below. <br>
`https://localhost:7579/Mobius` <br>
And send it, then response could be taken. <br>
<img src="https://user-images.githubusercontent.com/29790334/42265249-f48a56ae-7fad-11e8-9c47-ff98b006fb4d.png" width="800"> <br>
5. Also you can see that all of request and response packets are encrypted. <br>
(If you want to test using non-localhost machine, you have to disable SSL certificate verification option of Postman) <br>
<img src="https://user-images.githubusercontent.com/29790334/42276475-d5d4eab4-7fce-11e8-8b2d-7b895aae3a2b.png" width="800"> <br>