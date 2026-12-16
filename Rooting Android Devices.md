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



