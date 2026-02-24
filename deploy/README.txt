AGENCYFLOW - HUONG DAN DEPLOY LEN HOSTING
==========================================

FILE BAO GOM:
- index.cjs         : Backend server (Node.js)
- public/           : Frontend static files
- package.json      : Dependencies
- database_export.sql : Database export (schema + data)

BUOC 1: CAI DAT NODE.JS
- Yeu cau: Node.js 18+ 
- Upload tat ca file trong thu muc nay len hosting

BUOC 2: CAI DAT DEPENDENCIES
  npm install --production

BUOC 3: IMPORT DATABASE
- Tao database PostgreSQL tren hosting
- Import file SQL:
  psql -U <username> -d <database_name> -f database_export.sql

BUOC 4: CAU HINH ENVIRONMENT VARIABLES
- DATABASE_URL=postgresql://<username>:<password>@<host>:<port>/<database_name>
- SESSION_SECRET=<mot-chuoi-bat-ky-de-bao-mat>
- PORT=5000 (hoac port hosting cho phep)
- NODE_ENV=production

BUOC 5: CHAY SERVER
  node index.cjs

HOAC SU DUNG PM2:
  npm install -g pm2
  pm2 start index.cjs --name agencyflow
