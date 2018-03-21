참고:
https://stackoverflow.com/questions/16610612/create-https-server-with-node-js
https://nodejs.org/api/https.html

1. self-certified certificate 생성

`openssl genrsa 1024 > key.pem`

`openssl req -x509 -new -key key.pem > key-cert.pem`

2. 코드에서 해당 certificate 불러오도록 수정 (/home/pi/wonseon/webrtc-web/step-05/index.js)

```javascript
var os = require('os');
var nodeStatic = require('node-static');
var https = require('https');
var fs = require('fs');
const options = {
    key: fs.readFileSync('key.pem'),
    cert: fs.readFileSync('key-cert.pem')
}

var socketIO = require('socket.io');

var fileServer = new(nodeStatic.Server)();
var app = https.createServer(options, (req, res) => {
//  res.writeHead(200);
//  res.end('hello world\n');
    fileServer.serve(req, res);
}).listen(8088);
```

3. 클라이언트에서 열린 포트로 접근: https://218.209.57.53:8088 (http에 s붙이는것 주의)

왜 이런지는 차차 확인...

