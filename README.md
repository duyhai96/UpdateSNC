# UpdateSNC - Snapchat Auto Reg Online Update Repository

Kho luu tru ban cap nhat truc tuyen cho cong cu Snapchat Auto Reg ADB.

- **Phien ban:** v2.4.5
- **Ngay phat hanh:** 2026-12-29
- **Tieu de:** Ban cap nhat v2.4.5 - Khac phuc triet de loi lech toa do click chuot & co man hinh tren View Scrcpy

### Noi dung cap nhat:
- Sua loi Windows gop (coalesce) 2 lenh SWP_ASYNCWINDOWPOS lam SDL2 cua Scrcpy giu nguyen he toa do 448x800 gay click lech icon
- Chuyen bo dong bo MoveWindow (w-2,h-2) -> delay 35ms -> (w,h) sang Worker Thread kem kiem tra IsHungAppWindow: Vua chinh xac 100% toa do click chuot tren moi may, vua tuyet doi khong bao gio treo UI
- Bo sung dong bo da nhip sau su kien 'texture:' va tu phuc hoi kich thuoc trong Watchdog
