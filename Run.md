## 🚀 How To Run <a id="run"></a>

#### 1º Create a .ENV

First you need to create a .env file in the root of the project, duplicate the .env.example file and rename it to .env, then fill in the fields with the necessary data.

```env
RESENHA_ID=0000000000000-0000000000@g.us
RESENHA_TEST_ID=0000000000000@g.us
RESENHAZORD2_ID=0000000000000@c.us
GEMINI_API_KEY=Abcderfgijklmnopqrstuvwxyz1234567890
```

> **Note:** If you don't have the Resenha ID, RESENHA_TEST_ID and RESENHAZORD2_ID you must use your own WhatsApp number in RESENHAZORD2_ID and of some group in RESENHA_ID or RESENHA_TEST_ID.

#### 2º Runnig the project

Now you can run the project with the using yarn:
```bash
yarn start
```

> **Note:** If you have the session of Resenhazord2, you need paste the file in .src/auth/session/
> if not, you need to scan the QRCode with your WhatsApp. Like:
 
![image](https://github.com/a-resenha/resenhazord2/assets/62853902/e19e95f3-5278-4158-bf63-23b668f9d3eb)

