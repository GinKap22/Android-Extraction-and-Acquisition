adb root

git clone https://gitlab.com/newbit/rootAVD.git

cd rootAVD
rootAVD.bat ListAllAVDs (using cmd for direct command)

rootAVD.bat system-images\android-29\google_apis_playstore\x86_64\ramdisk.img

adb shell
su
id

uid=0(root) gid=0(root) groups=0(root) context=u:r:magisk:s0
generic_x86_64:/ # cp /data/data/com.android.providers.contacts/databases/calllog.db /sdcard/

exit
exit

C:\Users\gener\AndroidStudioProjects\HTB\rootAVD>adb pull /sdcard/calllog.db ./calllog.db
/sdcard/calllog.db: 1 file pulled, 0 skipped. 10.5 MB/s (32768 bytes in 0.003s)                                                                     

C:\Users\gener\AndroidStudioProjects\HTB\rootAVD>sqlite3 calllog.db "SELECT * FROM calls;"

1|12345678987|1|||1797409919780|3||2|0|com.android.phone/com.android.services.telephony.TelephonyConnectionService|89014103211118510720|+15555215554|0|-1|1|This and That|||US|||Ohio|||+12345678987|0|||1|1797409928868|||0|||||||0||0|0|0|0|0|0
2|13456789874|1|||1797409963170|1||2|0|com.android.phone/com.android.services.telephony.TelephonyConnectionService|89014103211118510720|+15555215554|0|-1|1|Those and There|||US|||||||0|||1|1797409968738|||0|||||||0||0|0|0|0|0|0



C:\Users\gener\AppData\Local\Android\Sdk\HTBPasswordManager#>sqlite3 securevault.db
SQLite version 3.50.6 2025-09-22 18:50:24
Enter ".help" for usage hints.

sqlite> .tables

android_metadata  credentials     

sqlite> .schema credentials

CREATE TABLE credentials (id INTEGER PRIMARY KEY, username TEXT, password TEXT);

sqlite> select * from credentials;

1|bob@evilcorp.com|password123

2|john2@evilcorp.com|my_evil_pass!@#

3|ethan@evilcorp.com|HTB{r00t_d4t@_retriev3d!}

4|max@evilcorp.com|4_Str0ng_P@sSw0rd!


sqlite> 


<img width="950" height="338" alt="image" src="https://github.com/user-attachments/assets/36df026d-5b18-44d6-bbdb-bf2e1d976f1d" />



<img width="757" height="283" alt="image" src="https://github.com/user-attachments/assets/720bd96f-f69d-469a-a8d6-a0d65419fa35" />

