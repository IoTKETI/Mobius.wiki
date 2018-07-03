# Mobius SSL/TLS Enabling (English)

## Introduction </br>

Mobius can provide the confidentiality and integrity of the data transmitted using the https and mqtts protocols based on Secure Sockets Layer / Transport Layer Security (SSL/TLS). <br>
Typically, commercial servers are issued certificates through a validated certificate authority (CA) to use SSL/TLS, but for personal use, openSSL is used to create and use certificates to avoid paying the cost of issuing certificates. <br>
This document provide guide how generate certificate using openSSL and applying to Mobius. <br>


## openSSL Installation <br>

### Windows <br>

<img src="https://user-images.githubusercontent.com/29790334/42218213-c9eca858-7f02-11e8-82a3-daa5a06c5271.png" width="600"> <br>
Download [opsnSSL for Windows](https://code.google.com/archive/p/openssl-for-windows/downloads) and extract the zip file. <br>
And then, open CMD and enter the directory what you download and extract. <br>
For example, if you download and extract file on C directory, CMD command entering the directory is below. <br>
`cd C:\openssl-0.9.8k_X64`

### Linux(Ubuntu) <br>

Open terminal and enter command below. <br>
`sudo apt-get install libssl-dev openssl`

### macOS <br>

To download and install openssl using brew can be good method. <br>
About brew installation, please reference [brew official site](https://brew.sh). <br>
After install brew, open terminal and enter command below. <br>
`brew install openssl` <br>

## Certificate Creation

### CA key pair and certificate Creation <br>
On CMD or terminal, enter command below to create CA key pair. <br>
`openssl genrsa -out ca-key.pem 4096` <br>
<img src="https://user-images.githubusercontent.com/29790334/42223019-b665781e-7f11-11e8-8fa9-da512eb181ab.png" width="500">

And then, enter command below to create CA certificate. <br>
`openssl req -new -x509 -days 9999 -key ca-key.pem -out ca-crt.pem` <br>
To create CA certificate, some information are required. Input your information. <br>
<img src="https://user-images.githubusercontent.com/29790334/42222466-458d15c6-7f10-11e8-95a5-1f2ad18dae90.png" width="500">

### Server key pair, csr and certificate Creation <br>
To create server key pair, enter command below. <br>
`openssl genrsa -out server-key.pem 4096` <br>
<img src="https://user-images.githubusercontent.com/29790334/42222889-54c5b06a-7f11-11e8-8b34-92670fef6de5.png" width="500">

And then, enter command below to create csr what will be needed to create server certificate. <br>
`openssl req -new -out server-csr.pem -key server-key.pem` <br>
To create csr file, some information are required. Input your information. <br>
In this section, What you have to note is that you have to enter your server's domain name on Common Name field. <br>
<img src="https://user-images.githubusercontent.com/29790334/42223580-0ed8761c-7f13-11e8-81fc-a2f050017704.png" width="500">

Now, create server certificate using server-ser.pem and ca-crt.pem. The command is below. <br>
`openssl x509 -req -in server-csr.pem -CA ca-crt.pem -CAkey ca-key.pem -CAcreateserial -out server-crt.pem -days 9999` <br>
<img src="https://user-images.githubusercontent.com/29790334/42225304-315bdb8a-7f17-11e8-94f7-486d4e8fda0e.png" width="500">

## Mosquitto SSL/TLS Enabling
To enable SSL/TLS on mosquitto, some works are required. <br>
1. Copy and paste the ca-crt.pem file into the certs directory under /etc/mosquitto directory and the server-key.pem, server-crt.pem files into the ca_certificates directory under /etc/mosquitto directory. <br>
<img src="https://user-images.githubusercontent.com/29790334/42233189-be87bc40-7f2b-11e8-8c18-760c8b1d72cb.png" width="600"> <br>
2. Edit mosquitto.conf to append SSL/TLS setting. <br>
`listener 8883` <br>
`cafile /etc/mosquitto/ca_certificates/ca-crt.pem` <br>
`certfile /etc/mosquitto/certs/server-crt.pem` <br>
`keyfile /etc/mosquitto/certs/server-key.pem` <br>
<img src="https://user-images.githubusercontent.com/29790334/42233440-89df0cfe-7f2c-11e8-931f-7b5b1854fbb3.png" width="600"> <br>

## Mobius SSL/TLS Enabling
To enable SSL/TLS on Mobius, some works are required.
1. Delete server-key.pem, server-crt.pem, ca-crt.pem files what downloaded with Mobius.
2. Copy and paste server-key.pem, server-crt.pem, ca-crt.pem what you create using openssl to Mobius root directory. <br>
<img src="https://user-images.githubusercontent.com/29790334/42230362-c702fe6e-7f23-11e8-80cb-35890bdbfc1e.png" width="350"> <br>
3. Edit mobius.js 43 line code like below. <br>
<img src="https://user-images.githubusercontent.com/29790334/42231487-9bf96f48-7f26-11e8-9db4-12442a1e8bde.png" width="400"> <br>
4. Run Mobius with command below. <br>
`node mobius.js` <br>


## SSL/TLS Test