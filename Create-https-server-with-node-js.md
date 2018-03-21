참고:
https://stackoverflow.com/questions/16610612/create-https-server-with-node-js

1. self-certified certificate 생성

`sudo openssl genrsa -des3 -out server.key 2048`

`sudo openssl req -new -key server.key -out server.csr`

2. 코드에서 해당 certificate 불러오도록 수정 (/home/pi/wonseon/webrtc-web/step-05/index.js)

`    3 var os = require('os');
    4 var nodeStatic = require('node-static');
    5 var https = require('https');
    6 var fs = require('fs');
    7 const options = {
    8     key: fs.readFileSync('key.pem'),
    9     cert: fs.readFileSync('key-cert.pem')
   10 }
   11
   12 var socketIO = require('socket.io');
   13
   14 var fileServer = new(nodeStatic.Server)();
   15 var app = https.createServer(options, (req, res) => {
   16 //  res.writeHead(200);
   17 //  res.end('hello world\n');
   18     fileServer.serve(req, res);
   19 }).listen(8088);`

3. 클라이언트에서 열린 포트로 접근: https://218.209.57.53:8088 (http에 s붙이는것 주의)

왜 이런지는 차차 확인...