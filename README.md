# UpdateSNC - Snapchat Auto Reg Online Update Repository

Kho luu tru ban cap nhat truc tuyen cho cong cu Snapchat Auto Reg ADB.

- **Phien ban:** v2.5.0
- **Ngay phat hanh:** 2026-12-30
- **Tieu de:** Ban cap nhat v2.5.0 - Tang toc View Scrcpy sieu toc (<1s) qua ADB Socket :5037 & Track-Devices thoi gian thuc

### Noi dung cap nhat:
- Tang toc quet thiet bi tu 5-7 giay xuong 0.3ms bang giao tiep TCP Socket truc tiep 127.0.0.1:5037 (000Chost:devices) va giu song ADB Daemon xuyen phien (BREAKAWAY_OK)
- Lang nghe su kien cam cap USB / Reboot xong thoi gian thuc (<2ms) qua luong 0012host:track-devices, bat View ngay lap tuc khong doi chu ky 3s-10s
- Cat bo 450ms delay chet + giam chu ky bat cua so Scrcpy xuong 15ms + loai bo tranh chap Zygote khi mo View & dong bo MiChanger Pro tu dong mo lai View ngay khi boot xong
