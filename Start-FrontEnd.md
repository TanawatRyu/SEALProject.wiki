## Frontend
**Start App with**

```yarn install```

```yarn serve``` for use develop mode

```yarn deploy-bluemix ```for deploy to production

คำสั่งของ Develop Mode ระบบจะทำการนำ .env.development มาใช้งาน

คำสั่งของ Production ระบบจะทำการ Build Vue ออกมาเป็น static และ deploy ขึ้น ibm cloud เองอัตโนมัติทันที ซึ่งจะนำ .env.production มาใช้งาน