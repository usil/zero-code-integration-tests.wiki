```
docker exec -it zero-code-api cat /app/credentials.txt
set BROWSER=chrome
set SERVER_IP=$(hostname -I | awk '{print $1}')
set ZERO_CODE_WEB_BASE_URL=http://$SERVER_IP:2112
set ZERO_CODE_API_BASE_URL=http://localhost:2111
set ADMIN_PASSWORD=*******
npm install chromedriver --detect_chromedriver_version
npm install
npm run test
```