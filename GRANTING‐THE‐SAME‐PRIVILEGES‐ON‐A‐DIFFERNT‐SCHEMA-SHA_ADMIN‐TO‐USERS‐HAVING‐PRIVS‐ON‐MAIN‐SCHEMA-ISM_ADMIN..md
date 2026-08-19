**# PART A — Create ISM_ADMIN**
**## Step 1 — Connect as SYS**
<img width="1313" height="292" alt="image" src="https://github.com/user-attachments/assets/e987a804-d704-4e61-818d-c1e8527a7edf" />
<img width="1315" height="285" alt="image" src="https://github.com/user-attachments/assets/227297f2-b7b0-4c73-9712-d485605e5538" />

**# Step 2 — Create ISM_ADMIN**
<img width="1315" height="285" alt="image" src="https://github.com/user-attachments/assets/ce9aebe7-ab02-48f4-bef8-c04c624aaabf" />
**## Grant login:**
<img width="1306" height="249" alt="image" src="https://github.com/user-attachments/assets/e958ae83-441a-46a9-b5ee-ff8267608ec9" />
**## Grant object creation privileges**
<img width="1234" height="157" alt="image" src="https://github.com/user-attachments/assets/f2334756-0942-4e68-a599-6b89c99a0616" />
**# Grant tablespace quota to user ism_admin**
<img width="1279" height="155" alt="image" src="https://github.com/user-attachments/assets/69541299-1db2-48dd-832a-3993c09e4cf5" />

**# Step 3 -- Checking user status.**
<img width="1298" height="440" alt="image" src="https://github.com/user-attachments/assets/4e9baeb8-5c8f-4c41-8d2f-ddd79858e5f3" />


**# PART B — Create objects under ISM_ADMIN**
**## Connect as ISM_ADMIN:**
<img width="1123" height="149" alt="image" src="https://github.com/user-attachments/assets/5b436a36-5af9-4c24-a643-65f88799a69e" />
**## Create some sample tables.**
**### EMPLOYEE**
<img width="1147" height="314" alt="image" src="https://github.com/user-attachments/assets/e3014cdc-9448-4f13-b0f1-db50cd123083" />

**### DEPARTMENT**
<img width="1140" height="279" alt="image" src="https://github.com/user-attachments/assets/4fca0931-ff8e-4580-8b91-46428afcb7c3" />

**### EMP_HISTORY**
<img width="1147" height="310" alt="image" src="https://github.com/user-attachments/assets/e5da1029-7ab3-496d-84e6-6fa1c94226e1" />

**### Inserting sample data:**
**### 1. DEPARTMENT — 10 records**
<img width="1034" height="274" alt="image" src="https://github.com/user-attachments/assets/fb2d9d46-bb37-480f-9d57-f63eb470d6f0" />
<img width="1245" height="515" alt="image" src="https://github.com/user-attachments/assets/1d2bda93-4280-46c7-8ea4-e726a49f6378" />

 **### 1. EMPLOYEE — 10 records**
<img width="1307" height="520" alt="image" src="https://github.com/user-attachments/assets/636c780f-955c-4887-8d00-92c2eef07684" />
<img width="1144" height="546" alt="image" src="https://github.com/user-attachments/assets/694237e2-0d49-4780-9f10-2dfc25486644" />
<img width="1318" height="547" alt="image" src="https://github.com/user-attachments/assets/eafe8505-73ea-47b8-964b-7eb46d782e89" />

**### 1. EMP_HISTORY — 10 records**
<img width="1217" height="546" alt="image" src="https://github.com/user-attachments/assets/5e7ae156-6415-44a0-b79d-22962453b780" />
<img width="1121" height="529" alt="image" src="https://github.com/user-attachments/assets/a4865679-8574-4c96-82cc-05ff340c0999" />
<img width="1286" height="542" alt="image" src="https://github.com/user-attachments/assets/88aadba2-a0c3-434f-a213-fbea134dd4ce" />

**# PART C — Creating views**
<img width="1268" height="483" alt="image" src="https://github.com/user-attachments/assets/21176142-8852-4e24-9e04-15552583f20a" />
**## Checking the objects**
<img width="570" height="87" alt="image" src="https://github.com/user-attachments/assets/8bf3733e-58bd-4ff4-b2dc-50f89e0910dd" />
<img width="1261" height="447" alt="image" src="https://github.com/user-attachments/assets/1391143d-845a-40e4-8c13-91501008c6e2" />

**# PART D — Creating the users**
<img width="593" height="128" alt="image" src="https://github.com/user-attachments/assets/b4618762-aba3-4017-966c-5002d72ecd01" />
<img width="1034" height="483" alt="image" src="https://github.com/user-attachments/assets/2834c4e5-639e-40e9-a79a-9bc744a2fd7b" />
<img width="956" height="516" alt="image" src="https://github.com/user-attachments/assets/b8afe21a-821b-49f4-94ad-8d2ba6bfca42" />

**## Grant login privileges to the created users:**
<img width="951" height="387" alt="image" src="https://github.com/user-attachments/assets/0f854e31-12e7-44c7-bd02-d57066c8b590" />
<img width="1139" height="543" alt="image" src="https://github.com/user-attachments/assets/5176f9bf-0cf2-4c8e-a284-f80ab3682496" />

**# PART E — Grant privileges on ISM_ADMIN**
**## Creating a role for granting the privileges:**
<img width="786" height="134" alt="image" src="https://github.com/user-attachments/assets/1cdd1a1c-796f-4fd6-a468-a90c1dcc00e5" />

**### Granting the ISM_ADMIN object privileges to the role:**
<img width="1190" height="487" alt="image" src="https://github.com/user-attachments/assets/aae1672f-9b29-4ebf-af6d-f24630dc3076" />
<img width="1219" height="484" alt="image" src="https://github.com/user-attachments/assets/cce4080a-9c87-47d4-a45b-8c4d9ac5a05d" />

**### Granting the role to all users:**
<img width="836" height="280" alt="image" src="https://github.com/user-attachments/assets/63d7f135-fa73-46bd-bb35-4c1a1e7ea752" />
<img width="1019" height="517" alt="image" src="https://github.com/user-attachments/assets/9e551926-15dd-4806-9530-a342ea3d0b73" />


**# PART F — CREATING THE SHA_ADMIN SCHEMA**
<img width="1292" height="98" alt="image" src="https://github.com/user-attachments/assets/8ac4edf4-91f3-412d-9660-5de430b1f4ae" />

**## Granting privileges to sha_admin user: **
<img width="1135" height="142" alt="image" src="https://github.com/user-attachments/assets/e5798ff9-bae7-4199-b8f4-8b3eeb597da4" />
<img width="1061" height="133" alt="image" src="https://github.com/user-attachments/assets/995dab03-a204-441c-b1cd-19020f12346c" />

**# PART G — Creating the same objects in SHA_ADMIN:**
<img width="818" height="125" alt="image" src="https://github.com/user-attachments/assets/380cd856-4025-47c5-915d-9877fac69b06" />
<img width="1302" height="486" alt="image" src="https://github.com/user-attachments/assets/cfcdeb3e-87d0-4621-a432-18278c28bad3" />
<img width="1216" height="476" alt="image" src="https://github.com/user-attachments/assets/3223341d-b237-4c34-ad57-597921a60f8a" />

**### Inserting sample data:**
<img width="992" height="310" alt="image" src="https://github.com/user-attachments/assets/d5210424-6c3c-4a3c-8d75-8a96518acb8a" />
**## 1. SHA_ADMIN.DEPARTMENT — 10 records**
<img width="968" height="459" alt="image" src="https://github.com/user-attachments/assets/90499769-7b90-4da9-b9a6-3b2416b7c6e4" />
<img width="1051" height="523" alt="image" src="https://github.com/user-attachments/assets/8eee55c5-0640-4517-90c4-11ee4944569c" />
<img width="867" height="528" alt="image" src="https://github.com/user-attachments/assets/ea87c463-e225-4b4a-ae3a-1b776fa72e14" />

**## 2. SHA_ADMIN.EMPLOYEE — 10 records**
<img width="1193" height="516" alt="image" src="https://github.com/user-attachments/assets/22929cae-99d9-407b-8e7d-6df870150f96" />
<img width="1109" height="510" alt="image" src="https://github.com/user-attachments/assets/ae34dba2-24a8-4eca-8b59-132dddce28a5" />
<img width="757" height="524" alt="image" src="https://github.com/user-attachments/assets/9eee98fd-16cf-49c0-8b1c-a09653a8ef5e" />

**## 3. SHA_ADMIN.EMP_HISTORY — 10 records**
<img width="1117" height="483" alt="image" src="https://github.com/user-attachments/assets/2c0c4c92-5c40-4012-a49a-436cc4ad366d" />
<img width="1261" height="542" alt="image" src="https://github.com/user-attachments/assets/5ad8b887-9a44-4568-aff1-a963543004a9" />
<img width="1122" height="541" alt="image" src="https://github.com/user-attachments/assets/1e437038-3edb-456b-86c2-d5e913dad465" />

**## Now verifying SHA_ADMIN**
**### Department**
<img width="660" height="82" alt="image" src="https://github.com/user-attachments/assets/a2769d52-6974-4804-878a-5c898c292615" />
<img width="883" height="458" alt="image" src="https://github.com/user-attachments/assets/9ff3b2bc-f74b-4154-8408-fe686b11e8b4" />

**### Employee**
<img width="695" height="97" alt="image" src="https://github.com/user-attachments/assets/bd727439-6d16-48df-b631-d912bdb0d5d2" />
<img width="1175" height="344" alt="image" src="https://github.com/user-attachments/assets/900746e4-b721-43ff-bc11-d679e0df17cf" />

**### Employee history**
<img width="1117" height="426" alt="image" src="https://github.com/user-attachments/assets/ccafef2a-9542-4f75-95ff-4253570c7b36" />

**# PART H — Verify that both schemas have the same objects**
**## Final comparison for the objects in two schemas created:**
<img width="1136" height="534" alt="image" src="https://github.com/user-attachments/assets/fd36ae27-3f18-4cf8-b774-2ceac1c441ba" />
<img width="1080" height="435" alt="image" src="https://github.com/user-attachments/assets/f9a35e35-9324-4b4b-a17b-228df7ca4ede" />
<img width="976" height="159" alt="image" src="https://github.com/user-attachments/assets/b642573f-861a-4299-9f43-0eef7480274b" />
<img width="829" height="437" alt="image" src="https://github.com/user-attachments/assets/8c9c4905-d54e-4104-bdb8-e46b47aeec71" />

**# PART I — Create SHA role**
<img width="943" height="121" alt="image" src="https://github.com/user-attachments/assets/2fb1c5dc-0226-454d-94fa-059eaa5cd181" />

**## Grant SHA_ADMIN privileges:**
<img width="1010" height="464" alt="image" src="https://github.com/user-attachments/assets/a135ac57-a044-4652-b010-7c109ec5aa8a" />
<img width="1081" height="521" alt="image" src="https://github.com/user-attachments/assets/043be7b0-1de5-4116-aeaa-c4b7e1e30832" />

**## Assigning the sha_role to same users**
<img width="1064" height="523" alt="image" src="https://github.com/user-attachments/assets/ad7c5ad8-bde2-4504-b5a2-e5faedfbb90d" />
<img width="1269" height="492" alt="image" src="https://github.com/user-attachments/assets/58d62b66-435a-47a0-9ce9-fe69d2601120" />

**## Verifying that both the roles created on the both the schemas are available to all the 10 users:**
<img width="704" height="127" alt="image" src="https://github.com/user-attachments/assets/df0516d3-bc0b-446e-a25b-8ae27c04cbf2" />
<img width="935" height="510" alt="image" src="https://github.com/user-attachments/assets/6cb7c00c-9c9a-44c6-b251-7dde138fe3f7" />

**# PART J — Testing by connecting from an user**
<img width="725" height="138" alt="image" src="https://github.com/user-attachments/assets/c8fd4b22-3c60-43e9-8954-e1fa07839e05" />
<img width="1082" height="390" alt="image" src="https://github.com/user-attachments/assets/edca86fb-bed6-4556-967a-e7802f42f677" />
<img width="1136" height="409" alt="image" src="https://github.com/user-attachments/assets/8b4b75c3-18af-424f-9b16-e5b2c64a9e01" />

**## Testing the DML:**
<img width="804" height="251" alt="image" src="https://github.com/user-attachments/assets/91a1380b-8a0c-4c9d-bd2c-42fd772043aa" />
<img width="814" height="267" alt="image" src="https://github.com/user-attachments/assets/6966c8d6-5a21-48d4-86b8-8fe82c1b862e" />
<img width="985" height="197" alt="image" src="https://github.com/user-attachments/assets/656788df-1fdf-43bf-b70b-6830fc509724" />
<img width="1053" height="189" alt="image" src="https://github.com/user-attachments/assets/b5792dcf-e5a1-432f-bb7e-ca8d85f32f86" />
<img width="1070" height="409" alt="image" src="https://github.com/user-attachments/assets/4d8bf07c-269b-4080-a9cf-93f3c3ca0b5a" />

**## Now we can see that all the users connected to PROD database and accessing it has the same privileges on all the objects on both the schemas **

**# NOW AUTOMATING THE ABOVE JOB PERFORMED WHEN THE NO OF OBJECTS IN THE SCHEMAS ARE VERY HUGE AND THE NUMBER OF USERS ARE ALSO MORE:**
**## Now suppose ISM_ADMIN actually has 500 objects.**
**## WE DONT WANT TO TYPE:**
**## GRANT ...SQL**
**## 500 TIMES**
**## SO WE WILL GENERATE AUTOMATED STATEMENTS OF GRANTING THE DML PRIVILEGES BY ORACLE BY SPOOLING THE STATEMENTS IN A SPOOL FILE IN SQL:**
<img width="1306" height="548" alt="image" src="https://github.com/user-attachments/assets/7c9b5de9-02eb-4f08-ad5a-2765b5af9fef" />
<img width="1317" height="426" alt="image" src="https://github.com/user-attachments/assets/381c34a1-3261-48e5-bd32-c0acd23caf09" />
<img width="1314" height="380" alt="image" src="https://github.com/user-attachments/assets/4d2c3da0-598d-44e7-a60c-b78098af21f6" />
<img width="1283" height="357" alt="image" src="https://github.com/user-attachments/assets/dd4480ba-acff-4519-bb3e-86aaec583022" />
<img width="1292" height="475" alt="image" src="https://github.com/user-attachments/assets/8ee2bb05-263f-482a-94be-a9eaebb554d8" />
<img width="1294" height="526" alt="image" src="https://github.com/user-attachments/assets/28143f9f-33f9-4022-888e-75197ce297b4" />
<img width="1274" height="538" alt="image" src="https://github.com/user-attachments/assets/1e05f883-0369-4a8d-9c77-69147178ed0c" />

**## Executing the generated sql.file**
<img width="1301" height="467" alt="image" src="https://github.com/user-attachments/assets/6bc7ceb9-ba95-4161-9a18-f438c1697fda" />

**## Automating SHA_ADMIN grants:**
<img width="1273" height="321" alt="image" src="https://github.com/user-attachments/assets/6417b5df-7836-4ccf-ae2d-6198727f5ab9" />
<img width="1177" height="302" alt="image" src="https://github.com/user-attachments/assets/f7a64b6d-66fd-426c-a3d7-918685cc4813" />
<img width="1293" height="495" alt="image" src="https://github.com/user-attachments/assets/2b9e36b1-1da3-4572-83a9-4f72055d5743" />
<img width="1290" height="536" alt="image" src="https://github.com/user-attachments/assets/d807f461-89ef-4846-aa94-177a24459c04" />
<img width="1288" height="545" alt="image" src="https://github.com/user-attachments/assets/0427d2a3-b72d-47d1-8584-0781f7ee2369" />
<img width="1290" height="518" alt="image" src="https://github.com/user-attachments/assets/ea53609c-a1af-4073-8367-fed5558d3533" />

**## Executing the generated sql.file**
<img width="1295" height="511" alt="image" src="https://github.com/user-attachments/assets/9569074e-7c9f-49ac-ab96-b3cac6f263b8" />

**## Automating granting the roles to 50 users**
<img width="1316" height="503" alt="image" src="https://github.com/user-attachments/assets/425f0259-f859-4ca9-ae83-92bc4050c31c" />
<img width="1316" height="512" alt="image" src="https://github.com/user-attachments/assets/73b2be9d-e962-4f2e-ba58-9e56f6a43a7c" />
<img width="1307" height="497" alt="image" src="https://github.com/user-attachments/assets/f456bd89-5698-4c50-b511-a41a1389e2ae" />
<img width="1214" height="502" alt="image" src="https://github.com/user-attachments/assets/46d600c9-0cb3-4124-aa04-ffe7aa72d47c" />
<img width="1300" height="541" alt="image" src="https://github.com/user-attachments/assets/ccd69e07-f8ba-4212-8be0-93bb2cb8ca82" />
<img width="1301" height="539" alt="image" src="https://github.com/user-attachments/assets/d4f92318-66eb-4879-a468-8ba351815cc5" />

**# NOW WE HAVE SUCCESSFULLY COMPLETED THE AUTOAMTION PART OF THE ABOVE JOB: **